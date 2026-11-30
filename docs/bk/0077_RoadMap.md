-----

| Title     | RoadMap                                           |
| --------- | ------------------------------------------------- |
| Created @ | `2026-11-28T14:28:16Z`                            |
| Updated @ | `2026-11-30T15:15:05Z`                            |
| Labels    | \`\`                                              |
| Edit @    | [here](https://github.com/junxnone/opt/issues/77) |

-----

# [程序性能优化 RoadMap](https://junxnone.github.io/jstools/mdfishbone/?md=https://junxnone.github.io/opt/0077_RoadMap.md&base=https://junxnone.github.io/opt/%23)

> 视觉算法（OpenCV）的性能优化实践见 [CV
> RoadMap](https://junxnone.github.io/aiwiki/#/0857_CV_RoadMap) 与
> [OpenCV 优化](/0165_LIB_OpenCV)。

> 硬件原理（微架构、缓存与内存、SIMD、GPU、功耗与散热、基准与选型）见 [硬件
> RoadMap](https://junxnone.github.io/xwiki/#/0339_Hardware_RoadMap) 与
> [硬件阅读路径](https://junxnone.github.io/xwiki/#/0453_Hardware_Paths)；本
> RoadMap 中带链接的硬件相关条目指向该系列文章。

## 1 基础

  - 性能优化概览
      - [x] [性能优化](/0003_OPT)
      - [x] [Latency 与 Throughput](/0078_OPT_Method_LatencyThroughput)
      - [x] [能效 Performance per
        Watt](https://junxnone.github.io/xwiki/#/0452_Hardware_Practice_PowerThermal)
      - [x] [Scalability](/0079_OPT_Method_Scalability)
  - CPU 微架构
      - [x] [CPU](https://junxnone.github.io/xwiki/#/0002_Hardware_CPU)
      - [x] [Intel
        CPU](https://junxnone.github.io/xwiki/#/0003_Hardware_CPU_Intel)
      - [x]
        [分支预测](https://junxnone.github.io/xwiki/#/0219_Hardware_CPU_BP)
      - [x]
        [超线程](https://junxnone.github.io/xwiki/#/0295_Hardware_CPU_HT)
      - [x]
        [Hybrid](https://junxnone.github.io/xwiki/#/0302_Hardware_CPU_Hybrid)
      - [x] [P-Core 与
        E-Core](https://junxnone.github.io/xwiki/#/0215_Hardware_CPU_Intel_PECore)
      - [x]
        [指令流水线](https://junxnone.github.io/xwiki/#/0359_Hardware_CPU_Pipeline)
      - [x] [乱序执行与
        ROB](https://junxnone.github.io/xwiki/#/0360_Hardware_CPU_Superscalar)
      - [x] [执行端口与
        uops](https://junxnone.github.io/xwiki/#/0362_Hardware_CPU_Ports)
      - [x] [指令级并行
        ILP](https://junxnone.github.io/xwiki/#/0360_Hardware_CPU_Superscalar)
      - [x] [Turbo Boost 与
        DVFS](https://junxnone.github.io/xwiki/#/0358_Hardware_CPU_Frequency)
  - 存储层次
      - [x]
        [Cache](https://junxnone.github.io/xwiki/#/0016_Hardware_CPU_Cache)
      - [x]
        [Memory](https://junxnone.github.io/xwiki/#/0004_Hardware_Memory)
      - [x] [NUMA
        架构](https://junxnone.github.io/xwiki/#/0158_Hardware_NUMA)
      - [x] [寄存器 Cache DRAM
        延迟数量级](https://junxnone.github.io/xwiki/#/0373_Hardware_Memory_Bandwidth)
      - [x] [Cache 一致性
        MESI](https://junxnone.github.io/xwiki/#/0370_Hardware_CPU_Cache_Coherence)
      - [x]
        [虚拟内存与页表](https://junxnone.github.io/xwiki/#/0374_Hardware_Memory_VirtualMemory)
  - 向量单元
      - [x]
        [SIMD](https://junxnone.github.io/xwiki/#/0007_Hardware_SIMD)
      - [x] [SIMD
        原理](https://junxnone.github.io/xwiki/#/0008_Hardware_SIMD_原理)
      - [x]
        [AVX](https://junxnone.github.io/xwiki/#/0009_Hardware_SIMD_AVX)
      - [x]
        [AVX-512](https://junxnone.github.io/xwiki/#/0382_Hardware_SIMD_AVX_AVX512)
      - [x]
        [AMX](https://junxnone.github.io/xwiki/#/0384_Hardware_SIMD_AMX)
  - 硬件计数器
      - [x]
        [PMUs](https://junxnone.github.io/xwiki/#/0243_Hardware_PMUs)
      - [x]
        [固定计数器与可编程计数器](https://junxnone.github.io/xwiki/#/0410_Hardware_PMUs_Perf)
  - 编译器
      - [x]
        [编译器](https://junxnone.github.io/xwiki/#/0012_Programing_Compiler)
      - [x]
        [GCC](https://junxnone.github.io/xwiki/#/0159_Programing_Compiler_GCC)
      - [x]
        [ICX](https://junxnone.github.io/xwiki/#/0013_Programing_Compiler_ICX)
      - [x]
        [LLVM](https://junxnone.github.io/xwiki/#/0227_Programing_Compiler_LLVM)
      - [x] [Compiler
        Explorer](https://junxnone.github.io/xwiki/#/0253_Tools_CompilerExplorer)
      - [x] [-O2 -O3 -Ofast](/0080_OPT_Compiler_Flags)
      - [x] [-march 与 -mtune](/0080_OPT_Compiler_Flags)
      - [x] [内联 inline](/0081_OPT_Compiler_Inline)
      - [x] [PGO](/0082_OPT_Compiler_PGO)
      - [x] [LTO](/0083_OPT_Compiler_LTO)
      - [x]
        [读懂汇编](https://junxnone.github.io/xwiki/#/0357_Hardware_CPU_Assembly)

## 2 方法论与度量

  - 方法论
      - [x] [优化方法论](/0003_OPT)
      - [x] [基线 Baseline](/0084_OPT_Method_Baseline)
      - [x] [自顶向下排查](/0085_OPT_Method_TopDown)
      - [x] [USE 方法](/0086_OPT_Method_USE)
      - [x] [采样与追踪的区别](/0087_OPT_Method_SamplingTracing)
      - [x] [先正确再优化](/0084_OPT_Method_Baseline)
  - 性能模型
      - [x] [Roofline](/0003_OPT)
      - [x] [Amdahl 与 Gustafson](/0012_PARA_Theory)
      - [x] [Arithmetic
        Intensity](https://junxnone.github.io/xwiki/#/0406_Hardware_Perf_Roofline)
      - [x] [Little's Law](/0088_OPT_Model_LittleLaw)
      - [x] [理论峰值 FLOPS
        估算](https://junxnone.github.io/xwiki/#/0406_Hardware_Perf_Roofline)
      - [x] [Work 与 Span](/0089_OPT_Model_WorkSpan)
  - 瓶颈分类
      - [x] [TMA](/0047_OPT_TMA)
      - [x] [Memory
        Bound](https://junxnone.github.io/xwiki/#/0406_Hardware_Perf_Roofline)
      - [x] [Compute
        Bound](https://junxnone.github.io/xwiki/#/0406_Hardware_Perf_Roofline)
      - [x] [Front-End Bound](/0090_OPT_TMA_FrontEnd)
      - [x] [Bad Speculation](/0091_OPT_TMA_BadSpeculation)
      - [x] [I/O 与同步等待](/0092_OPT_TMA_IOWait)
  - 基准测试
      - [x] [Tools 总览](/0004_Tools)
      - [x]
        [预热与重复测量](https://junxnone.github.io/xwiki/#/0448_Hardware_Perf_Suites)
      - [x] [方差与统计显著性](/0093_OPT_Bench_Statistics)
      - [x] [计时 rdtsc 与
        chrono](https://junxnone.github.io/xwiki/#/0427_Hardware_CPU_Timer)
      - [x] [关闭 Turbo
        与固定频率](https://junxnone.github.io/xwiki/#/0451_Hardware_Practice_Config)
      - [x] [Google Benchmark](/0094_OPT_Bench_GoogleBenchmark)
      - [x] [Microbenchmark 陷阱](/0095_OPT_Bench_Pitfalls)

## 3 剖析工具

  - Linux 工具
      - [x] [Linux 性能工具](/0005_Tools_Linux)
      - [x] [top 与 htop](/0096_Tools_Linux_Top)
      - [x] [vmstat mpstat pidstat](/0097_Tools_Linux_Vmstat)
      - [x] [strace](/0098_Tools_Linux_Strace)
      - [x] [perf
        stat](https://junxnone.github.io/xwiki/#/0410_Hardware_PMUs_Perf)
      - [x] [perf record 与
        report](https://junxnone.github.io/xwiki/#/0410_Hardware_PMUs_Perf)
      - [x] [perf
        top](https://junxnone.github.io/xwiki/#/0410_Hardware_PMUs_Perf)
      - [x] [火焰图](/0099_Tools_Linux_FlameGraph)
      - [x] [off-CPU 分析](/0100_Tools_Linux_OffCPU)
      - [x] [gprof](/0101_Tools_Gprof)
      - [x] [valgrind cachegrind](/0102_Tools_Valgrind)
      - [x] [eBPF 与 bpftrace](/0103_Tools_Linux_eBPF)
  - TMA
      - [x] [TMA](/0047_OPT_TMA)
      - [x] [pmu-tools toplev](/0104_OPT_TMA_Toplev)
      - [x] [perf stat --topdown](/0104_OPT_TMA_Toplev)
  - VTune 入门
      - [x] [VTune](/0006_Tools_Vtune)
      - [x] [VTune Windows](/0050_Tools_Vtune_Windows)
      - [x] [VTune Linux](/0054_Tools_Vtune_Linux)
      - [x] [VTune 远程 Linux](/0055_Tools_Vtune_Linux_Remote)
      - [x] [VTune 命令行](/0007_Tools_Vtune_CommandLine)
      - [x] [VTune 分析流程](/0071_Tools_Vtune_Pipeline)
      - [x] [符号与源码关联](/0105_Tools_Vtune_Source)
      - [x] [结果对比 Compare](/0106_Tools_Vtune_Compare)
  - VTune 采集原理
      - [x] [User-Mode Sampling](/0052_Tools_Vtune_UMS)
      - [x] [Hardware Event-based Sampling](/0053_Tools_Vtune_HWE)
      - [x] [VTune Metrics](/0056_Tools_Vtune_Metrics)
      - [x] [ITT JIT API](/0010_Tools_Vtune_DebugAPI)
  - VTune 分析类型
      - [x] [分析类型总览](/0062_Tools_Vtune_AT)
      - [x] [Performance Snapshot](/0051_Tools_Vtune_AT_PS)
      - [x] [Hotspots](/0057_Tools_Vtune_AT_Hotspots)
      - [x] [Microarchitecture](/0058_Tools_Vtune_AT_Microarchitecture)
      - [x] [Memory Access](/0059_Tools_Vtune_AT_MA)
      - [x] [Memory Consumption](/0060_Tools_Vtune_AT_MC)
      - [x] [Anomaly Detection](/0061_Tools_Vtune_AT_AD)
      - [x] [Threading](/0065_Tools_Vtune_AT_Threading)
      - [x] [HPC Characterization](/0066_Tools_Vtune_AT_HPC)
      - [x] [Input and Output](/0067_Tools_Vtune_AT_IO)
      - [x] [System Overview](/0070_Tools_Vtune_AT_SystemOverview)
      - [x] [XPU Offload](/0068_Tools_Vtune_AT_XPU)
      - [x] [GPU Hotspots](/0069_Tools_Vtune_AT_GPUHotspots)
  - Advisor
      - [x] [Advisor](/0008_Tools_Advisor)
      - [x] [Roofline 分析](/0107_Tools_Advisor_Roofline)
      - [x] [Vectorization 分析](/0108_Tools_Advisor_Vectorization)
      - [x] [Offload Modeling](/0109_Tools_Advisor_Offload)

## 4 内存与 Cache

  - 原则
      - [x] [内存优化](/0037_Mem)
      - [x] [最小化数据移动](/0110_Mem_Locality)
      - [x] [时间局部性与空间局部性](/0110_Mem_Locality)
      - [x] [工作集与 Cache 容量](/0110_Mem_Locality)
  - 数据布局
      - [x] [AoS 与 SoA](/0111_Mem_Layout_AoSSoA)
      - [x]
        [结构体对齐与填充](https://junxnone.github.io/xwiki/#/0429_Hardware_Data_Alignment)
      - [x] [冷热数据分离](/0112_Mem_Layout_HotCold)
      - [x] [紧凑数据类型](/0113_Mem_Layout_CompactTypes)
  - Cache
      - [x] [Cache Line](/0036_Mem_CacheLine)
      - [x] [3C Miss 模型](/0036_Mem_CacheLine)
      - [x] [组相联与 Cache 抖动](/0036_Mem_CacheLine)
      - [x] [行优先与列优先访问](/0036_Mem_CacheLine)
      - [x] [False Sharing](/0036_Mem_CacheLine)
      - [x] [软件预取
        Prefetch](https://junxnone.github.io/xwiki/#/0433_Hardware_CPU_Cache_Prefetch)
      - [x]
        [硬件预取器](https://junxnone.github.io/xwiki/#/0433_Hardware_CPU_Cache_Prefetch)
  - TLB
      - [x] [TLB](/0073_Mem_TLB)
      - [x] [透明大页
        THP](https://junxnone.github.io/xwiki/#/0375_Hardware_Memory_HugePage)
      - [x]
        [hugetlbfs](https://junxnone.github.io/xwiki/#/0375_Hardware_Memory_HugePage)
  - 带宽
      - [x] [内存带宽](/0075_Mem_Bandwidth)
      - [x]
        [STREAM](https://junxnone.github.io/xwiki/#/0407_Hardware_Perf_STREAM)
      - [x] [Intel
        MLC](https://junxnone.github.io/xwiki/#/0448_Hardware_Perf_Suites)
      - [x] [Non-temporal Store](/0114_Mem_NonTemporal)
      - [x] [HBM 与
        CXL](https://junxnone.github.io/xwiki/#/0376_Hardware_Memory_HBM)
  - 内存分配
      - [x] [内存分配器](/0074_Mem_Allocator)
      - [x] [jemalloc 与 tcmalloc](/0115_Mem_Allocator_JemallocTcmalloc)
      - [x] [内存池](/0116_Mem_Allocator_Pool)
      - [x] [std::pmr](/0117_Mem_Allocator_PMR)
      - [x] [避免热循环内分配](/0118_Mem_Allocator_HotLoop)
  - NUMA
      - [x] [NUMA](/0072_Mem_NUMA)
      - [x]
        [first-touch](https://junxnone.github.io/xwiki/#/0158_Hardware_NUMA)
      - [x]
        [numactl](https://junxnone.github.io/xwiki/#/0158_Hardware_NUMA)
      - [x] [Sub-NUMA
        Clustering](https://junxnone.github.io/xwiki/#/0451_Hardware_Practice_Config)
  - 分支
      - [x] [分支预测失败代价](/0119_OPT_Branch_Misprediction)
      - [x] [Branchless 写法](/0120_OPT_Branch_Branchless)
      - [x] [likely 与 unlikely](/0121_OPT_Branch_LikelyUnlikely)
      - [x] [查表替代分支](/0122_OPT_Branch_LookupTable)

## 5 循环与向量化

  - 循环优化
      - [x] [Loop Optimization](/0049_Loop)
      - [x] [Loop Fusion](/0063_Loop_Fusion)
      - [x] [Loop Unrolling](/0123_Loop_Unrolling)
      - [x] [Loop Interchange](/0124_Loop_Interchange)
      - [x] [Loop Tiling](/0125_Loop_Tiling)
      - [x] [Loop Fission](/0126_Loop_Fission)
      - [x] [Loop Invariant Code Motion](/0127_Loop_InvariantMotion)
      - [x] [Loop Peeling](/0128_Loop_Peeling)
      - [x] [Software Pipelining](/0129_Loop_SoftwarePipelining)
      - [x] [Strength Reduction](/0130_Loop_StrengthReduction)
  - 自动向量化
      - [x]
        [编译器自动向量化条件](https://junxnone.github.io/xwiki/#/0387_Hardware_SIMD_AutoVec)
      - [x] [向量化报告 -fopt-info-vec](/0131_Loop_Vectorization_Report)
      - [x] [指针别名与 restrict](/0132_Loop_Vectorization_Restrict)
      - [x]
        [数据对齐](https://junxnone.github.io/xwiki/#/0429_Hardware_Data_Alignment)
  - 显式向量化
      - [x] [SIMD 编程](/0013_PARA_SIMD)
      - [x] [OpenMP SIMD](/0025_PARA_OpenMP_SIMD)
      - [x] [Highway](/0045_LIB_Highway)
      - [x]
        [Intrinsics](https://junxnone.github.io/xwiki/#/0386_Hardware_SIMD_Intrinsics)
      - [x] [AVX2
        实战](https://junxnone.github.io/xwiki/#/0381_Hardware_SIMD_AVX_AVX2FMA)
      - [x] [AVX-512 实战](/0133_PARA_SIMD_AVX512)
      - [x]
        [AMX](https://junxnone.github.io/xwiki/#/0384_Hardware_SIMD_AMX)
      - [x] [Gather 与 Scatter](/0134_PARA_SIMD_GatherScatter)
      - [x] [掩码与尾部处理](/0135_PARA_SIMD_Mask)
  - 计算优化
      - [x]
        [FMA](https://junxnone.github.io/xwiki/#/0381_Hardware_SIMD_AVX_AVX2FMA)
      - [x] [低精度 FP16 BF16
        INT8](https://junxnone.github.io/xwiki/#/0351_Hardware_Precision_FP16BF16)
      - [x] [快速数学 -ffast-math](/0136_OPT_Math_FastMath)
      - [x] [减少除法与超越函数](/0137_OPT_Math_DivisionTranscendental)
  - 案例
      - [x] [GEMM
        分块优化](https://junxnone.github.io/xwiki/#/0412_Hardware_Practice_GEMM)
      - [x] [卷积优化](/0138_OPT_Case_Convolution)
      - [x] [Stencil 优化](/0139_OPT_Case_Stencil)

## 6 多核并行

  - 并行基础
      - [x] [并行计算](/0023_PARA)
      - [x] [并行计算理论](/0012_PARA_Theory)
      - [x] [任务并行与数据并行](/0140_PARA_Theory_TaskDataParallel)
      - [x] [SPMD 与 SIMD](/0141_PARA_Theory_SPMD)
      - [x] [强扩展与弱扩展](/0142_PARA_Theory_Scaling)
  - 并行模式
      - [x] [Parallel Patterns](/0014_PARA_Patterns)
      - [x] [Map](/0143_PARA_Patterns_Map)
      - [x] [Reduction](/0144_PARA_Patterns_Reduction)
      - [x] [Scan](/0145_PARA_Patterns_Scan)
      - [x] [Pipeline](/0146_PARA_Patterns_Pipeline)
      - [x] [Fork-Join](/0147_PARA_Patterns_ForkJoin)
  - 线程基础
      - [x] [std::thread](/0148_PARA_Thread_StdThread)
      - [x] [pthread](/0149_PARA_Thread_Pthread)
      - [x] [线程池](/0150_PARA_Thread_ThreadPool)
      - [x] [超额订阅 Oversubscription](/0151_PARA_Thread_Oversubscription)
  - OpenMP
      - [x] [OpenMP](/0032_PARA_OpenMP)
      - [x] [Directives](/0020_PARA_OpenMP_Directives)
      - [x] [变量](/0021_PARA_OpenMP_VAR)
      - [x] [API](/0028_PARA_OpenMP_API)
      - [x] [Task](/0019_PARA_OpenMP_Task)
      - [x] [绑核](/0027_PARA_OpenMP_BindCore)
      - [x] [UseCase](/0022_PARA_OpenMP_UseCase)
      - [x] [schedule 调度策略](/0152_PARA_OpenMP_Schedule)
      - [x] [嵌套并行](/0153_PARA_OpenMP_Nested)
  - oneTBB
      - [x] [parallel\_for 与
        parallel\_reduce](/0154_PARA_TBB_ParallelFor)
      - [x] [Flow Graph](/0155_PARA_TBB_FlowGraph)
      - [x] [并发容器](/0156_PARA_TBB_Containers)
      - [x] [Work Stealing](/0157_PARA_TBB_WorkStealing)
  - 同步与并发
      - [x] [锁竞争](/0158_PARA_Sync_LockContention)
      - [x]
        [原子操作](https://junxnone.github.io/xwiki/#/0409_Hardware_CPU_Atomics)
      - [x]
        [内存模型与内存屏障](https://junxnone.github.io/xwiki/#/0408_Hardware_CPU_MemoryModel)
      - [x] [无锁数据结构](/0159_PARA_Sync_LockFree)
      - [x] [False Sharing](/0036_Mem_CacheLine)
      - [x] [负载均衡](/0160_PARA_Sync_LoadBalance)
  - 绑核与亲和性
      - [x] [OpenMP 绑核](/0027_PARA_OpenMP_BindCore)
      - [x] [NUMA](/0072_Mem_NUMA)
      - [x] [taskset 与
        numactl](https://junxnone.github.io/xwiki/#/0451_Hardware_Practice_Config)
      - [x] [P-Core E-Core
        调度](https://junxnone.github.io/xwiki/#/0364_Hardware_CPU_Hybrid_ThreadDirector)
  - 分布式
      - [x] [OpenMPI](/0035_PARA_OpenMPI)
      - [x] [点对点通信](/0161_PARA_OpenMPI_PointToPoint)
      - [x]
        [集合通信](https://junxnone.github.io/xwiki/#/0443_Hardware_Network_RDMA)
      - [x] [MPI + OpenMP 混合](/0162_PARA_OpenMPI_Hybrid)
  - 分析工具
      - [x] [VTune Threading](/0065_Tools_Vtune_AT_Threading)
      - [x] [VTune HPC](/0066_Tools_Vtune_AT_HPC)

## 7 性能库

  - 总览
      - [x] [性能库](/0044_LIB)
      - [x] [oneAPI](/0039_LIB_OneAPI)
  - 数学库
      - [x] [MKL](/0041_LIB_OneAPI_IntelMKL)
      - [x] [BLAS 与
        LAPACK](https://junxnone.github.io/xwiki/#/0179_X_BLAS)
      - [x] [OpenBLAS](/0163_LIB_OpenBLAS)
      - [x] [Eigen](/0164_LIB_Eigen)
      - [x]
        [FFTW](https://junxnone.github.io/xwiki/#/0447_Hardware_Lib_FFT)
  - 信号与图像
      - [x] [IPP](/0038_LIB_IPP)
      - [x] [OpenCV 优化](/0165_LIB_OpenCV)
  - 并行算法
      - [x] [oneDPL](/0043_LIB_OneAPI_oneDPL)
      - [x] [oneTBB](/0166_LIB_OneAPI_oneTBB)
      - [x] [C++17 并行 STL](/0167_LIB_ParallelSTL)
  - SIMD 库
      - [x] [Highway](/0045_LIB_Highway)
      - [x] [std::simd](/0168_LIB_stdsimd)
      - [x] [xsimd](/0169_LIB_xsimd)
  - 深度学习
      - [x]
        [oneDNN](https://junxnone.github.io/xwiki/#/0404_Programing_Library_oneDNN)
      - [x] [oneCCL](/0170_LIB_OneAPI_oneCCL)

## 8 GPU 与异构计算

  - GPU 优化
      - [x] [GPU 性能优化](/0046_GPU)
      - [x] [GPU 架构 EU XVE
        SM](https://junxnone.github.io/xwiki/#/0390_Hardware_GPU_SIMT)
      - [x]
        [Occupancy](https://junxnone.github.io/xwiki/#/0413_Hardware_GPU_Optimize)
      - [x] [合并访存
        Coalescing](https://junxnone.github.io/xwiki/#/0413_Hardware_GPU_Optimize)
      - [x] [Local Memory 与 bank
        conflict](https://junxnone.github.io/xwiki/#/0413_Hardware_GPU_Optimize)
      - [x]
        [分支发散](https://junxnone.github.io/xwiki/#/0390_Hardware_GPU_SIMT)
      - [x] [GPU
        Roofline](https://junxnone.github.io/xwiki/#/0406_Hardware_Perf_Roofline)
  - 执行模型
      - [x] [NDRange](/0018_PARA_NDRange)
      - [x] [Work-Group 与 Sub-Group](/0171_PARA_SYCL_WorkGroup)
      - [x] [Barrier](/0172_PARA_SYCL_Barrier)
  - SYCL
      - [x] [SYCL](/0031_PARA_SYCL)
      - [x] [SYCL Concepts](/0029_PARA_SYCL_Concepts)
      - [x] [SPIR](/0030_PARA_SYCL_SPIR)
      - [x] [ESIMD](/0011_PARA_SYCL_ESIMD)
      - [x] [SYCL Projects](/0017_PARA_SYCL_Projects)
      - [x] [USM 与 Buffer](/0173_PARA_SYCL_Memory)
      - [x] [Queue 与 Event](/0174_PARA_SYCL_Queue)
      - [x] [Sub-Group 函数](/0175_PARA_SYCL_SubGroup)
  - DPC++
      - [x] [DPC++](/0026_PARA_DPCPP)
      - [x] [DPC++ 架构](/0015_PARA_DPCPP_Arch)
      - [x] [DPC++ Debug](/0016_PARA_DPCPP_DEBUG)
  - OpenCL
      - [x] [OpenCL](/0033_PARA_OpenCL)
      - [x] [OpenCL Install](/0034_PARA_OpenCL_Install)
  - OpenMP Offload
      - [x] [OpenMP Offload](/0024_PARA_OpenMP_Offload)
      - [x] [target data 映射](/0176_PARA_OpenMP_OffloadData)
  - 运行时
      - [x] [Level Zero](/0042_LIB_OneAPI_LevelZero)
      - [x] [oneAPI iGPU](/0040_LIB_OneAPI_iGPU)
  - CUDA
      - [x] [CUDA
        编程模型](https://junxnone.github.io/xwiki/#/0392_Hardware_GPU_NVIDIA_CUDA)
      - [x] [Shared Memory](/0177_GPU_CUDA_SharedMemory)
      - [x] [Stream 与异步](/0178_GPU_CUDA_Stream)
      - [x] [Nsight Systems](/0179_GPU_Nsight_Systems)
      - [x] [Nsight Compute](/0180_GPU_Nsight_Compute)
  - 数据传输
      - [x] [Host Device
        拷贝开销](https://junxnone.github.io/xwiki/#/0413_Hardware_GPU_Optimize)
      - [x]
        [计算与传输重叠](https://junxnone.github.io/xwiki/#/0413_Hardware_GPU_Optimize)
      - [x]
        [Zero-Copy](https://junxnone.github.io/xwiki/#/0413_Hardware_GPU_Optimize)
  - 分析工具
      - [x] [VTune iGPU](/0009_Tools_Vtune_iGPU)
      - [x] [GPU Hotspots](/0069_Tools_Vtune_AT_GPUHotspots)
      - [x] [XPU Offload](/0068_Tools_Vtune_AT_XPU)
      - [x]
        [intel\_gpu\_top](https://junxnone.github.io/xwiki/#/0169_Hardware_GPU_iGPU_Tools_intelgputools)

## 9 AI 推理优化

  - 框架剖析
      - [x] [VTune 分析 PyTorch](/0064_Tools_Vtune_pytorch)
      - [x] [PyTorch Profiler](/0181_AI_PyTorch_Profiler)
      - [x] [torch.compile](/0182_AI_TorchCompile)
  - 推理优化
      - [x] [算子融合](/0183_AI_OperatorFusion)
      - [x] [量化
        INT8](https://junxnone.github.io/xwiki/#/0353_Hardware_Precision_INT8)
      - [x] [内存复用](/0184_AI_MemoryReuse)
      - [x] [Batch
        与吞吐](https://junxnone.github.io/xwiki/#/0449_Hardware_Perf_LLMBench)
      - [x] [OpenVINO 优化](/0185_AI_OpenVINO_Optimize)
      - [x] [KV Cache
        优化](https://junxnone.github.io/xwiki/#/0449_Hardware_Perf_LLMBench)
