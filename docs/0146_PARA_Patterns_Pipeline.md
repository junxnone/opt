---
Title | PARA Patterns Pipeline
-- | --
Created @ | `2026-11-30T10:34:18Z`
Updated @| `2026-11-30T10:34:18Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/opt/issues/146)

---
# Pipeline

**Pipeline（流水线）** 把一项工作拆成**多个顺序阶段**，**不同的数据项同时处于不同的阶段**：当第 1 个数据在阶段 2 时，第 2 个数据已经在阶段 1，第 0 个数据在阶段 3。它是**任务并行**的经典形式，用于流式数据处理（视频、日志、网络包、编译、ETL）。与 CPU 指令流水线、《[Software Pipelining](/0129_Loop_SoftwarePipelining)》的思想一致。总览见《[Parallel Patterns](/0014_PARA_Patterns)》。

## 结构

```mermaid
flowchart LR
    I["输入流<br/>d0 d1 d2 d3 …"] --> S1["阶段 1<br/>读取/解码"] --> S2["阶段 2<br/>处理"] --> S3["阶段 3<br/>编码/写出"] --> O["输出流"]
```

图中：每个阶段由**独立的线程（或线程组）** 执行，阶段之间用**队列/缓冲**传递数据；稳态下 3 个阶段**同时忙碌**，分别处理 3 个不同的数据项。

时间线（每个方格是一个阶段处理一个数据项）：

| 时间 → | t1 | t2 | t3 | t4 | t5 |
| -- | -- | -- | -- | -- | -- |
| 阶段 1 | d0 | d1 | d2 | d3 | d4 |
| 阶段 2 |  | d0 | d1 | d2 | d3 |
| 阶段 3 |  |  | d0 | d1 | d2 |

表中：起始（t1–t2）是**填充**（fill），之后稳态下每一时刻 3 个阶段都在工作，结束时有**排空**（drain）。

## 性能分析

设各阶段单个数据项的处理时间为 $t_1, t_2, \dots, t_k$：

$$
\text{吞吐} = \frac{1}{\max_i t_i},\qquad
\text{单项延迟} \ge \sum_{i=1}^{k} t_i
$$

其中：

- $\max_i t_i$：**最慢阶段（瓶颈阶段）** 的耗时，决定流水线吞吐；
- $\sum t_i$：数据项穿过所有阶段的总时间（加上队列等待），即单项延迟，**流水线不降低单项延迟，只提高吞吐**，见《[Latency 与 Throughput](/0078_OPT_Method_LatencyThroughput)》；
- 总完成时间（$n$ 项）约为 $\sum t_i + (n-1)\max t_i$。

加速比上限：

$$
S \le \frac{\sum_i t_i}{\max_i t_i}\le k
$$

最多是阶段数 $k$。**各阶段耗时越均衡，加速越接近 $k$**。若一个阶段是另一个的 3 倍，整体速度由它决定，其他阶段大部分时间在**空等**。

## 阶段类型（以 TBB pipeline 为例）

| 阶段类型 | 说明 |
| -- | -- |
| **串行有序（serial_in_order）** | 一次只处理一个数据项，**保持顺序**（如读文件、按序输出） |
| **串行乱序（serial_out_of_order）** | 一次一个，但不保证与输入顺序一致 |
| **并行（parallel）** | **同时处理多个数据项**（无状态的纯计算阶段），可用多个线程并行 |

表中两列：「阶段类型」，「说明」。典型布局：**串行读入 → 并行处理 → 串行有序写出**。并行阶段可以缓解瓶颈（把慢阶段并行化，等于提高其"有效速度"）。

## 实现方式

### TBB `parallel_pipeline`

```cpp
tbb::parallel_pipeline(
    /*max_number_of_live_tokens=*/ 8,
    tbb::make_filter<void, Frame*>(tbb::filter_mode::serial_in_order,   // 阶段 1：读帧
        [&](tbb::flow_control& fc) -> Frame* { if (!more()) { fc.stop(); return nullptr; } return read_frame(); }) &
    tbb::make_filter<Frame*, Frame*>(tbb::filter_mode::parallel,        // 阶段 2：并行处理
        [&](Frame* f) { process(f); return f; }) &
    tbb::make_filter<Frame*, void>(tbb::filter_mode::serial_in_order,   // 阶段 3：按序写出
        [&](Frame* f) { write(f); delete f; }));
```

`max_number_of_live_tokens` 限制**在途数据项数量**，防止中间队列无限增长耗尽内存，也控制延迟；见《[parallel_for 与 parallel_reduce](/0154_PARA_TBB_ParallelFor)》《[Flow Graph](/0155_PARA_TBB_FlowGraph)》。

### 线程 + 队列（手写）

每个阶段一个线程，阶段之间用**有界线程安全队列**（阻塞或无锁）连接；队列**有界**才能产生**反压（backpressure）**：下游慢时上游自动停下来，避免内存暴涨。

### 其他

- **GStreamer/FFmpeg** 的 pipeline 就是这个思想（元素之间用队列），见 AI 系列多媒体文章；
- **OpenMP**：用 `task` + `depend` 表达阶段依赖；
- **GPU**：多个 stream 重叠 H2D 拷贝、计算、D2H 拷贝，是流水线，见《[Stream 与异步](/0178_GPU_CUDA_Stream)》；
- **CPU 指令流水线**：硬件层面的同样概念，见硬件系列《[流水线](https://junxnone.github.io/xwiki/#/0359_Hardware_CPU_Pipeline)》。

## 设计要点

| 要点 | 说明 |
| -- | -- |
| **均衡阶段** | 把耗时长的阶段拆分成更细的阶段，或将其并行化；用 profile 找出瓶颈阶段 |
| **反压与有界队列** | 队列有界，防止无限堆积、控制内存与延迟 |
| **粒度** | 数据项太小，队列/同步开销占比大；太大，延迟增大、填充/排空时间长，常批量化 |
| **保序** | 需要输出顺序与输入一致时，用有序阶段或带序号的重排缓冲 |
| **缓存局部性** | 数据在阶段间切换线程会**离开缓存**（线程间迁移），可让一个线程"带着"数据完成多个阶段（融合相邻阶段） |
| **线程数与核数** | 阶段线程总数不应远超核数（超额订阅），见《[超额订阅](/0151_PARA_Thread_Oversubscription)》 |
| **I/O 阶段** | 阻塞的 I/O 阶段与计算阶段重叠，是流水线的重要收益来源 |
| **错误处理与终止** | 需要在流中传播结束标记（EOS）与异常 |

表中两列：「要点」，「说明」。

## 流水线 vs 数据并行

| 对比 | 流水线 | 数据并行（Map） |
| -- | -- | -- |
| 并行度 | **受阶段数限制** | 随数据量增长 |
| 单项延迟 | 不降低（甚至略升） | 可降低（若单项也被并行） |
| 适合 | 阶段间有顺序依赖的流式处理；阶段使用不同资源（I/O、CPU、GPU） | 对独立数据做同一操作 |
| 扩展性 | 一般 | 好 |

表中三列：「对比」，「流水线」，「数据并行」。两者**可以组合**：流水线的某个阶段内部做数据并行（如 TBB 的 parallel 阶段），见《[任务并行与数据并行](/0140_PARA_Theory_TaskDataParallel)》。

## 评估

1. 测量**每个阶段的耗时与利用率**（等待输入/输出的时间占比）；
2. **吞吐是否等于 $1/\max t_i$**；偏低说明队列/同步开销或某阶段被干扰；
3. 观察**队列长度**：持续满 → 下游是瓶颈；持续空 → 上游是瓶颈；
4. 用 VTune/追踪工具看线程时间线，见《[Vtune Threading](/0065_Tools_Vtune_AT_Threading)》《[off-CPU 分析](/0100_Tools_Linux_OffCPU)》。

## 小结

- 流水线 = **多阶段顺序处理，不同数据项同时处于不同阶段**；
- 吞吐由**最慢阶段**决定，加速比最多为阶段数；**不降低单项延迟**；
- 关键：**均衡阶段、有界队列与反压、保序、粒度**；
- 与数据并行组合：串行读入 → **并行处理** → 串行写出。

## Reference

- McCool et al., *Structured Parallel Programming*, Pipeline 章节

