-----

| Title     | PARA OpenMPI Hybrid                                |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:40:10Z`                             |
| Updated @ | `2026-11-30T10:40:10Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/162) |

-----

# MPI + OpenMP 混合

**混合并行（Hybrid MPI+OpenMP）** 用 **MPI 负责节点间（或 NUMA 域间）的分布式内存并行**，用
**OpenMP 负责节点内（核间）的共享内存并行**。现代超算/集群每个节点有几十到上百个核，纯
MPI（每个核一个进程）会带来**内存占用高、通信量大、进程数过多**等问题；混合模式可以**减少进程数、共享数据、降低通信开销**，但要**精心配置线程数与绑核**，否则很容易**超额订阅**。MPI
基础见《[OpenMPI](/0035_PARA_OpenMPI)》《[点对点通信](/0161_PARA_OpenMPI_PointToPoint)》，OpenMP
见《[OpenMP](/0032_PARA_OpenMP)》。

## 分层结构

``` mermaid
flowchart TB
    C["集群"] --> N0["节点 0<br/>MPI 进程 0 (OpenMP 8 线程) + MPI 进程 1 (8 线程)"]
    C --> N1["节点 1<br/>MPI 进程 2 (8 线程) + MPI 进程 3 (8 线程)"]
    N0 -. "MPI 通信（网络/共享内存）" .-> N1
    N0 --> P0["进程内：OpenMP 线程共享内存，线程再用 SIMD"]
```

图中：

  - 每个节点启动**少量 MPI 进程**（常按 NUMA 域/插槽划分，如每插槽一个进程）；
  - 每个进程内用 **OpenMP 线程**占满它负责的核；线程共享进程的内存；
  - 通信主要是**进程间 MPI**；进程内线程通过共享内存直接访问数据；
  - 再下一层是 SIMD，见《[SPMD 与 SIMD](/0141_PARA_Theory_SPMD)》。

## 为什么用混合

| 收益            | 说明                                                                   |
| ------------- | -------------------------------------------------------------------- |
| **降低内存占用**    | 纯 MPI 中每个进程有自己的数据副本（尤其**幽灵区/halo**、表、查找数据）；混合下一个节点内的线程**共享**一份       |
| **减少通信**      | 进程数减少，**halo 交换**的表面积/消息数减少；集合通信的参与者变少，规模扩展性更好                       |
| **更好的负载均衡**   | 节点内用 OpenMP 动态调度均衡，进程间只需粗粒度均衡，见《[负载均衡](/0160_PARA_Sync_LoadBalance)》 |
| **贴合硬件层次**    | 节点间网络 ↔ MPI；NUMA 域内共享内存 ↔ OpenMP                                     |
| **减少 MPI 开销** | 每个 MPI 进程有缓冲、连接、元数据资源（超大规模时占用显著）                                     |
| **算法适配**      | 一些算法（如共享的大表、粗网格求解）更适合共享内存                                            |

表中两列：「收益」，「说明」。

代价：**编程更复杂**，要同时管理两层并行，**线程安全的 MPI 调用**，以及**配置错误导致的性能问题**。

## 线程支持级别

MPI 在多线程程序里使用时要用 `MPI_Init_thread` 请求线程支持级别：

| 级别                      | 含义                                |
| ----------------------- | --------------------------------- |
| `MPI_THREAD_SINGLE`     | 只有一个线程                            |
| `MPI_THREAD_FUNNELED`   | 多线程，但**只有主线程**调用 MPI（最常见、最容易）     |
| `MPI_THREAD_SERIALIZED` | 多线程可以调用 MPI，但**同一时刻只有一个**（需要用户同步） |
| `MPI_THREAD_MULTIPLE`   | **任意线程随时**可调用 MPI（最灵活，通常有额外锁开销）   |

表中两列：「级别」，「含义」。

``` c
int provided;
MPI_Init_thread(&argc, &argv, MPI_THREAD_FUNNELED, &provided);
if (provided < MPI_THREAD_FUNNELED) MPI_Abort(MPI_COMM_WORLD, 1);

#pragma omp parallel
{
    #pragma omp for
    for (...) compute_interior(...);                 // 线程并行计算
    #pragma omp master
    { MPI_Sendrecv(...); }                           // FUNNELED：仅主线程做通信
    #pragma omp barrier
    #pragma omp for
    for (...) compute_boundary(...);
}
```

要点：用 `FUNNELED` 时，通信放在 `master` 区域（或 `single` 且必须是主线程）；需要线程并发通信才用
`MULTIPLE`。可以让**通信线程与计算线程重叠**（部分线程专门处理 MPI，其余计算）。

## 进程与线程的配置

核心原则：**进程数 × 每进程线程数 ≤
节点的核数**（再多就是超额订阅，见《[超额订阅](/0151_PARA_Thread_Oversubscription)》）。

### 常见布局（以双路节点，每路 32 核，共 64 核为例）

| 布局                  | 进程/节点 | 线程/进程  | 说明                                                                                               |
| ------------------- | ----- | ------ | ------------------------------------------------------------------------------------------------ |
| 纯 MPI               | 64    | 1      | 进程多、内存副本多                                                                                        |
| **每 NUMA 域/插槽一个进程** | **2** | **32** | 常见推荐：每进程占一个插槽，线程共享本地内存，避免跨 NUMA                                                                  |
| 每 L3 域/CCX 一个进程     | 8     | 8      | AMD 多 CCD 架构常见：按缓存域划分，见硬件系列《[AMD CPU](https://junxnone.github.io/xwiki/#/0431_Hardware_CPU_AMD)》 |
| 每节点一个进程             | 1     | 64     | 线程跨 NUMA，需 first-touch 与亲和策略                                                                     |

表中四列：「布局」，「进程/节点」，「线程/进程」，「说明」。**最佳布局取决于应用，要扫描测量**，见《[强扩展与弱扩展](/0142_PARA_Theory_Scaling)》。

### 启动与绑核

``` bash
# Intel MPI / OpenMPI / MPICH 的例子（语法随实现而异，以对应文档为准）
export OMP_NUM_THREADS=32
export OMP_PLACES=cores
export OMP_PROC_BIND=close
mpirun -np 4 --map-by ppr:2:node --bind-to socket ./app          # OpenMPI：每节点 2 个进程，各绑一个插槽
mpiexec -n 4 -ppn 2 -genv I_MPI_PIN_DOMAIN=socket ./app          # Intel MPI：按插槽划分 pinning domain
srun --ntasks-per-node=2 --cpus-per-task=32 --cpu-bind=cores ./app   # Slurm
```

要点：

  - **MPI 绑定的单位（socket/NUMA/L3）要与 OpenMP 线程数匹配**：给每个进程一个**域**，进程内线程在域内用
    `OMP_PROC_BIND=close` 绑核；
  - 若 MPI 没有绑核（线程继承"整个节点"的亲和），OpenMP 线程可能**全部挤到一起或跨 NUMA**；
  - 验证：`OMP_DISPLAY_AFFINITY=true`、`I_MPI_DEBUG=4`、`--report-bindings`
    查看实际绑定，见《[OpenMP
    绑核](/0027_PARA_OpenMP_BindCore)》《[NUMA](/0072_Mem_NUMA)》。

## 数据局部性：first-touch

线程第一次写某页时，该页分配在其所在 NUMA 节点（first-touch
策略）。因此**初始化数据的并行方式要与计算时一致**，否则数据都落在初始化线程的节点上，其他节点的线程要跨
NUMA 访问：

``` cpp
#pragma omp parallel for schedule(static)       // 初始化与计算使用相同的 static 划分
for (i) a[i] = 0;
#pragma omp parallel for schedule(static)
for (i) compute(a[i]);
```

## 常见问题

| 问题                           | 原因                         | 解决                                                      |
| ---------------------------- | -------------------------- | ------------------------------------------------------- |
| **超额订阅**                     | 每个进程默认用节点全部核的线程            | 显式设置 `OMP_NUM_THREADS` 与绑定                              |
| **所有线程绑在同一个核**               | MPI 绑定到单核，线程继承该亲和          | 用 socket/domain 级绑定                                     |
| **MPI\_THREAD\_MULTIPLE 很慢** | 内部锁争用                      | 改 FUNNELED、减少并发通信、用线程专用通信                               |
| **通信与计算没有真正重叠**              | MPI 没有后台进度线程               | 专用通信线程、周期性 `MPI_Test`、选用支持异步进度的实现                       |
| **负载不均衡**                    | 进程间/线程间分配不均                | 动态调度、重划分，见《[schedule 调度策略](/0152_PARA_OpenMP_Schedule)》 |
| **混合比纯 MPI 慢**               | 线程同步/串行部分（Amdahl）、NUMA、伪共享 | 减少线程区域内的串行与锁；做每域一个进程                                    |
| **线程不安全的库**                  | 在 OpenMP 区域里调用非线程安全函数      | 使用线程安全版本，或限制到主线程                                        |

表中三列：「问题」，「原因」，「解决」。

## 何时选择混合

  - 节点核数**很多**（≥ 32），纯 MPI 进程数过多、内存与通信开销大；
  - 数据有大块可共享的只读部分（节省内存）；
  - 需要在节点内做**动态负载均衡**；
  - 网络 **MPI 进程数过多导致集合通信/连接资源**成为瓶颈。

不适合：节点小核少、代码已很好扩展的纯 MPI、或线程并行度/串行部分大的情形。**以实测为准**。

## 小结

  - 混合并行 = **MPI（节点间/NUMA 域间）+ OpenMP（节点内线程）**，再配合 SIMD；
  - 收益：**减少内存与通信、贴合硬件层次、节点内动态均衡**；
  - 关键配置：**线程支持级别（常用 FUNNELED）、进程 × 线程 ≤ 核数、按
    NUMA/插槽划分进程并绑核、first-touch**；
  - 常见坑：**超额订阅、亲和性错误、通信不重叠、MULTIPLE 开销**；扫描布局找最优。

## Reference

  - Rabenseifner, Hager, Jost, *Hybrid MPI/OpenMP Parallel Programming
    on Clusters of Multi-Core SMP Nodes*, 2009
