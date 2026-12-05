# 02 VFS 与 ext4 实现

> 对应 2026/11 · 目标03：深入理解 OS kernel 文件系统管理的原理**或实现**（本篇走实现线）

## 2.1 VFS 四大对象

VFS（Virtual File System）用一组抽象对象把 ext4、xfs、NTFS、proc、NFS 统一成同一套接口。

| 对象 | 内核结构 | 生命周期 | 代表什么 |
| --- | --- | --- | --- |
| 超级块 | `struct super_block` | 挂载期间常驻 | 一个已挂载的文件系统实例 |
| inode | `struct inode` | 被引用期间常驻（可回收） | 一个文件的元数据与数据位置 |
| dentry | `struct dentry` | dcache 缓存 | 路径中的一个名字 → inode 的映射 |
| file | `struct file` | 每次 `open` 一份 | 一个打开实例（含偏移、标志） |

```c
struct inode {
    umode_t i_mode;              /* 类型 + 权限 rwx */
    unsigned long i_ino;         /* inode 号 */
    kuid_t i_uid; kgid_t i_gid;
    loff_t i_size;               /* 文件字节数 */
    blkcnt_t i_blocks;           /* 占用块数（512B 为单位） */
    struct timespec64 i_atime, i_mtime, i_ctime;
    unsigned int i_nlink;        /* 硬链接计数 */
    const struct inode_operations *i_op;
    const struct file_operations *f_op;   /* 实际读写函数表 */
    struct address_space *i_mapping;      /* 页缓存 */
    void *i_private;             /* 具体文件系统私有数据（如 ext4_inode_info） */
};
```

**关键设计**：`i_op` / `f_op` 是函数指针表 —— 这就是「多态」在 C 里的实现方式，`read()` 走到最后调的是 `ext4_file_read_iter` 还是 `proc_reg_read`，取决于 inode 属于哪个文件系统。

## 2.2 open/read/write 的完整路径

```text
open("/home/u/a.txt", O_RDWR)
 └── do_sys_openat2()
      ├── getname_flags()            拷贝路径到内核空间
      ├── do_filp_open()
      │    └── path_openat()
      │         ├── link_path_walk()  逐级解析 "home" → "u" → "a.txt"
      │         │    └── walk_component() → lookup_fast() 查 dcache
      │         │         └── 未命中 → real_lookup() → i_op->lookup()
      │         └── do_dentry_open()
      │              └── 取 inode->i_fop 赋给 file->f_op，分配 fd
      └── 返回文件描述符（fd 是 files_struct 中 fdtable 的下标）

read(fd, buf, n)
 └── vfs_read() → file->f_op->read_iter() → ext4_file_read_iter()
      └── generic_file_read_iter() → 查页缓存
           ├── 命中：copy_page_to_iter() 直接拷贝到用户缓冲
           └── 未命中：read_pages() 从块设备读入页缓存，再拷贝
```

要点：

- **系统调用只到 VFS 层，具体文件系统由函数指针分发**，这就是「一次编译，处处挂载」的实现机制。
- **页缓存（page cache）** 是读写的主角：`read` 命中页缓存时不产生磁盘 I/O；`write` 通常只写页缓存并置脏，由回写线程 `flush`/`kworker` 异步落盘（`dirty_ratio`、`dirty_expire_centisecs` 控制）。
- `write` 返回成功 ≠ 已落盘。要落盘需 `fsync()`/`fdatasync()`。

## 2.3 路径解析与 dcache

- 每次 `open` 都要从根（或 cwd）走一遍路径，靠 **dcache**（`struct dentry` 的哈希表 + LRU）把重复解析变成内存查找。
- `dentry` 有三种状态：已使用、未使用（在 dcache 中但无引用）、负 dentry（记录「这个名字不存在」，避免重复查磁盘）。
- 负 dentry 是 `stat` 一个不存在的文件很快的原因之一。

## 2.4 ext4 的磁盘布局与分配

**块组（block group）** 结构，每个块组含：超级块副本、组描述符、块位图、inode 位图、inode 表、数据块。这样把元数据分散到全盘，减少寻道热点。

**extent 树** 取代了 ext2/3 的间接块：

```c
struct ext4_extent {           /* 一段连续物理块 */
    __le32 ee_block;           /* 逻辑块号（起点） */
    __le16 ee_len;             /* 长度（最多 32768 块 = 128MB） */
    __le16 ee_start_hi;
    __le32 ee_start_lo;        /* 物理块号 */
};
```

- 一个 extent 描述「一段连续的物理块」，大文件用少量 extent 就能覆盖，元数据开销远低于间接块。
- inode 内联 4 个 extent（`i_block[15]` 共 60 字节），超出则转为 H-tree 索引，扩展性更好。
- **延迟分配（delalloc）**：写数据先只写页缓存，真正分配磁盘块时再一次性分配连续区域，显著减少碎片。

**其他 ext4 特性**：

| 特性 | 作用 |
| --- | --- |
| 多块分配 mballoc | 一次分配多块，减少碎片 |
| 延迟分配 delalloc | 攒批分配，提升连续性 |
| 日志 jbd2 | 元数据一致性（可 `data=ordered/journal/writeback`） |
| 元数据校验和 | 检测静默损坏 |
| 目录 htree | 大目录按哈希索引，避免线性扫描 |
| flex_bg | 把多个块组的位图/inode 表聚在一起 |

## 2.5 日志（journaling）如何保证一致性

以「追加写导致需要分配新块 + 更新 inode」为例，崩溃点可能在任意中间状态。jbd2 的做法：

1. 把要修改的**元数据块**先写入日志区（journal），并写提交记录（commit record）。
2. 提交记录落盘后才真正写回原位（checkpoint）。
3. 崩溃恢复时：有提交记录 → 重放（redo）；无提交记录 → 丢弃。

这保证「要么全做，要么全不做」。注意：`data=ordered`（ext4 默认）只保证**数据先于元数据落盘**，不保证数据本身不丢；要更强保证需应用层 `fsync`。

## 2.6 从用户命令反推内核行为

| 命令 | 触发的内核路径 |
| --- | --- |
| `stat a.txt` | 路径解析 → `inode` 元数据（不读数据块） |
| `cat a.txt` | `read` → 页缓存 → 必要时 `read_pages` |
| `echo x >> a.txt` | `write` → 页缓存置脏 → 回写、分配块、更新 `i_size` |
| `rm a.txt` | 目录项删除 + `i_nlink--`，为 0 才释放块 |
| `mv a b`（同分区） | 只改目录项；跨分区才是复制 + 删除 |
| `df` | `statfs` → 超级块中的块计数 |
| `du` | 遍历目录累计 `i_blocks` |
| `mount` | `do_mount` → `sget` 建立 super_block → 挂到 dentry |

`mv` 同分区瞬间完成、`rm` 大文件也瞬间完成，原因都是「只改元数据」——这是理解文件系统行为的一条主线。

## 自测题

1. VFS 四大对象里，哪个是「每次 open 一份」？为什么不能与 inode 合并？
2. `i_op` 与 `f_op` 分别在哪一层被调用？举例说明二者区别。
3. 为什么负 dentry 能加速「文件不存在」的判断？
4. ext4 extent 相比间接块，元数据开销降低的原因是什么？
5. `data=ordered` 模式下，应用 `write` 成功但未 `fsync`，断电后可能丢什么、不会丢什么？
6. `mv` 同分区为什么快？跨分区为什么慢？