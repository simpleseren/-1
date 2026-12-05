# 03 Linux 存储实现与观测

> 对应 2026/10 · 目标02：深入理解 OS kernel 存储器与虚拟存储管理的原理**或实现**（本篇走实现线）

## 3.1 页表：x86-64 四级映射

48 位虚拟地址拆成 5 段：

```text
 47        39 38     30 29     21 20     12 11        0
|  PML4(9) | PDPT(9) |  PD(9)  |  PT(9)  |  offset(12) |
      ↓         ↓         ↓         ↓
     CR3 → PML4E → PDPTE → PDE → PTE → 物理页
```

- 最高 16 位（48~63）必须是 0 或符号扩展，否则触发非规范地址异常。
- `CR3` 保存当前进程 PML4 的物理地址，**进程切换的本质之一就是换 CR3**（`switch_mm`）。
- 部分 CPU 支持 5 级页表（LA57，57 位地址），多一级 PML5。
- 页表项标志位：`P`（存在）、`RW`（可写）、`US`（用户可访问）、`A`（访问过）、`D`（脏）、`NX`（不可执行）。

内核空间的映射通过 `swapper_pg_dir` 半固定地复制到每个进程页表的高半区（KPTI 开启时会有额外分离），这也是「内核地址在所有进程中都可见」的实现方式。

## 3.2 mm_struct 与 vm_area_struct

```c
struct mm_struct {
    struct maple_tree mm_mt;     /* 6.1 起用 maple tree 管理 vma（此前为红黑树） */
    pgd_t *pgd;                  /* 顶层页表指针 */
    atomic_t mm_users;           /* 使用该地址空间的线程数 */
    atomic_t mm_count;           /* 主引用计数（含内核线程借用） */
    unsigned long total_vm;      /* 虚拟内存总页数 */
    unsigned long rss;           /* 常驻物理页数（Resident Set Size） */
    struct vm_area_struct *mmap; /* 兼容字段，遍历用 mm_mt */
    unsigned long start_code, end_code, start_data, end_data, start_stack;
};

struct vm_area_struct {          /* 一段连续、属性相同的虚拟区间 */
    unsigned long vm_start, vm_end;
    unsigned long vm_flags;      /* VM_READ / VM_WRITE / VM_SHARED / VM_GROWSDOWN */
    struct file *vm_file;        /* 映射的文件（匿名映射为 NULL） */
    unsigned long vm_pgoff;
    const struct vm_operations_struct *vm_ops;  /* fault / open / close 回调 */
};
```

要点：

- `vm_area_struct` 描述「虚拟区间」，**只描述，不代表已分配物理页**。物理页在第一次访问触发缺页时才分配 —— 这就是「虚拟内存延迟分配」的实现形态。
- `mm_users` 是线程数，`mm_count` 才是真正的对象引用；最后一个线程退出时 `mm_users` 归零并释放页表。

## 3.3 物理内存管理：伙伴系统 + slab

**伙伴系统（buddy allocator）** 管理物理页框，`mm/page_alloc.c`：

- 按 2 的幂分组成块，order 0~10（4KB ~ 4MB）。
- 申请时向上取整到 order，无空闲则向更大 order「借」并**分裂**；释放时若「伙伴」空闲则**合并**。
- 外部碎片率低，但最小单位是整页，不适合小对象。
- 观测：`cat /proc/buddyinfo`（每列对应一个 order 的空闲块数）、`/proc/pagetypeinfo`。

**slab/slub** 在页框之上做小对象缓存（`mm/slub.c`）：

- `kmem_cache` 为固定大小对象（如 `task_struct`、`dentry`）维护空闲对象链，每 CPU 一份缓存减少锁竞争。
- `kmalloc()` 基于 slab 的通用尺寸档（8/16/32/.../8K）。
- `vmalloc()` 则分配**物理不连续**的页并映射到连续虚拟区，需同步页表，效率低于 kmalloc，只用于大块且要求虚拟连续的场景。
- 观测：`cat /proc/slabinfo | sort -k3 -n | tail`，`slabtop`。

## 3.4 缺页异常的处理路径

```text
CPU 访问未映射地址
   └── page fault 异常（含出错码：P/W/U + 出错地址 CR2）
        └── do_page_fault()                     arch/x86/mm/fault.c
             └── handle_mm_fault()              mm/memory.c
                  └── __handle_mm_fault()
                       └── handle_pte_fault()   四种情况分流
                            ├── pte 为空 + 匿名映射 → do_anonymous_page()  分配零页/新页
                            ├── pte 为空 + 文件映射 → do_fault()           do_read_fault 从页缓存/磁盘读
                            ├── pte 存在但无写权限 → do_wp_page()          COW：复制并恢复可写
                            └── pte 是 swap 项    → do_swap_page()         从 swap 读回
```

对应原理层的四类「缺页」：**首次访问匿名页、文件页未缓存、写保护（COW）、页面被换出**。能把原理层的「缺页」映射到这四条代码路径，就是「实现」层面的理解。

## 3.5 页面回收与 OOM

- 每个内存 zone 有三个水位：`min` / `low` / `high`。低于 `low` 唤醒 `kswapd` 后台回收，低于 `min` 触发**直接回收**（同步，会卡住申请者）。
- 回收对象：**页缓存**（干净页直接丢弃、脏页回写）与**匿名页**（需 swap）。
- LRU 组织成 5 条链表：`active_anon`、`inactive_anon`、`active_file`、`inactive_file`、`unevictable`；两次机会式地在 active/inactive 之间升降级。
- `swappiness`（0~200，默认 60）控制回收时偏向文件页还是匿名页。
- 回收不动时触发 **OOM killer**，按 `oom_score`（考虑内存占用、root、`oom_score_adj`）选一个进程杀掉。

**抖动在 Linux 上的样子**：`kswapd` CPU 占用高、`si/so` 持续非零、`pgscan_*` 暴涨、应用响应时间飙升。

## 3.6 亲手观测

```bash
# 1. 整体内存分布
free -h; head -5 /proc/meminfo          # MemAvailable 才是可用值，不要只看 MemFree
cat /proc/buddyinfo                     # 各 order 的空闲块，外部碎片看这里

# 2. 单个进程的地址空间
pmap -x <pid> | tail -3                 # 末行 total 对应 VmSize/RSS
cat /proc/<pid>/status | grep -E 'Vm(Peak|Size|RSS|Swap)'
head -30 /proc/<pid>/smaps              # 每个 vma 的 RSS/PSS/Shared，排查内存去向

# 3. 页表开销
grep -i pagetable /proc/meminfo         # 页表本身占用的内存

# 4. 缺页与换页速率
/usr/bin/time -v ls /                   # Minor/Major page faults 计数
vmstat 1 5                              # si/so 为换入换出，faults 段看缺页

# 5. 观察 slab 增长（找内核内存泄漏）
sudo slabtop -o -s c | head -15

# 6. 大页
grep -i huge /proc/meminfo; cat /sys/kernel/mm/transparent_hugepage/enabled
```

`/usr/bin/time -v` 里的 **minor fault** 是无需磁盘 I/O 的缺页（如 COW、匿名页首次分配），**major fault** 是需要读盘的缺页 —— 一次 major fault 就是一次磁盘往返，这是判断「程序是否在抖」最快的指标。

## 3.7 实验：观察延迟分配与 COW

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
int main(void) {
    size_t n = 256UL << 20;            /* 256MB */
    char *p = malloc(n);               /* 只分配虚拟区间，不占物理页 */
    printf("malloc 完成\n"); getchar();
    memset(p, 1, n);                   /* 首次写入才真正分配物理页 */
    printf("写入完成\n"); getchar();
    return 0;
}
```

运行期间另开终端执行 `grep VmRSS /proc/<pid>/status`：第一次查看 RSS 接近 0（只有虚拟大小），写入后 RSS 涨到约 256MB。这直接证明了「虚拟内存 ≠ 物理内存」。

## 自测题

1. 进程切换时为什么必须换 CR3？不换会发生什么？
2. `vm_area_struct` 存在，是否意味着物理页已经分配？给出证据。
3. 伙伴系统为什么会产生内部碎片？slab 如何弥补它的不足？
4. 缺页异常出错码中的 W 位与 U 位分别决定什么？
5. `malloc` 大块内存后立刻 `free`，RSS 会不会下降？为什么？
6. minor fault 与 major fault 的本质区别是什么？如何用一条命令对比？