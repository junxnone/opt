---
Title | OPT Method SamplingTracing
-- | --
Created @ | `2026-11-30T10:09:14Z`
Updated @| `2026-11-30T10:09:14Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/opt/issues/87)

---
# 采样与追踪的区别

剖析（Profiling）工具大体分两种工作方式：**采样（Sampling）** 和 **追踪（Tracing）**。它们回答的问题不同、开销不同、适合的场景不同。选错方式，要么看不到问题，要么测量本身就改变了程序行为。

## 两种方式

```mermaid
flowchart LR
    subgraph S["采样 Sampling"]
        s1["定时中断 (如每 1 ms)"] --> s2["记录当前指令/调用栈"] --> s3["统计各函数出现次数 → 估计耗时占比"]
    end
    subgraph T["追踪 Tracing"]
        t1["在事件点埋点/钩子<br/>(函数入口出口、系统调用、锁)"] --> t2["记录每一次事件及时间戳"] --> t3["得到完整事件序列"]
    end
```

图中：

- **采样**：每隔固定时间（或每 N 个硬件事件，如每 100 万个周期）打断程序，记录**此刻在执行什么**；样本越多，统计越接近真实占比；
- **追踪**：在感兴趣的事件上**记录每一次发生**，得到精确的计数和时序，而不是统计估计。

## 对比

| 维度 | 采样 | 追踪 |
| -- | -- | -- |
| **回答的问题** | 时间花在哪些代码上（热点） | 事件发生了几次、顺序和间隔如何 |
| **开销** | 低且可控（取决于采样频率） | 事件多时开销大，可能显著扰动程序 |
| **精度** | 统计估计；短函数、低频事件可能漏掉 | 精确，不遗漏 |
| **适合** | 找 CPU 热点、长期线上剖析 | 分析时序、延迟来源、调用关系、因果链、偶发慢请求 |
| **输出** | 热点函数、火焰图 | 时间线、事件日志、调用次数 |
| **典型工具** | `perf record`、VTune Hotspots、gprof(采样部分) | `strace`、`ltrace`、`bpftrace`/eBPF、LTTng、VTune ITT API、Chrome Trace |

表中三列：「维度」，「采样」，「追踪」。

## 采样的细节

1. **基于时间的采样**（如 `perf record -F 99`）：适合找 **CPU 热点**；会忽略**不在 CPU 上**的时间（阻塞、等锁、睡眠），这类要用 off-CPU 分析，见《[off-CPU 分析](/0100_Tools_Linux_OffCPU)》；
2. **基于事件的采样**（如每 N 次 cache-miss 采一个样）：可以把**硬件事件归因到代码**，见《[PMU 与 perf](https://junxnone.github.io/xwiki/#/0410_Hardware_PMUs_Perf)》；
3. **采样频率**：频率越高，分辨率越好，开销越大；避免使用整数倍于系统周期活动的频率（如 100 Hz），否则可能与周期行为同步产生偏差，常用 99 Hz；
4. **skid（滑移）**：硬件中断触发到记录 IP 之间有延迟，归因可能偏移几条指令，精确采样见 PEBS；
5. **调用栈**：需要帧指针、DWARF 或 LBR 才能还原完整栈，编译时加 `-fno-omit-frame-pointer` 最简单，见《[编译优化选项](/0080_OPT_Compiler_Flags)》。

## 追踪的细节

1. **静态追踪点**：代码中预置（内核 tracepoint、USDT 探针），开销小、稳定；
2. **动态追踪**：运行时插入探针（kprobe、uprobe、eBPF），无需改代码，见《[eBPF 与 bpftrace](/0103_Tools_Linux_eBPF)》；
3. **开销随事件频率增长**：`strace` 每个系统调用都要停下来，可使程序慢几倍到几十倍，不适合高频场景，见《[strace](/0098_Tools_Linux_Strace)》；
4. **时间戳与时钟**：追踪依赖高精度时钟，见硬件系列《[定时器与 TSC](https://junxnone.github.io/xwiki/#/0427_Hardware_CPU_Timer)》；
5. **数据量**：高频追踪产生海量数据，需要过滤、聚合（如 eBPF 在内核内聚合）。

## 如何选择

| 问题 | 选择 |
| -- | -- |
| "CPU 时间花在哪？" | **采样**（perf、VTune Hotspots） |
| "为什么这一次请求特别慢？" | **追踪**（分布式追踪、eBPF、事件时间线） |
| "程序为什么在等？" | **追踪/off-CPU 采样**（锁、I/O、调度） |
| "系统调用太多吗？" | **追踪**（`strace -c`） |
| "线上长期监控" | **低频采样 + 聚合** |
| "函数被调用了多少次？" | **追踪/插桩**（采样无法得到准确调用次数） |

表中两列：「问题」，「选择」。

## 小结

- **采样 = 低开销的统计热点**，**追踪 = 完整事件记录**；
- 采样看不到不占 CPU 的等待，追踪的开销随事件量增大；
- 先用**采样**找热点，必要时对可疑区域用**追踪**看时序；
- 注意工具自身的**开销与偏差**。

## Reference

- [Brendan Gregg: perf Examples](https://www.brendangregg.com/perf.html)
- [Linux kernel: Tracing](https://www.kernel.org/doc/html/latest/trace/index.html)

