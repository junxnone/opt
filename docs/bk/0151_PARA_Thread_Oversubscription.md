-----

| Title     | PARA Thread Oversubscription                       |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:34:33Z`                             |
| Updated @ | `2026-11-30T10:34:33Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/151) |

-----

# 超额订阅 Oversubscription

**超额订阅（Oversubscription）**
指**同时运行的活跃线程数超过可用的硬件线程数**（逻辑核数）。操作系统只能在核上**分时轮流**运行这些线程，带来频繁的**上下文切换、缓存失效、调度延迟**。在并行计算里，它常常**不增加吞吐，反而显著降低性能**，并且很容易**无意中**发生——比如
MPI 进程里每个进程又开了满核数的 OpenMP 线程，或多个库各自创建了线程池。

## 现象

``` mermaid
flowchart LR
    A["8 个逻辑核"] --> B["32 个活跃线程"]
    B --> C["OS 每个时间片切换线程"]
    C --> D["上下文切换开销 + 缓存/TLB 被冲刷 + 持锁线程被抢占"]
    D --> E["性能下降，抖动变大"]
```

图中：线程数是核数的 4 倍时，每个核上要轮流运行 4
个线程；每次切换都要保存/恢复寄存器、让出缓存，**持有锁的线程被换下**时，其他等待者白白空转。

## 为什么有害

| 问题                                  | 说明                                                                          |
| ----------------------------------- | --------------------------------------------------------------------------- |
| **上下文切换开销**                         | 直接成本约 1–5 μs（含内核调度），间接成本更大：新线程的数据不在缓存里，TLB 被刷新                              |
| **缓存与 NUMA 局部性破坏**                  | 线程被迁移到别的核/节点，缓存数据要重新加载，见《[NUMA](/0072_Mem_NUMA)》                            |
| **锁持有者被抢占（Lock Holder Preemption）** | 线程持锁时被换下，其他线程要等它重新被调度才能获得锁，自旋锁尤其糟糕，见《[锁竞争](/0158_PARA_Sync_LockContention)》 |
| **屏障/同步放大**                         | 并行区域结尾的屏障要等**最慢**的线程，被抢占的线程拖慢全体，见《[负载均衡](/0160_PARA_Sync_LoadBalance)》      |
| **自旋等待浪费**                          | OpenMP 等待线程默认会自旋一段时间（`OMP_WAIT_POLICY=active`），占用核却不干活，抢走真正有活线程的 CPU 时间     |
| **内存占用**                            | 每线程栈、私有数据成倍增加                                                               |
| **功耗与散热**                           | 无谓的忙碌                                                                       |

表中两列：「问题」，「说明」。

## 常见的"无意"超额订阅

| 场景               | 原因                                                                                  | 解决                                                                                                       |
| ---------------- | ----------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| **MPI + OpenMP** | 每个 MPI 进程默认用全部核数的 OpenMP 线程：8 进程 × 8 线程 = 64 个线程挤在 8 核上                             | 总线程数 = 进程数 × 线程数 = 核数，设置 `OMP_NUM_THREADS = 核数 / 每节点进程数`，见《[MPI + OpenMP 混合](/0162_PARA_OpenMPI_Hybrid)》 |
| **多个并行库叠加**      | OpenMP + TBB + MKL（各自有线程池）+ Python `multiprocessing`/PyTorch DataLoader 的多进程，每个都吃满核 | 统一限制各库线程数（`OMP_NUM_THREADS`、`MKL_NUM_THREADS`、TBB `global_control`），见下                                   |
| **嵌套并行**         | 并行区域里再调用并行库（外层 8 线程 × 内层 8 线程）                                                      | 关闭嵌套或限制内层线程数，见《[嵌套并行](/0153_PARA_OpenMP_Nested)》                                                         |
| **容器/云限额**       | 容器限制 CPU 配额（cgroup）为 4 核，但程序按宿主机 64 核创建线程                                           | 读取 cgroup 限额（新版 JVM/Go 可感知；C++/OpenMP 需手动设置）                                                             |
| **超线程**          | 把逻辑核数当物理核数                                                                          | 计算密集型任务按物理核数配置，视测量而定                                                                                     |
| **线程池 + 阻塞任务**   | 为解决阻塞而加线程，结果线程暴增                                                                    | 隔离阻塞任务，使用异步 I/O，见《[线程池](/0150_PARA_Thread_ThreadPool)》                                                   |
| **噪声邻居**         | 同一机器上其他进程占用核                                                                        | 隔离核（cgroup/cpuset、`isolcpus`）                                                                            |

表中三列：「场景」，「原因」，「解决」。

## 如何发现

``` bash
# 系统层
vmstat 1                 # r 列（运行队列）持续远大于核数；cs（上下文切换）很高
mpstat -P ALL 1          # 所有核 100% 而吞吐没增加
pidstat -w -p PID 1      # 非自愿上下文切换 nvcswch/s 很高
top -H -p PID            # 线程数
# 应用层
ls /proc/PID/task | wc -l       # 线程数
perf sched record / perf sched latency   # 调度延迟
```

  - **非自愿上下文切换多**（线程被抢占而不是主动等待）是超额订阅的典型信号，见《[vmstat mpstat
    pidstat](/0097_Tools_Linux_Vmstat)》；
  - **增加线程数时性能不升反降**，或曲线在核数处出现拐点，见《[Scalability](/0079_OPT_Method_Scalability)》；
  - VTune Threading 分析的 "Oversubscription" 指标，见《[Vtune
    Threading](/0065_Tools_Vtune_AT_Threading)》。

## 如何避免

### 1\. 控制各库线程数

``` bash
export OMP_NUM_THREADS=8            # OpenMP
export MKL_NUM_THREADS=8            # MKL（也可 MKL_DYNAMIC）
export OPENBLAS_NUM_THREADS=8       # OpenBLAS
export OMP_PROC_BIND=close OMP_PLACES=cores    # 绑核，避免迁移
export OMP_WAIT_POLICY=passive      # 等待线程睡眠而非自旋（在可能超额订阅时）
```

``` cpp
tbb::global_control gc(tbb::global_control::max_allowed_parallelism, 8);   // oneTBB
```

### 2\. 一次设计整体并行度

**总活跃线程数 = 进程数 × 每进程线程数 ≤ 逻辑核数**。多层并行（MPI × OpenMP × SIMD）要统一规划，见《[SPMD
与 SIMD](/0141_PARA_Theory_SPMD)》。

### 3\. 绑核与隔离

`taskset`、`numactl`、cgroup cpuset、MPI 的绑核选项（`--bind-to core --map-by
...`），保证线程**各占其位**，见《[OpenMP 绑核](/0027_PARA_OpenMP_BindCore)》。

### 4\. 使用任务调度而不是线程

用**任务式**运行时（TBB、OpenMP task）：线程数固定为核数，任务数可以远多于线程数，由运行时调度，**不创建额外线程**。

### 5\. 阻塞型工作用异步或单独线程池

I/O 等待不应占用计算线程池的线程，见《[I/O 与同步等待](/0092_OPT_TMA_IOWait)》。

## 超线程与"适度超额"

  - 超线程（SMT）把一个物理核呈现为 2 个逻辑核，**共享执行单元和缓存**；对**访存延迟受限**的程序，两个线程互相填补空闲，常有
    10%–30%
    的收益；对**计算密集、已经把执行单元塞满**的程序，收益很小甚至为负，见硬件系列《[超线程](https://junxnone.github.io/xwiki/#/0295_Hardware_CPU_HT)》；
  - 线程数 = 逻辑核数在 I/O 与计算混合时是合理的，但\*\*"超过逻辑核数"在计算密集场景几乎没有好处\*\*；
  - 所以**扫描线程数**（1…逻辑核数…超过）找拐点，是确定合适线程数的最可靠方法。

## 小结

  - 超额订阅 = **活跃线程数 \> 逻辑核数**，导致**上下文切换、缓存失效、锁持有者被抢占、屏障放大**；
  - 常见于 **MPI×OpenMP、多库叠加、嵌套并行、容器限额**；
  - 用 `vmstat`、`pidstat -w`、VTune 发现，用**统一设置线程数、绑核、任务式运行时、隔离阻塞任务**避免；
  - **总线程数要整体规划**，并扫描线程数确定最优点。

## Reference

  - [OpenMP: Environment
    Variables](https://www.openmp.org/specifications/)
