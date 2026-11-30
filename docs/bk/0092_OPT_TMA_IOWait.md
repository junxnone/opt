-----

| Title     | OPT TMA IOWait                                    |
| --------- | ------------------------------------------------- |
| Created @ | `2026-11-30T10:09:40Z`                            |
| Updated @ | `2026-11-30T10:09:40Z`                            |
| Labels    | \`\`                                              |
| Edit @    | [here](https://github.com/junxnone/opt/issues/92) |

-----

# I/O 与同步等待

CPU 剖析经常只看"CPU 在做什么"，但一个程序慢，很多时候**根本没在 CPU
上运行**：它在**等磁盘、等网络、等锁、等另一个线程、在睡眠**。这类时间不会出现在
CPU 采样的热点里，却占据真实耗时。本文说明如何识别并分析 **I/O 与同步等待**，它是 TMA 之外的另一类瓶颈（TMA 只分析**在
CPU 上**的时间）。

## 线程的状态

``` mermaid
flowchart LR
    R["Running<br/>在 CPU 上执行"] --> |"时间片用完"| Q["Runnable<br/>可运行，等调度"]
    Q --> R
    R --> |"等 I/O / 睡眠 / 等锁"| B["Blocked / Sleeping<br/>不占 CPU"]
    B --> |"事件到达"| Q
```

图中：

  - 线程在 **Running（执行）**、**Runnable（就绪排队）**、**Blocked（阻塞等待）** 之间切换；
  - 墙上时间（wall time）= 执行 + 就绪排队 + 阻塞；
  - **CPU 采样只统计 Running 的时间**；Blocked 与大部分 Runnable 时间看不到，需要用 **off-CPU
    分析**（见《[off-CPU 分析](/0100_Tools_Linux_OffCPU)》）。

## 常见的等待类型

| 类型            | 表现                                     | 排查工具                                                                             |
| ------------- | -------------------------------------- | -------------------------------------------------------------------------------- |
| **磁盘 I/O**    | `iowait` 高、进程处于 D 状态（不可中断睡眠）、`await` 大 | `iostat -x`、`iotop`、`biolatency`（eBPF）、`blktrace`                                |
| **网络 I/O**    | 阻塞在 `recv`/`poll`、重传、对端慢               | `ss -ti`、`sar -n`、`tcpdump`、`strace`                                             |
| **锁竞争**       | 线程阻塞在 `futex`/`pthread_mutex_lock`     | off-CPU 火焰图、`perf lock`、VTune Threading，见《[锁竞争](/0158_PARA_Sync_LockContention)》 |
| **条件变量/队列等待** | 生产者-消费者不平衡                             | off-CPU 分析、线程时间线                                                                 |
| **睡眠与定时**     | 代码里的 `sleep`、超时                        | `strace`、源码审查                                                                    |
| **调度延迟**      | 运行队列长，线程已就绪却拿不到 CPU                    | `runqlat`（eBPF）、`perf sched`、`vmstat` 的 `r`                                      |
| **缺页与换页**     | 访问换出页                                  | `vmstat` 的 `si/so`、`perf trace -F`                                               |
| **同步屏障**      | 并行区域末尾等最慢线程                            | VTune Threading、OpenMP 工具，见《[负载均衡](/0160_PARA_Sync_LoadBalance)》                 |

表中三列：「类型」，「表现」，「排查工具」。

## 如何判断

1.  **对比 CPU 时间与墙上时间**：
    ``` bash
    /usr/bin/time -v ./app     # 看 User+System 与 Elapsed
    ```
    若 `Elapsed ≫ User + System`，说明大量时间在等待而不是计算；
2.  **看 CPU 利用率**：多线程程序在多核上 CPU 利用率很低（如 4 个线程只有 100%），常是同步等待或 I/O；
3.  **看 `vmstat` 的 `b` 列与 `wa`**：`b` 是阻塞进程数，`wa` 是等待 I/O 的 CPU 空闲占比；
4.  **off-CPU 火焰图**：直接显示线程**阻塞时的调用栈**与**阻塞时长**，是定位等待最有效的方法；
5.  **Linux 线程状态**：`ps -eo pid,stat,wchan:30,comm`，`D` 表示不可中断睡眠（通常是
    I/O），`wchan` 给出内核等待点。

## 线程利用率估算

对多线程并行区域，**并行效率**可以估算为：

$$ E = \\frac{\\sum\_i t\_{\\text{busy},i}}{p \\cdot T\_{\\text{wall}}}
$$

其中：

  - $t\_{\\text{busy},i}$：第 $i$ 个线程**实际忙碌**的时间；
  - $p$：线程数；$T\_{\\text{wall}}$：墙上时间；
  - $E$ 远小于 1，说明大量线程时间在等待（同步/不均衡/I/O）。

## 优化方向

| 等待类型    | 优化                                                                                                            |
| ------- | ------------------------------------------------------------------------------------------------------------- |
| 磁盘 I/O  | 顺序化访问、增大 I/O 单位、异步 I/O（`io_uring`、AIO）、提高队列深度（按 Little 定律，见《[Little's Law](/0088_OPT_Model_LittleLaw)》）、缓存、压缩 |
| 网络 I/O  | 批量化、连接复用、零拷贝、异步事件驱动（epoll）、调整缓冲                                                                               |
| 锁       | 缩小临界区、拆分锁、读写锁、无锁结构，见《[无锁数据结构](/0159_PARA_Sync_LockFree)》                                                      |
| 负载不均衡   | 动态调度，见《[schedule 调度策略](/0152_PARA_OpenMP_Schedule)》                                                           |
| 调度延迟    | 减少线程数（避免超额订阅，见《[超额订阅](/0151_PARA_Thread_Oversubscription)》）、绑核、实时优先级                                          |
| 重叠计算与等待 | 流水线/双缓冲，让 I/O 与计算并行                                                                                           |

表中两列：「等待类型」，「优化」。存储与网络硬件层面的细节见硬件系列《[存储 I/O
栈](https://junxnone.github.io/xwiki/#/0419_Hardware_Storage_IOStack)》《[网卡
NIC](https://junxnone.github.io/xwiki/#/0442_Hardware_Network_NIC)》。

## 小结

  - CPU 采样看不到**阻塞等待**，需要对比**墙上时间与 CPU 时间**并使用 **off-CPU 分析**；
  - 常见等待：**磁盘/网络 I/O、锁、调度延迟、缺页、屏障**；
  - 工具：`iostat`、`vmstat`、`strace`、`perf sched`、eBPF、VTune Threading；
  - 优化核心是**减少等待、或用并发把等待与计算重叠**。

## Reference

  - [Brendan Gregg: Off-CPU
    Analysis](https://www.brendangregg.com/offcpuanalysis.html)
  - [Linux kernel: iowait
    解释](https://www.kernel.org/doc/html/latest/admin-guide/cpu-load.html)
