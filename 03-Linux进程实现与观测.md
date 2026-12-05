# 03 Linux 进程实现与观测

> 对应 2026/09 · 目标01：深入理解 OS kernel 进程管理的原理**或实现**（本篇走实现线）

## 3.1 task_struct：进程的全部身份

`include/linux/sched.h` 中 `struct task_struct` 是内核里最大的结构体之一（数千字节），节选关键字段：

```c
struct task_struct {
    volatile long state;            /* 运行状态 TASK_* */
    void *stack;                    /* 指向内核栈（通常 16KB，2 页） */
    pid_t pid, tgid;                /* pid 为线程ID，tgid 为进程ID */
    struct mm_struct *mm, *active_mm;   /* 用户地址空间 */
    struct files_struct *files;     /* 打开文件表 */
    struct fs_struct *fs;           /* 根目录、当前工作目录 */
    struct signal_struct *signal;   /* 共享的信号处理 */
    struct sighand_struct *sighand;
    struct cred *cred;              /* 权限凭证 uid/gid/cap */
    const struct sched_class *sched_class;  /* 调度类：stop/dl/rt/fair/idle */
    int prio, static_prio, normal_prio;
    struct sched_entity se;         /* CFS 的调度实体，内含 vruntime */
    struct thread_struct thread;    /* CPU 相关寄存器现场 sp/pc 等 */
    struct nsproxy *nsproxy;        /* 命名空间（容器的基础） */
};
```

两个常被考的细节：

- `pid` 是**线程** ID，`tgid` 才是用户 `getpid()` 看到的进程 ID。主线程 `pid == tgid`。
- `mm` 为空表示内核线程（如 `kworker`、`kswapd`），它们借用上一个用户进程的 `active_mm`，避免无谓切换页表。

## 3.2 进程创建：fork 的完整路径

```text
sys_clone / sys_fork / sys_vfork
        └── kernel_clone()                    kernel/fork.c
             ├── copy_process()
             │    ├── dup_task_struct()       复制 task_struct，分配内核栈
             │    ├── copy_files()   or 共享（CLONE_FILES）
             │    ├── copy_fs()      or 共享（CLONE_FS）
             │    ├── copy_sighand() / copy_signal()
             │    ├── copy_mm()               复制页表，标记 COW
             │    │    └── dup_mmap()         父子页表项都改为只读
             │    ├── sched_fork()            分配调度实体、设置优先级
             │    └── alloc_pid()             分配 PID
             └── wake_up_new_task()           新进程加入就绪队列
```

**写时复制（COW）** 是 fork 高效的关键：

1. `dup_mmap()` 复制页表，但**不复制物理页**，父子页表项都指向同一物理页且清除写权限。
2. 任一方写入 → 触发**写保护缺页**（`do_wp_page`）→ 此时才复制物理页并恢复可写。
3. `fork` 后紧接 `execve` 的场景里，这些页根本不会被写，复制完全省掉。

`execve` 走另一条路：`do_execveat_common` → 读文件头识别格式 → `load_elf_binary` → 抛弃旧 `mm`、新建地址空间、映射代码段与动态链接器、设置入口点。所以 **fork + exec 是「先克隆壳子，再换掉内容」**。

### clone 的共享标志（线程即共享资源的进程）

| 标志 | 共享内容 | 效果 |
| --- | --- | --- |
| `CLONE_VM` | 地址空间 | 线程共享内存 |
| `CLONE_FILES` | 文件描述符表 | 线程共享 fd |
| `CLONE_FS` | cwd / root | `pthread_create` 默认带 |
| `CLONE_SIGHAND` | 信号处理 | 必须与 VM 同用 |
| `CLONE_THREAD` | 同线程组 | `tgid` 相同，`ps` 中表现为同进程多线程 |
| `CLONE_NEWPID/NS` | 命名空间 | 容器隔离的基础 |

```c
/* 用户态可直接验证：clone 出的是进程还是线程 */
clone(fn, stack_top, CLONE_VM | CLONE_FS | CLONE_FILES | CLONE_SIGHAND | CLONE_THREAD, arg);
```

`pthread_create` 内部就是 `clone(..., CLONE_VM|CLONE_FS|CLONE_FILES|CLONE_SIGHAND|CLONE_THREAD|...)`。

## 3.3 调度实现：CFS 与红黑树

Linux 6.6 之前 fair 类用 CFS，核心概念：

```c
struct sched_entity {
    struct load_weight load;     /* 权重，由 nice 值映射 */
    u64 vruntime;                /* 虚拟运行时间，越小越优先 */
    struct rb_node run_node;     /* 挂在 cfs_rq.tasks_timeline 红黑树上 */
};
```

两条公式：

\[
\text{vruntime} \mathrel{+}= \Delta t \times \frac{\text{NICE\_0\_LOAD}}{\text{weight}_i}
\]

\[
\text{时间片}_i = \text{sched\_latency} \times \frac{\text{weight}_i}{\sum_j \text{weight}_j}
\]

其中 `NICE_0_LOAD = 1024`，nice 每降 1 级权重约 ×1.25，所以 nice 差 10 级约等于 10 倍 CPU 份额。`sched_latency` 默认 6 ms，`min_granularity` 0.75 ms，就绪进程多到分不过来时按最小粒度给。

调度入口：

```text
schedule()  →  __schedule()
               ├── pick_next_task()         → fair: pick_next_task_fair()
               │     取红黑树最左节点（vruntime 最小）
               ├── context_switch()
               │     ├── switch_mm()        换 CR3（跨进程时）
               │     └── switch_to()        换栈与寄存器
               └── 更新 rq->curr、统计信息
```

**抢占点**：`task_tick_fair()` 在每个时钟 tick 检查当前实体的 `vruntime` 是否已落后于最左节点，落后则置 `TIF_NEED_RESCHED`，在返回用户态或可抢占点时真正切换。

> 6.6 之后 CFS 被 **EEVDF**（`sched/fair.c` 中 `lag`/`deadline` 机制）取代，思想仍是「按权重分配虚拟时间」，但选任务的依据从 `vruntime` 改为 `deadline = 虚拟时间 + 权重折算的 slice`，解决了 CFS 在延迟敏感场景的选核抖动问题。答题时提一句「新内核为 EEVDF」是加分点。

## 3.4 同步原语的内核实现

| 原语 | 睡眠 | 场景 | 关键点 |
| --- | --- | --- | --- |
| `atomic_t` / `atomic64_t` | 否 | 计数、引用计数 | 由 `lock` 前缀指令保证原子 |
| `spinlock_t` | 否 | 中断上下文、极短临界区 | 持锁期间关抢占，不能睡眠 |
| `mutex` | 是 | 进程上下文较长临界区 | 竞争时进入 `futex` 式等待队列 |
| `rw_semaphore` | 是 | 读多写少 | 读者并发、写者独占 |
| RCU | 否（读者） | 链表/指针发布 | 读者零开销，写者等 grace period |
| `futex` | 是 | 用户态锁的快速路径 | 无竞争**不进内核**，只在竞争时系统调用 |

**futex 为什么重要**：`pthread_mutex_lock` 的无竞争路径是一条用户态 CAS 指令；只有发现有人持锁时才 `syscall(SYS_futex, FUTEX_WAIT)`。这把「进程同步」的成本压到了几乎为零，是 Linux 上高并发程序的性能基础。

**RCU 的读侧代价**：`rcu_read_lock()` 实际只是 `preempt_disable()`，不涉及原子指令，因此在读多写少的场景（dcache、路由表、进程表遍历）几乎免费。

## 3.5 亲手观测（Ubuntu 22.04 / WSL2 验证）

```bash
# 1. 看进程状态与父子关系
ps -eo pid,ppid,stat,pri,ni,comm --sort=-pcpu | head

# 2. 看线程（LWP）与主线程 tgid 的关系
ps -eLf | head            # LWP 列即线程 pid，PID 列为 tgid
ls /proc/$$/task          # 当前 shell 的线程目录

# 3. 观察上下文切换次数
cat /proc/$$/status | grep ctxt
vmstat 1 5                # cs 列为每秒上下文切换

# 4. 亲手制造僵尸进程并观察
python3 -c "import os,time; os.fork(); time.sleep(30)" &
ps -eo pid,ppid,stat,comm | grep -w Z

# 5. 看 fork 的真实成本（COW 生效时很快）
perf stat -e task-clock,context-switches,page-faults bash -c "for i in $(seq 1 500); do : ; done"

# 6. 追踪一次系统调用（看 clone/execve 怎么进来）
strace -f -e trace=clone,execve /bin/ls
```

对第 4 步的解释：子进程 `exit` 后父进程没有 `wait`，内核保留其 `task_struct` 直到父进程回收，于是出现 `Z` 状态；`kill -9` 对它无效，因为信号队列已经被丢弃。

## 3.6 实验：用自己的代码验证 COW

```c
#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>
int g = 1;
int main(void) {
    pid_t pid = fork();
    if (pid == 0) { g = 2; printf("child  g=%d &g=%p\n", g, (void*)&g); }
    else { wait(NULL); printf("parent g=%d &g=%p\n", g, (void*)&g); }
    return 0;
}
```

预期输出：子进程 `g=2`、父进程 `g=1`，而**两个的 `&g` 虚拟地址相同**。地址相同、值不同，正是「各自私有物理页」的直接证据。

## 自测题

1. `task_struct` 中 `mm` 与 `active_mm` 的区别是什么？内核线程为什么需要 `active_mm`？
2. `fork` 之后父子进程的页表项都被清零了写权限，这一步由哪个函数完成，为什么要这么做？
3. 给定 nice 值 0 与 10 的两个进程，粗略估算它们的 CPU 份额比。
4. 为什么自旋锁持有期间不能睡眠？如果睡眠会发生什么？
5. futex 的「无竞争不进内核」具体节省了哪些开销？
6. 你在 `ps` 里看到一个 `D` 状态进程持续很久，排查思路是什么？