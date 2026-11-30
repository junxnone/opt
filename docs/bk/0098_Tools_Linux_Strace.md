-----

| Title     | Tools Linux Strace                                |
| --------- | ------------------------------------------------- |
| Created @ | `2026-11-30T10:15:33Z`                            |
| Updated @ | `2026-11-30T10:15:33Z`                            |
| Labels    | \`\`                                              |
| Edit @    | [here](https://github.com/junxnone/opt/issues/98) |

-----

# strace

`strace`
追踪一个进程发出的**系统调用（syscall）**和收到的信号。程序在用户态的计算看不到，但**每次读写文件、网络收发、分配大块内存、等待锁**都会通过系统调用进入内核。因此
`strace` 能快速回答："**程序在内核里干了什么？为什么在等？**"
它属于**追踪**类工具，开销较大，见《[采样与追踪的区别](/0087_OPT_Method_SamplingTracing)》。

## 基本用法

``` bash
strace ./app args                    # 启动并追踪
strace -p PID                        # 附加到运行中的进程
strace -f -p PID                     # 同时追踪子进程/线程
strace -o trace.txt -f ./app         # 输出到文件
strace -e trace=openat,read,write ./app   # 只看指定系统调用
strace -e trace=network ./app        # 一类系统调用：network / file / memory / process / signal
strace -c ./app                      # 统计汇总（次数、总耗时、错误数）
strace -T ./app                      # 显示每个调用花费的时间 <0.000123>
strace -tt ./app                     # 显示微秒级时间戳
strace -y ./app                      # 文件描述符旁显示路径
```

输出示例：

    openat(AT_FDCWD, "/etc/ld.so.cache", O_RDONLY|O_CLOEXEC) = 3 <0.000021>
    read(3, "...", 832) = 832 <0.000010>
    futex(0x7f..., FUTEX_WAIT_PRIVATE, 0, NULL) = 0 <0.350112>

每行是：`系统调用名(参数) = 返回值 <耗时>`。第三行显示线程在 `futex` 上等了 **350
ms**，这是典型的**锁/条件变量等待**。

## 性能排查中的用途

| 问题            | 怎么用                                                                                                            |
| ------------- | -------------------------------------------------------------------------------------------------------------- |
| **程序为什么卡住？**  | `strace -p PID` 看停在哪个调用（`read`、`poll`、`futex`、`connect`…）                                                      |
| **系统调用太多/太碎** | `strace -c` 看哪类调用次数多、占时间多；例如大量小的 `read(…, 1)` 说明缺少缓冲，应改为大块读写                                                   |
| **文件访问异常**    | 过滤 `openat`，看是否反复打开同一文件、是否遍历不存在的路径（`ENOENT`），例如动态库搜索路径过长导致启动慢                                                  |
| **网络慢**       | `-e trace=network -T` 看 `connect`/`sendto`/`recvfrom` 的耗时                                                      |
| **内存分配行为**    | 过滤 `mmap`、`munmap`、`brk`，看是否频繁向内核申请/释放内存（分配器抖动，见《[jemalloc 与 tcmalloc](/0115_Mem_Allocator_JemallocTcmalloc)》） |
| **等锁**        | 大量 `futex` 且耗时长，见《[锁竞争](/0158_PARA_Sync_LockContention)》                                                       |
| **定位错误**      | 返回值 `-1 ENOENT`、`EACCES`、`EAGAIN` 等直接给出失败原因                                                                    |
| **没有源码时理解程序** | 看它打开了哪些文件、连接了哪里                                                                                                |

表中两列：「问题」，「怎么用」。

## strace -c 汇总

    % time     seconds  usecs/call     calls    errors syscall
     62.1      0.480000         240      2000           futex
     25.3      0.195000           2     97500           read
      ...

各列：时间占比、总秒数、平均每次耗时（μs）、调用次数、出错次数、系统调用名。**次数极多但每次很快**（如 `read` 97500 次、每次
2 μs）通常意味着可以**合并成批量操作**以减少系统调用开销。

## 开销与局限

  - **开销大**：`strace` 通过 `ptrace`
    在每次系统调用前后**停下被追踪进程**，系统调用密集的程序会慢**几倍到几十倍**，不适合在生产环境对热点进程长时间使用；
  - 只看**系统调用**，**看不到用户态计算**与**共享内存/原子操作**这类不进内核的同步；
  - 多线程要加 `-f`；
  - 追踪会改变时序，可能掩盖或引发竞态；
  - 低开销替代方案：
      - `perf trace`（基于 tracepoint，开销远低于 strace）；
      - `bpftrace`/eBPF，见《[eBPF 与 bpftrace](/0103_Tools_Linux_eBPF)》；
      - `strace --seccomp-bpf`（新版本，只在被追踪的系统调用上停止，需要 `-f`）；
      - `ltrace` 追踪库函数调用。

## 小结

  - `strace` 显示进程的**系统调用序列与耗时**，适合诊断**卡住、等待、文件/网络/内存行为**；
  - 常用组合：`-f -T -tt -e trace=…`，`-c` 做汇总；
  - **开销大**，生产环境慎用，可改用 `perf trace` 或 eBPF；
  - 与《[I/O 与同步等待](/0092_OPT_TMA_IOWait)》《[off-CPU
    分析](/0100_Tools_Linux_OffCPU)》配合定位等待来源。

## Reference

  - [strace](https://strace.io/)
  - [Brendan Gregg: strace Wow Much
    Syscall](https://www.brendangregg.com/blog/2014-05-11/strace-wow-much-syscall.html)
