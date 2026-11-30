-----

| Title     | Tools Linux OffCPU                                 |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:15:39Z`                             |
| Updated @ | `2026-11-30T10:15:39Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/100) |

-----

# off-CPU 分析

**CPU 剖析（On-CPU）只能看到线程"正在运行"的时间**。如果一个请求耗时 100 ms，其中 90 ms
在**等待磁盘、等锁、等网络、被调度出去**，on-CPU 火焰图只会显示那 10
ms。**off-CPU 分析**关注的就是线程**不在 CPU
上**的时间：**它被阻塞在哪里，阻塞了多久，为什么**。判断是否需要它，见《[I/O
与同步等待](/0092_OPT_TMA_IOWait)》。

## On-CPU 与 Off-CPU

``` mermaid
flowchart LR
    A["线程墙上时间"] --> B["On-CPU<br/>正在执行 → CPU 采样可见"]
    A --> C["Off-CPU<br/>被阻塞或排队 → 需要专门分析"]
    C --> C1["等 I/O（磁盘/网络）"]
    C --> C2["等锁/条件变量/信号量"]
    C --> C3["睡眠、定时器"]
    C --> C4["Runnable 等调度（运行队列排队）"]
    C --> C5["缺页换入"]
```

图中：

  - 墙上时间等于 **On-CPU + Off-CPU**；
  - Off-CPU 包含多种原因：**阻塞在 I/O、锁、睡眠、等待调度、缺页**；
  - 要优化的是**延迟**（尤其是尾延迟）而不是 CPU 使用率时，Off-CPU 往往才是关键。

## 基本方法

Off-CPU 分析的核心是：**在线程被调度出 CPU 时记录时间戳和调用栈，在重新被调度回来时计算阻塞时长，按调用栈累加**。

$$ T\_{\\text{off}}(\\text{stack}) = \\sum\_{\\text{阻塞事件}}
\\left(t\_{\\text{resume}} - t\_{\\text{switch-out}}\\right) $$

其中：

  - $T\_{\\text{off}}(\\text{stack})$：某个调用栈累计的阻塞时间；
  - $t\_{\\text{switch-out}}$：线程被切出 CPU 的时刻；
  - $t\_{\\text{resume}}$：线程重新被调度回 CPU 的时刻。

得到的结果用**Off-CPU
火焰图**呈现，宽度表示**累计阻塞时间**，见《[火焰图](/0099_Tools_Linux_FlameGraph)》。

## 采集方法

### 1\. eBPF/bcc/bpftrace（推荐，开销低）

``` bash
# bcc 工具：offcputime，输出可直接转成火焰图（折叠格式）
sudo offcputime-bpfcc -df -p PID 30 > out.stacks
./flamegraph.pl --color=io --title="Off-CPU Time Flame Graph" --countname=us < out.stacks > offcpu.svg

# bpftrace 简易统计：按调用栈统计 sched_switch 间隔
sudo bpftrace -e 'tracepoint:sched:sched_switch { @start[args->prev_pid] = nsecs; }
                  tracepoint:sched:sched_switch /@start[args->next_pid]/ {
                    @us[kstack] = hist((nsecs - @start[args->next_pid]) / 1000); delete(@start[args->next_pid]); }'
```

在内核中聚合，只有汇总结果传回用户态，**开销远小于记录每个事件**。见《[eBPF 与
bpftrace](/0103_Tools_Linux_eBPF)》。

### 2\. perf sched / perf trace

``` bash
sudo perf sched record -- sleep 10
sudo perf sched latency            # 每个任务的调度延迟（Runnable 排队时间）
sudo perf sched timehist           # 逐事件时间线
```

注意 `perf sched` 要记录**每次调度事件**，繁忙系统上数据量和开销都很大。

### 3\. VTune

VTune 的 **Threading** 与
**Hotspots**（用户态采样+追踪）分析会显示**等待时间**与同步对象，见《[Vtune
Threading](/0065_Tools_Vtune_AT_Threading)》。

### 4\. 应用层插桩

用日志/追踪记录关键步骤耗时，如锁获取等待时间、I/O 调用耗时，最直接，缺点是需要改代码。

## 解读

| 看到的栈                                     | 含义                     | 处理                                                  |
| ---------------------------------------- | ---------------------- | --------------------------------------------------- |
| `futex_wait` / `pthread_mutex_lock`      | 等锁或条件变量                | 缩小临界区、减少争用，见《[锁竞争](/0158_PARA_Sync_LockContention)》 |
| `io_schedule` / `blk_*` / `wait_on_page` | 等磁盘 I/O                | 优化 I/O 模式、加缓存，见《[I/O 与同步等待](/0092_OPT_TMA_IOWait)》  |
| `epoll_wait` / `poll` / `select`         | 空闲等待事件（**多半正常**，线程没活干） | 区分"空闲等待"与"阻塞关键路径的等待"                                |
| `sk_wait_data` / `tcp_recvmsg`           | 等网络数据                  | 查对端、网络                                              |
| `schedule_timeout` / `nanosleep`         | 主动睡眠                   | 检查代码中的 sleep                                        |
| `do_page_fault` / `swap`                 | 缺页/换入                  | 查内存压力                                               |

表中三列：「看到的栈」，「含义」，「处理」。

## 注意

1.  **不要把"空闲等待"当成问题**：工作线程在 `epoll_wait` 等新请求是正常的。要关注的是**在请求关键路径上**的阻塞；
2.  **Runnable 排队**（等 CPU）不是由于线程自己阻塞，而是 CPU 不够，要看运行队列与
    `schedstat`，见《[vmstat mpstat
    pidstat](/0097_Tools_Linux_Vmstat)》；
3.  阻塞栈要看到**用户态函数**才有意义，需要**完整调用栈与符号**；
4.  Off-CPU 总时间可能远大于 On-CPU（很多线程在等），要**限定到关注的线程或请求**；
5.  开销与风险：高频事件追踪要用 eBPF 内核内聚合，避免对生产系统造成影响。

## 小结

  - Off-CPU 分析回答"**线程为什么没在运行**"：阻塞于 I/O、锁、睡眠、调度、缺页；
  - 方法是**记录切出/切入并按调用栈累计阻塞时间**，用 **Off-CPU 火焰图**呈现；
  - 首选 **eBPF（offcputime）**，也可用 perf sched、VTune；
  - 区分**空闲等待**与**关键路径阻塞**。

## Reference

  - [Brendan Gregg: Off-CPU
    Analysis](https://www.brendangregg.com/offcpuanalysis.html)
  - [iovisor/bcc:
    offcputime](https://github.com/iovisor/bcc/blob/master/tools/offcputime_example.txt)
