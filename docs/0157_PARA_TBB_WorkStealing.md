---
Title | PARA TBB WorkStealing
-- | --
Created @ | `2026-11-30T10:39:54Z`
Updated @| `2026-11-30T10:39:54Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/opt/issues/157)

---
# Work Stealing

**工作窃取（Work Stealing）** 是任务并行运行时的**核心调度算法**：每个线程维护自己的**任务队列**，优先执行本地任务；**当本地队列空了，就去"偷"其他线程队列里的任务**。它让**大量动态产生的小任务**能自动均衡到各个核上，**调度开销低、缓存局部性好**。Cilk、TBB、Java Fork/Join、Rust rayon、Go 调度器、.NET TPL 都用它。使用见《[Fork-Join](/0147_PARA_Patterns_ForkJoin)》《[parallel_for 与 parallel_reduce](/0154_PARA_TBB_ParallelFor)》。

## 要解决的问题

任务并行（尤其递归的 fork-join）会**动态产生任务**，事先无法知道每个任务多大，静态划分会负载不均。集中式的**全局任务队列**则所有线程争用同一把锁，不可扩展：

| 调度方式 | 问题 |
| -- | -- |
| **静态划分** | 任务耗时不均时，有的线程早早空闲 |
| **全局共享队列** | 所有线程竞争同一队列，**锁竞争严重**，见《[锁竞争](/0158_PARA_Sync_LockContention)》；缓存局部性差（任务被任意线程执行） |
| **工作窃取** | 本地队列几乎无竞争，**只有空闲时才产生跨线程操作** |

表中两列：「调度方式」，「问题」。

## 基本机制

```mermaid
flowchart LR
    subgraph T0["线程 0 的双端队列 (deque)"]
        direction TB
        t0a["头部（被窃取端）：最老/最大的任务"]
        t0b["…"]
        t0c["尾部（本线程使用端）：最新/最小的任务"]
    end
    subgraph T1["线程 1（空闲）"]
        s["偷取 → 从线程 0 的头部拿一个任务"]
    end
    t0c -->|"本线程：从尾部 push / pop（LIFO）"| T0
    t0a -.->|"窃取者：从头部 steal（FIFO）"| s
```

图中：

- 每个线程有一个**双端队列（deque）**，**本线程只操作尾部**：fork 新任务时 `push`，要任务时 `pop`（**后进先出，LIFO**），这类似递归的**深度优先执行**，工作集小、缓存友好；
- 空闲线程（"窃贼"）随机选一个**受害者**，从其队列的**头部**偷取（**先进先出，FIFO**）——头部是**最老、通常也是最大**（离递归根最近）的任务，**偷一次得到较多工作，减少后续窃取次数**；
- 绝大多数时间线程只操作自己的队列尾部，**几乎没有同步**；只有队列被偷空/刚好剩一个任务时，才需要精细的同步（Chase-Lev deque 算法）。

## 为什么高效：理论保证

对一个 Work 为 $T_1$、Span 为 $T_\infty$ 的计算，使用工作窃取调度器的期望执行时间满足：

$$
T_p \le \frac{T_1}{p} + O(T_\infty)
$$

其中：

- $T_p$：$p$ 个线程上的执行时间；
- $T_1/p$：理想的均摊工作量；
- $T_\infty$：关键路径长度；
- 额外的 $O(T_\infty)$ 来自窃取过程的开销；窃取次数的期望为 $O(p\,T_\infty)$，与总工作量 $T_1$ 无关（Blumofe-Leiserson），所以**在并行度足够（$T_1/T_\infty \gg p$）时接近线性加速**，见《[Work 与 Span](/0089_OPT_Model_WorkSpan)》。

## 实现与策略要点

| 要点 | 说明 |
| -- | -- |
| **Chase-Lev deque** | 一种无锁/低锁的双端队列：所有者操作尾部（无需原子 RMW 的快速路径），窃贼从头部用 CAS 偷；使用原子操作与内存屏障，见硬件系列《[原子操作](https://junxnone.github.io/xwiki/#/0409_Hardware_CPU_Atomics)》《[内存模型](https://junxnone.github.io/xwiki/#/0408_Hardware_CPU_MemoryModel)》 |
| **窃取策略** | 随机选受害者最常用；也有层次化（先偷同一 NUMA 节点/同一核簇的，再偷远处），降低跨节点代价 |
| **偷多少** | 偷一个任务，或偷队列的一半（steal-half） |
| **空闲处理** | 偷不到任务时先自旋再退避，最后**睡眠**（避免空转浪费功耗，又要保证有新任务时能唤醒） |
| **fork 时谁继续执行** | **Child stealing**（子任务入队，父继续）与 **Continuation stealing**（执行子任务，把父的"续体"入队，Cilk 采用）两种策略，影响空间使用与理论界限 |
| **任务数量限制** | 任务过多占用内存；运行时会在队列过深时直接串行执行（"inline"） |

表中两列：「要点」，「说明」。

## 带来的实用性质

1. **自动负载均衡**：任务不均匀、不可预测时，空闲线程自动找活干；
2. **缓存局部性**：本地 LIFO 执行让刚生成的子任务（数据还在缓存）先执行；
3. **低开销**：fork/join 的本地操作很便宜（几十 ns），支持细粒度任务；
4. **可组合**：嵌套并行不会产生线程爆炸（共享同一个线程池），见《[嵌套并行](/0153_PARA_OpenMP_Nested)》；
5. **与硬件线程数无关**：程序写成"尽量多的并行任务"，运行时按实际核数调度（"并行松弛 parallel slackness"）。

## 局限与注意

| 问题 | 说明 |
| -- | -- |
| **任务粒度** | 任务太小，**窃取与调度的开销**占主导；要有**阈值/cutoff**，见《[Fork-Join](/0147_PARA_Patterns_ForkJoin)》 |
| **不适合阻塞任务** | 任务长时间阻塞（I/O、等锁）会占住工作线程，可能导致死锁/饥饿，见《[线程池](/0150_PARA_Thread_ThreadPool)》 |
| **数据局部性被破坏** | 被偷走的任务在另一个核上执行，**数据要从原核缓存迁移**；NUMA 机器上跨节点偷取代价高（可用层次化窃取与亲和 partitioner，见《[parallel_for 与 parallel_reduce](/0154_PARA_TBB_ParallelFor)》） |
| **确定性** | 调度顺序不确定，浮点归约结果可能不同，见《[Reduction](/0144_PARA_Patterns_Reduction)》 |
| **长依赖链** | 并行度由 Span 限制，窃取救不了串行部分 |
| **伪共享** | 任务写相邻数据时仍会产生，见《[Memory Cacheline](/0036_Mem_CacheLine)》 |

表中两列：「问题」，「说明」。

## 与其他调度的对比：work sharing

**Work sharing（工作共享/推送）**：新任务产生时，**主动分发**给其他线程（可能是空闲的），如 OpenMP 的 `dynamic` 调度从共享队列领任务。它的缺点是**每个任务都要经过共享结构**（原子/锁），开销随线程数增长；工作窃取只在**需要时**才迁移任务，**迁移次数少得多**。

## 在真实运行时中

- **oneTBB**：每个线程一个任务队列，任务窃取 + `auto_partitioner` 自适应分块；`task_arena`/`task_group` 控制并发；
- **Cilk Plus / OpenCilk**：`cilk_spawn`/`cilk_sync` + 工作窃取，理论保证来源；
- **OpenMP tasks**：实现各异（GNU libgomp 用共享队列 + 优化，LLVM libomp 用每线程 deque 与窃取），见《[OpenMP Task](/0019_PARA_OpenMP_Task)》；
- **Rust rayon、Java ForkJoinPool、Go runtime、.NET ThreadPool** 同属此类。

## 小结

- 工作窃取 = **每线程本地 deque（LIFO 本地执行）+ 空闲线程从别人头部（FIFO）偷任务**；
- 保证 $T_p\le T_1/p+O(T_\infty)$，**自动均衡、局部性好、开销低、可组合**；
- 注意**任务粒度、阻塞任务、NUMA 跨节点窃取、浮点不可复现**；
- 是 TBB、Cilk、rayon 等运行时的基础。

## Reference

- Blumofe & Leiserson, *Scheduling Multithreaded Computations by Work Stealing*, JACM 1999
- Chase & Lev, *Dynamic Circular Work-Stealing Deque*, SPAA 2005

