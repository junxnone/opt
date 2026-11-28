-----

| Title     | RoadMap                                           |
| --------- | ------------------------------------------------- |
| Created @ | `2026-11-28T14:28:16Z`                            |
| Updated @ | `2026-11-28T14:28:16Z`                            |
| Labels    | \`\`                                              |
| Edit @    | [here](https://github.com/junxnone/opt/issues/77) |

-----

# 程序性能优化 RoadMap

## 1 基础

  - 性能优化概览
      - [x] [性能优化](/0003_OPT)
      - [ ] Latency 与 Throughput
      - [ ] 能效 Performance per Watt
      - [ ] Scalability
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
      - [ ] 指令流水线
      - [ ] 乱序执行与 ROB
      - [ ] 执行端口与 uops
      - [ ] 指令级并行 ILP
      - [ ] Turbo Boost 与 DVFS
  - 存储层次
      - [x]
        [Cache](https://junxnone.github.io/xwiki/#/0016_Hardware_CPU_Cache)
      - [x]
        [Memory](https://junxnone.github.io/xwiki/#/0004_Hardware_Memory)
      - [x] [NUMA
        架构](https://junxnone.github.io/xwiki/#/0158_Hardware_NUMA)
      - [ ] 寄存器 Cache DRAM 延迟数量级
      - [ ] Cache 一致性 MESI
      - [ ] 虚拟内存与页表
  - 向量单元
      - [x]
        [SIMD](https://junxnone.github.io/xwiki/#/0007_Hardware_SIMD)
      - [x] [SIMD
        原理](https://junxnone.github.io/xwiki/#/0008_Hardware_SIMD_原理)
      - [x]
        [AVX](https://junxnone.github.io/xwiki/#/0009_Hardware_SIMD_AVX)
      - [ ] AVX-512
      - [ ] AMX
  - 硬件计数器
      - [x]
        [PMUs](https://junxnone.github.io/xwiki/#/0243_Hardware_PMUs)
      - [ ] 固定计数器与可编程计数器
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
      - [ ] -O2 -O3 -Ofast
      - [ ] -march 与 -mtune
      - [ ] 内联 inline
      - [ ] PGO
      - [ ] LTO
      - [ ] 读懂汇编

## 2 方法论与度量

  - 方法论
      - [x] [优化方法论](/0003_OPT)
      - [ ] 基线 Baseline
      - [ ] 自顶向下排查
      - [ ] USE 方法
      - [ ] 采样与追踪的区别
      - [ ] 先正确再优化
  - 性能模型
      - [x] [Roofline](/0003_OPT)
      - [x] [Amdahl 与 Gustafson](/0012_PARA_Theory)
      - [ ] Arithmetic Intensity
      - [ ] Little's Law
      - [ ] 理论峰值 FLOPS 估算
      - [ ] Work 与 Span
  - 瓶颈分类
      - [x] [TMA](/0047_OPT_TMA)
      - [ ] Memory Bound
      - [ ] Compute Bound
      - [ ] Front-End Bound
      - [ ] Bad Speculation
      - [ ] I/O 与同步等待
  - 基准测试
      - [x] [Tools 总览](/0004_Tools)
      - [ ] 预热与重复测量
      - [ ] 方差与统计显著性
      - [ ] 计时 rdtsc 与 chrono
      - [ ] 关闭 Turbo 与固定频率
      - [ ] Google Benchmark
      - [ ] Microbenchmark 陷阱

## 3 剖析工具

  - Linux 工具
      - [x] [Linux 性能工具](/0005_Tools_Linux)
      - [ ] top 与 htop
      - [ ] vmstat mpstat pidstat
      - [ ] strace
      - [ ] perf stat
      - [ ] perf record 与 report
      - [ ] perf top
      - [ ] 火焰图
      - [ ] off-CPU 分析
      - [ ] gprof
      - [ ] valgrind cachegrind
      - [ ] eBPF 与 bpftrace
  - TMA
      - [x] [TMA](/0047_OPT_TMA)
      - [ ] pmu-tools toplev
      - [ ] perf stat --topdown
  - VTune 入门
      - [x] [VTune](/0006_Tools_Vtune)
      - [x] [VTune Windows](/0050_Tools_Vtune_Windows)
      - [x] [VTune Linux](/0054_Tools_Vtune_Linux)
      - [x] [VTune 远程 Linux](/0055_Tools_Vtune_Linux_Remote)
      - [x] [VTune 命令行](/0007_Tools_Vtune_CommandLine)
      - [x] [VTune 分析流程](/0071_Tools_Vtune_Pipeline)
      - [ ] 符号与源码关联
      - [ ] 结果对比 Compare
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
      - [ ] Roofline 分析
      - [ ] Vectorization 分析
      - [ ] Offload Modeling

## 4 内存与 Cache

  - 原则
      - [x] [内存优化](/0037_Mem)
      - [ ] 最小化数据移动
      - [ ] 时间局部性与空间局部性
      - [ ] 工作集与 Cache 容量
  - 数据布局
      - [ ] AoS 与 SoA
      - [ ] 结构体对齐与填充
      - [ ] 冷热数据分离
      - [ ] 紧凑数据类型
  - Cache
      - [x] [Cache Line](/0036_Mem_CacheLine)
      - [ ] 3C Miss 模型
      - [ ] 组相联与 Cache 抖动
      - [ ] 行优先与列优先访问
      - [ ] False Sharing
      - [ ] 软件预取 Prefetch
      - [ ] 硬件预取器
  - TLB
      - [x] [TLB](/0073_Mem_TLB)
      - [ ] 透明大页 THP
      - [ ] hugetlbfs
  - 带宽
      - [x] [内存带宽](/0075_Mem_Bandwidth)
      - [ ] STREAM
      - [ ] Intel MLC
      - [ ] Non-temporal Store
      - [ ] HBM 与 CXL
  - 内存分配
      - [x] [内存分配器](/0074_Mem_Allocator)
      - [ ] jemalloc 与 tcmalloc
      - [ ] 内存池
      - [ ] std::pmr
      - [ ] 避免热循环内分配
  - NUMA
      - [x] [NUMA](/0072_Mem_NUMA)
      - [ ] first-touch
      - [ ] numactl
      - [ ] Sub-NUMA Clustering
  - 分支
      - [ ] 分支预测失败代价
      - [ ] Branchless 写法
      - [ ] likely 与 unlikely
      - [ ] 查表替代分支

## 5 循环与向量化

  - 循环优化
      - [x] [Loop Optimization](/0049_Loop)
      - [x] [Loop Fusion](/0063_Loop_Fusion)
      - [ ] Loop Unrolling
      - [ ] Loop Interchange
      - [ ] Loop Tiling
      - [ ] Loop Fission
      - [ ] Loop Invariant Code Motion
      - [ ] Loop Peeling
      - [ ] Software Pipelining
      - [ ] Strength Reduction
  - 自动向量化
      - [ ] 编译器自动向量化条件
      - [ ] 向量化报告 -fopt-info-vec
      - [ ] 指针别名与 restrict
      - [ ] 数据对齐
  - 显式向量化
      - [x] [SIMD 编程](/0013_PARA_SIMD)
      - [x] [OpenMP SIMD](/0025_PARA_OpenMP_SIMD)
      - [x] [Highway](/0045_LIB_Highway)
      - [ ] Intrinsics
      - [ ] AVX2 实战
      - [ ] AVX-512 实战
      - [ ] AMX
      - [ ] Gather 与 Scatter
      - [ ] 掩码与尾部处理
  - 计算优化
      - [ ] FMA
      - [ ] 低精度 FP16 BF16 INT8
      - [ ] 快速数学 -ffast-math
      - [ ] 减少除法与超越函数
  - 案例
      - [ ] GEMM 分块优化
      - [ ] 卷积优化
      - [ ] Stencil 优化

## 6 多核并行

  - 并行基础
      - [x] [并行计算](/0023_PARA)
      - [x] [并行计算理论](/0012_PARA_Theory)
      - [ ] 任务并行与数据并行
      - [ ] SPMD 与 SIMD
      - [ ] 强扩展与弱扩展
  - 并行模式
      - [x] [Parallel Patterns](/0014_PARA_Patterns)
      - [ ] Map
      - [ ] Reduction
      - [ ] Scan
      - [ ] Pipeline
      - [ ] Fork-Join
  - 线程基础
      - [ ] std::thread
      - [ ] pthread
      - [ ] 线程池
      - [ ] 超额订阅 Oversubscription
  - OpenMP
      - [x] [OpenMP](/0032_PARA_OpenMP)
      - [x] [Directives](/0020_PARA_OpenMP_Directives)
      - [x] [变量](/0021_PARA_OpenMP_VAR)
      - [x] [API](/0028_PARA_OpenMP_API)
      - [x] [Task](/0019_PARA_OpenMP_Task)
      - [x] [绑核](/0027_PARA_OpenMP_BindCore)
      - [x] [UseCase](/0022_PARA_OpenMP_UseCase)
      - [ ] schedule 调度策略
      - [ ] 嵌套并行
  - oneTBB
      - [ ] parallel\_for 与 parallel\_reduce
      - [ ] Flow Graph
      - [ ] 并发容器
      - [ ] Work Stealing
  - 同步与并发
      - [ ] 锁竞争
      - [ ] 原子操作
      - [ ] 内存模型与内存屏障
      - [ ] 无锁数据结构
      - [ ] False Sharing
      - [ ] 负载均衡
  - 绑核与亲和性
      - [x] [OpenMP 绑核](/0027_PARA_OpenMP_BindCore)
      - [x] [NUMA](/0072_Mem_NUMA)
      - [ ] taskset 与 numactl
      - [ ] P-Core E-Core 调度
  - 分布式
      - [x] [OpenMPI](/0035_PARA_OpenMPI)
      - [ ] 点对点通信
      - [ ] 集合通信
      - [ ] MPI + OpenMP 混合
  - 分析工具
      - [x] [VTune Threading](/0065_Tools_Vtune_AT_Threading)
      - [x] [VTune HPC](/0066_Tools_Vtune_AT_HPC)

## 7 性能库

  - 总览
      - [x] [性能库](/0044_LIB)
      - [x] [oneAPI](/0039_LIB_OneAPI)
  - 数学库
      - [x] [MKL](/0041_LIB_OneAPI_IntelMKL)
      - [ ] BLAS 与 LAPACK
      - [ ] OpenBLAS
      - [ ] Eigen
      - [ ] FFTW
  - 信号与图像
      - [x] [IPP](/0038_LIB_IPP)
      - [ ] OpenCV 优化
  - 并行算法
      - [x] [oneDPL](/0043_LIB_OneAPI_oneDPL)
      - [ ] oneTBB
      - [ ] C++17 并行 STL
  - SIMD 库
      - [x] [Highway](/0045_LIB_Highway)
      - [ ] std::simd
      - [ ] xsimd
  - 深度学习
      - [ ] oneDNN
      - [ ] oneCCL

## 8 GPU 与异构计算

  - GPU 优化
      - [x] [GPU 性能优化](/0046_GPU)
      - [ ] GPU 架构 EU XVE SM
      - [ ] Occupancy
      - [ ] 合并访存 Coalescing
      - [ ] Local Memory 与 bank conflict
      - [ ] 分支发散
      - [ ] GPU Roofline
  - 执行模型
      - [x] [NDRange](/0018_PARA_NDRange)
      - [ ] Work-Group 与 Sub-Group
      - [ ] Barrier
  - SYCL
      - [x] [SYCL](/0031_PARA_SYCL)
      - [x] [SYCL Concepts](/0029_PARA_SYCL_Concepts)
      - [x] [SPIR](/0030_PARA_SYCL_SPIR)
      - [x] [ESIMD](/0011_PARA_SYCL_ESIMD)
      - [x] [SYCL Projects](/0017_PARA_SYCL_Projects)
      - [ ] USM 与 Buffer
      - [ ] Queue 与 Event
      - [ ] Sub-Group 函数
  - DPC++
      - [x] [DPC++](/0026_PARA_DPCPP)
      - [x] [DPC++ 架构](/0015_PARA_DPCPP_Arch)
      - [x] [DPC++ Debug](/0016_PARA_DPCPP_DEBUG)
  - OpenCL
      - [x] [OpenCL](/0033_PARA_OpenCL)
      - [x] [OpenCL Install](/0034_PARA_OpenCL_Install)
  - OpenMP Offload
      - [x] [OpenMP Offload](/0024_PARA_OpenMP_Offload)
      - [ ] target data 映射
  - 运行时
      - [x] [Level Zero](/0042_LIB_OneAPI_LevelZero)
      - [x] [oneAPI iGPU](/0040_LIB_OneAPI_iGPU)
  - CUDA
      - [ ] CUDA 编程模型
      - [ ] Shared Memory
      - [ ] Stream 与异步
      - [ ] Nsight Systems
      - [ ] Nsight Compute
  - 数据传输
      - [ ] Host Device 拷贝开销
      - [ ] 计算与传输重叠
      - [ ] Zero-Copy
  - 分析工具
      - [x] [VTune iGPU](/0009_Tools_Vtune_iGPU)
      - [x] [GPU Hotspots](/0069_Tools_Vtune_AT_GPUHotspots)
      - [x] [XPU Offload](/0068_Tools_Vtune_AT_XPU)
      - [ ] intel\_gpu\_top

## 9 AI 推理优化

  - 框架剖析
      - [x] [VTune 分析 PyTorch](/0064_Tools_Vtune_pytorch)
      - [ ] PyTorch Profiler
      - [ ] torch.compile
  - 推理优化
      - [ ] 算子融合
      - [ ] 量化 INT8
      - [ ] 内存复用
      - [ ] Batch 与吞吐
      - [ ] OpenVINO 优化
      - [ ] KV Cache 优化
