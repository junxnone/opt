-----

| Title     | PARA Theory SPMD                                   |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:34:02Z`                             |
| Updated @ | `2026-11-30T10:34:02Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/141) |

-----

# SPMD 与 SIMD

**SIMD** 和 **SPMD** 名字相近，但处在不同层面：**SIMD（Single Instruction, Multiple
Data）** 是一种**硬件执行方式**——一条指令同时处理多个数据；**SPMD（Single Program, Multiple
Data）** 是一种**编程模型**——**所有处理单元运行同一份程序，各自处理不同的数据**。理解两者的关系，才能搞清
OpenMP、MPI、CUDA、ISPC 等的工作方式。Flynn 分类见《[并行计算理论](/0012_PARA_Theory)》。

## Flynn 分类回顾

| 类型       | 含义        | 例子                                              |
| -------- | --------- | ----------------------------------------------- |
| **SISD** | 单指令流，单数据流 | 传统串行 CPU 核（标量执行）                                |
| **SIMD** | 单指令流，多数据流 | CPU 的 SSE/AVX/NEON 向量指令、GPU 的 warp 内部（SIMT 的底层） |
| **MISD** | 多指令流，单数据流 | 很少见（容错冗余系统）                                     |
| **MIMD** | 多指令流，多数据流 | 多核 CPU、集群：每个核独立执行自己的指令                          |

表中三列：「类型」，「含义」，「例子」。**SPMD 不在 Flynn 分类里**，它是 MIMD 机器上的一种**编程风格**。

## SPMD：同一程序，不同数据

``` mermaid
flowchart TB
    P["同一份程序代码"] --> R0["进程/线程 0<br/>rank = 0 → 处理数据块 0"]
    P --> R1["进程/线程 1<br/>rank = 1 → 处理数据块 1"]
    P --> R2["进程/线程 2<br/>rank = 2 → 处理数据块 2"]
```

图中：所有执行单元**加载同一份代码**，但通过**自己的编号（rank / thread
id）**决定处理哪部分数据、走哪条分支。它们**并不要求在同一时刻执行同一条指令**（不是锁步），可以因为分支、等待而各自推进——因此运行在
**MIMD** 硬件上。

``` cpp
// MPI：典型 SPMD
MPI_Comm_rank(MPI_COMM_WORLD, &rank);
MPI_Comm_size(MPI_COMM_WORLD, &size);
int chunk = n / size;
process(data + rank * chunk, chunk);      // 每个进程处理自己的块
MPI_Reduce(...);                          // 汇总

// OpenMP parallel 区域也是 SPMD
#pragma omp parallel
{
    int tid = omp_get_thread_num(), nt = omp_get_num_threads();
    work(tid, nt);
}
```

## SIMD：同一指令，多个数据

SIMD 是**同一个执行单元**用一条指令处理一个向量里的多个元素，**严格锁步**（同一指令、同一周期），见硬件系列《[SIMD
原理](https://junxnone.github.io/xwiki/#/0008_Hardware_SIMD_原理)》。

| 对比     | SPMD                    | SIMD                                                    |
| ------ | ----------------------- | ------------------------------------------------------- |
| 层次     | **编程模型**（软件）            | **硬件执行方式**（指令级）                                         |
| 谁是"多个" | 多个进程/线程                 | 向量里的多个通道（lane）                                          |
| 是否锁步   | **否**，各自独立推进，可有不同分支     | **是**，所有通道同一时刻执行同一条指令                                   |
| 分支     | 各单元可以走不同路径，无额外代价（只是同步点） | 分支发散需要**掩码**，各分支都要执行，见《[掩码与尾部处理](/0135_PARA_SIMD_Mask)》 |
| 通信/同步  | 需要显式通信（消息、共享内存同步）       | 通道间通过 shuffle/归约指令                                      |
| 并行规模   | 几十到几十万                  | 通常 4–64 通道                                              |

表中三列：「对比」，「SPMD」，「SIMD」。

## SPMD on SIMD：把两者结合

**SPMD 编程模型也可以映射到 SIMD 硬件上**，让程序员写"每个实例的标量代码"，由编译器把多个实例打包成向量指令：

| 系统                        | 做法                                                                                                                                                  |
| ------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| **GPU（CUDA/SYCL/OpenCL）** | 每个线程写标量内核（SPMD），硬件把 32/64 个线程组成 **warp/wavefront** 锁步执行（SIMT），分支发散时硬件用掩码执行，见硬件系列《[SIMT](https://junxnone.github.io/xwiki/#/0390_Hardware_GPU_SIMT)》 |
| **Intel ISPC**            | 用 SPMD 风格写 CPU 代码，编译器把"一批程序实例"映射到 SIMD 通道                                                                                                           |
| **OpenMP `simd`**         | 循环迭代 = 实例，编译器打包成向量，见《[OpenMP SIMD](/0025_PARA_OpenMP_SIMD)》                                                                                         |
| **自动向量化**                 | 编译器把循环迭代当作隐式的 SPMD 实例，见《[向量化报告](/0131_Loop_Vectorization_Report)》                                                                                   |

表中两列：「系统」，「做法」。

### SIMT 与 SIMD 的区别

**SIMT（Single Instruction, Multiple Threads）** 是 GPU
的模型：在编程上每个线程像独立的标量程序（可以写
`if`），硬件把线程成组锁步执行：

  - 程序员**不必显式管理向量宽度和掩码**；
  - 线程可以访问各自的任意地址（硬件 gather/scatter，**访问不合并会慢**）；
  - 同组内分支发散会**串行化**各个分支（性能下降），见《[GPU 性能优化](/0046_GPU)》。

CPU 的 SIMD 则需要程序员（或编译器）**显式使用向量类型/指令**，并处理对齐、尾部、掩码。

## 层次化并行：几层 SPMD/SIMD 叠加

一个高性能程序通常有多层并行：

``` mermaid
flowchart TB
    A["集群：MPI 进程 (SPMD) —— 节点间"] --> B["节点内：OpenMP 线程 (SPMD) —— 核间"]
    B --> C["核内：SIMD 向量指令 —— 通道间"]
    C --> D["指令级：超标量/乱序 —— 流水线内"]
```

图中：自上而下四个层次分别是**节点间、核间、通道间、指令级**，每一层都要有足够并行度，总的加速近似为各层加速的乘积。优化时**要逐层检查**：MPI
通信开销、线程负载均衡、向量化率、IPC，见《[MPI + OpenMP
混合](/0162_PARA_OpenMPI_Hybrid)》《[Scalability](/0079_OPT_Method_Scalability)》。

## 选择与优化建议

1.  **数据级并行优先 SIMD/GPU**：计算规则、数据连续，向量宽度越大越好；
2.  **进程/线程级并行用 SPMD**：数据划分到每个执行单元，尽量减少同步；
3.  避免**分支发散**（SIMD/SIMT 内）：尽量让同一组内的实例走相同路径，必要时重排数据（排序、分组）；
4.  **粒度**：SPMD 单元的工作量要远大于启动/同步开销；
5.  理解**锁步 vs 独立推进**的差别，才能解释为什么 SIMD 内分支"免费不了"而 SPMD 线程间分支几乎免费。

## 小结

  - **SIMD** 是**指令级的硬件机制**（锁步，一条指令多个数据）；**SPMD**
    是**程序级的编程模型**（同一程序，各单元独立处理不同数据，运行在
    MIMD 硬件上）；
  - 两者可组合：**SPMD → 映射到 SIMD**（GPU 的 SIMT、ISPC、OpenMP SIMD）；
  - 区别在于**是否锁步**、**分支代价**、**规模与通信方式**；
  - 高性能程序是**多层并行**叠加。

## Reference

  - Flynn, *Some Computer Organizations and Their Effectiveness*, 1972
  - [Intel ISPC](https://ispc.github.io/)
