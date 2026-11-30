-----

| Title     | PARA Thread Pthread                                |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:34:27Z`                             |
| Updated @ | `2026-11-30T10:34:27Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/149) |

-----

# pthread

**pthread（POSIX Threads）** 是 POSIX 标准定义的线程 API，Linux、macOS、BSD
上原生可用，`std::thread` 在这些平台上就是对它的封装。直接使用 pthread
能访问**更底层的控制**：线程属性（栈大小、调度策略、分离状态）、**CPU
亲和性**、**优先级**、**实时调度**、更丰富的同步原语（自旋锁、读写锁、屏障、条件变量的超时、信号量）。C
语言项目、内核/系统编程、需要精细控制时常用。与 C++
线程对比见《[std::thread](/0148_PARA_Thread_StdThread)》。

## 基本使用

``` c
#include <pthread.h>
#include <stdio.h>

typedef struct { int id; long result; } Arg;

void* worker(void* p) {
    Arg* a = (Arg*)p;
    a->result = a->id * 100L;
    return NULL;
}

int main(void) {
    pthread_t t[4]; Arg args[4];
    for (int i = 0; i < 4; ++i) { args[i].id = i; pthread_create(&t[i], NULL, worker, &args[i]); }
    for (int i = 0; i < 4; ++i) { pthread_join(t[i], NULL); printf("%ld\n", args[i].result); }
    return 0;
}
```

编译：`gcc -O2 -pthread main.c`。返回值：成功返回 0，失败返回**错误码**（不是 `-1`+`errno`）。

## 线程属性

``` c
pthread_attr_t attr;
pthread_attr_init(&attr);
pthread_attr_setstacksize(&attr, 1 << 20);                         // 栈大小 1 MB（默认约 8 MB，虚拟内存）
pthread_attr_setdetachstate(&attr, PTHREAD_CREATE_DETACHED);       // 分离线程，无需 join
pthread_create(&tid, &attr, worker, arg);
pthread_attr_destroy(&attr);
```

| 属性       | 作用                                                            |
| -------- | ------------------------------------------------------------- |
| 栈大小      | 线程多时降低虚拟内存占用；深递归时调大                                           |
| 分离状态     | detached 线程结束自动回收，不能 join                                     |
| 调度策略与优先级 | `SCHED_OTHER`（默认）、`SCHED_FIFO`/`SCHED_RR`（实时，需要权限），用于低延迟确定性任务 |
| 继承调度     | 是否继承创建者的调度属性                                                  |
| 亲和性      | `pthread_attr_setaffinity_np` / `pthread_setaffinity_np`      |

表中两列：「属性」，「作用」。

## CPU 亲和性（绑核）

``` c
#define _GNU_SOURCE
#include <sched.h>
cpu_set_t set; CPU_ZERO(&set); CPU_SET(3, &set);                   // 绑定到 CPU 3
pthread_setaffinity_np(pthread_self(), sizeof(set), &set);
```

绑核可减少迁移带来的缓存失效，并配合 NUMA 放置，见《[NUMA](/0072_Mem_NUMA)》《[OpenMP
绑核](/0027_PARA_OpenMP_BindCore)》。混合架构（P/E 核）需考虑核类型，见硬件系列《[Thread
Director](https://junxnone.github.io/xwiki/#/0364_Hardware_CPU_Hybrid_ThreadDirector)》。

## 同步原语

| 原语             | API                                  | 说明                                                                         |
| -------------- | ------------------------------------ | -------------------------------------------------------------------------- |
| **互斥锁**        | `pthread_mutex_lock/unlock/trylock`  | 最常用；有 `PTHREAD_MUTEX_RECURSIVE`（递归）、`ERRORCHECK`、`ADAPTIVE_NP`（短暂自旋再睡眠）等类型 |
| **条件变量**       | `pthread_cond_wait/signal/broadcast` | 与互斥锁配合，等待条件成立；**必须用 `while` 循环检查条件**（虚假唤醒）                                 |
| **读写锁**        | `pthread_rwlock_rdlock/wrlock`       | 多读单写；读多写少时有益，但写者可能饥饿                                                       |
| **自旋锁**        | `pthread_spin_lock`                  | 忙等，**只适合极短临界区、线程数 ≤ 核数**；否则浪费 CPU（持有者被抢占时更糟）                               |
| **屏障**         | `pthread_barrier_wait`               | 所有线程到达后一起继续                                                                |
| **线程局部存储**     | `pthread_key_create` / `__thread`    | 每线程一份数据                                                                    |
| **一次初始化**      | `pthread_once`                       | 保证初始化函数只执行一次                                                               |
| **信号量（POSIX）** | `sem_wait/sem_post`                  | 计数信号量                                                                      |

表中三列：「原语」，「API」，「说明」。

``` c
pthread_mutex_t m = PTHREAD_MUTEX_INITIALIZER;
pthread_cond_t  c = PTHREAD_COND_INITIALIZER;
int ready = 0;

// 等待方
pthread_mutex_lock(&m);
while (!ready) pthread_cond_wait(&c, &m);      // 原子地释放锁并睡眠；被唤醒时重新持有锁
pthread_mutex_unlock(&m);
// 通知方
pthread_mutex_lock(&m); ready = 1; pthread_cond_signal(&c); pthread_mutex_unlock(&m);
```

## 互斥锁的性能特性

Linux 上 pthread 互斥锁基于 **futex**：

  - **无竞争**时，加锁解锁只是**用户态的原子操作**（几十 ns 以内），不进内核；
  - **有竞争**时，等待者通过 `futex` 系统调用**睡眠**，唤醒需要内核调度，**开销 μs 级**，并引发上下文切换；
  - 所以性能关键是**减少竞争**：缩小临界区、拆分锁、用读写锁/无锁结构，见《[锁竞争](/0158_PARA_Sync_LockContention)》《[无锁数据结构](/0159_PARA_Sync_LockFree)》；
  - 可以用 `strace`（看 `futex` 调用）或 off-CPU
    分析确认等锁，见《[strace](/0098_Tools_Linux_Strace)》《[off-CPU
    分析](/0100_Tools_Linux_OffCPU)》。

## 常见错误

| 错误                     | 说明                                                |
| ---------------------- | ------------------------------------------------- |
| 传局部变量地址给线程             | 创建函数返回后栈变量失效 → 线程读到垃圾（上例用数组 `args[]` 保持生命周期）      |
| 忘记 `join`/`detach`     | 资源泄漏（僵尸线程）                                        |
| 条件变量用 `if` 而不是 `while` | 虚假唤醒导致错误                                          |
| 死锁                     | 加锁顺序不一致、递归加非递归锁；规定统一的加锁顺序                         |
| 在持锁时调用未知回调/阻塞调用        | 放大竞争与死锁风险                                         |
| `fork` 之后多线程           | 子进程只复制调用线程，其他线程的锁可能处于锁定状态（需 `pthread_atfork`，或避免） |
| 信号与线程                  | 信号处理 + 线程复杂，使用 `sigwait` 专线程处理                    |
| 忽略返回值                  | 创建失败（资源不足）未检查                                     |

表中两列：「错误」，「说明」。

## 与 std::thread 的关系

  - `std::thread::native_handle()` 返回 `pthread_t`，可以用上面的 API（亲和性、优先级）；
  - C++ 提供类型安全的 RAII（`lock_guard`、`jthread`），**C++
    项目优先用标准库**，仅在需要平台特定控制时用
    pthread。

## 小结

  - pthread 是 POSIX 的**底层线程 API**：创建/回收、属性、亲和性、调度策略；
  - 同步原语丰富：**mutex、cond、rwlock、spinlock、barrier**；
  - 互斥锁无竞争时很快，有竞争时通过 futex 睡眠；**关键是减少竞争**；
  - 注意**生命周期、条件变量的 while、死锁、fork**。

## Reference

  - [POSIX Threads (man
    pthreads)](https://man7.org/linux/man-pages/man7/pthreads.7.html)
  - David Butenhof, *Programming with POSIX Threads*
