-----

| Title     | GPU Nsight Systems                                 |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:48:58Z`                             |
| Updated @ | `2026-11-30T10:48:58Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/179) |

-----

# Nsight Systems

**NVIDIA Nsight Systems（`nsys`）** 是**系统级性能剖析工具**：把 **CPU 线程、CUDA API
调用、GPU 内核、内存拷贝、NVTX 标注、OS
事件**放在**同一条时间线**上，让你一眼看出**整个应用的时间花在哪**、**GPU
是否空闲、CPU 与 GPU
是否重叠、是否有同步瓶颈**。它位于《[自顶向下排查](/0085_OPT_Method_TopDown)》的上层：先用
Nsight Systems 找到**哪个阶段/内核**有问题，再用 **Nsight Compute** 深入单个内核，见《[Nsight
Compute](/0180_GPU_Nsight_Compute)》。

## 它回答的问题

| 问题                      | 在时间线上看什么                                                           |
| ----------------------- | ------------------------------------------------------------------ |
| **GPU 是否经常空闲？**         | GPU 行的内核之间有大片空白 → 瓶颈在 CPU/数据加载/同步                                  |
| **拷贝与计算是否重叠？**          | 不同 stream 的 H2D/D2H 与内核是否并行，见《[Stream 与异步](/0178_GPU_CUDA_Stream)》 |
| **内核启动开销是否过大？**         | 大量短小内核 + 间隙，考虑融合/CUDA Graph                                        |
| **有没有不必要的同步？**          | `cudaDeviceSynchronize`、`cudaMemcpy`（同步）阻塞 CPU 的位置                 |
| **数据传输占比？**             | H2D/D2H 时间与带宽                                                      |
| **CPU 端瓶颈？**            | CPU 线程在做什么（数据预处理、Python 开销、锁等待）                                    |
| **多 GPU / 多进程的负载与通信**   | NCCL 内核、各 GPU 对齐情况                                                 |
| **哪个阶段（前向/反向/优化器）最耗时？** | 用 **NVTX** 标注的区间                                                   |

表中两列：「问题」，「在时间线上看什么」。

## 使用

``` bash
# 采集（会生成 report.nsys-rep）
nsys profile -o report --trace=cuda,nvtx,osrt,cudnn,cublas ./app args
nsys profile -o report --stats=true python train.py           # 同时在终端输出统计
nsys profile --duration=30 --delay=10 -o report ./app          # 采集 10 秒后开始，持续 30 秒（跳过预热）
# 查看
nsys-ui report.nsys-rep                                        # 图形界面
nsys stats report.nsys-rep                                     # 命令行统计表（cuda_gpu_kern_sum、cuda_api_sum、cuda_gpu_mem_time_sum…）
nsys export --type sqlite report.nsys-rep                      # 导出供脚本分析
```

常用 `--trace` 选项：`cuda`（CUDA API 与内核）、`nvtx`（用户标注）、`osrt`（OS 运行时，如
pthread、`read`）、`cudnn`/`cublas`/`nccl`（库）、`mpi`、`opengl` 等。**采集范围**可以用
`--capture-range=cudaProfilerApi` 配合代码里的
`cudaProfilerStart/Stop`，只采集关键区域。

## NVTX 标注

给代码区间加**有名字的标记**，时间线上就能直接看到"哪一段是什么"：

``` cpp
#include <nvtx3/nvToolsExt.h>
nvtxRangePushA("preprocess");  preprocess();  nvtxRangePop();
nvtxRangePushA("forward");     forward();     nvtxRangePop();
```

``` python
import torch
with torch.cuda.nvtx.range("forward"):       # PyTorch 内置
    out = model(x)
```

框架（PyTorch、TensorFlow）常自带 NVTX 标注，使用 `--trace=nvtx` 即可。

## 如何读时间线

``` mermaid
flowchart TB
    A["顶部：CPU 线程行<br/>(用户代码、CUDA API 调用、OS 调用)"] --> B["CUDA API 行：cudaLaunchKernel / cudaMemcpyAsync / cudaStreamSynchronize"]
    B --> C["GPU 行：每个 stream 的内核与拷贝<br/>(颜色块 = 内核；宽度 = 耗时)"]
    C --> D["NVTX 行：用户标注的阶段"]
```

图中：自上而下依次是 CPU 活动、CUDA API 调用、GPU 上的实际执行与 NVTX 区间。**CPU 上的
`cudaLaunchKernel` 与 GPU 上对应的内核之间的间隔**反映**启动延迟/队列深度**；GPU 行的**空白**就是 GPU
空闲。

### 常见模式与诊断

| 现象                                                 | 可能原因                           | 对策                                                            |
| -------------------------------------------------- | ------------------------------ | ------------------------------------------------------------- |
| **GPU 行有规律的空隙**                                    | CPU 在准备下一批数据（数据加载慢、Python/预处理） | DataLoader 多进程/预取、`pin_memory`、`non_blocking`、把预处理放 GPU       |
| **大量很短的内核，间隙明显**                                   | 内核太小，启动开销（几 μs）占比高             | **内核融合**、CUDA Graph、增大批大小，见《[算子融合](/0183_AI_OperatorFusion)》  |
| **`cudaMemcpy`/`cudaStreamSynchronize` 长时间阻塞 CPU** | 同步等待                           | 异步化、重叠、减少同步点                                                  |
| **H2D/D2H 占比大**                                    | 数据传输瓶颈                         | 减少传输、pinned 内存、数据驻留，见《[USM 与 Buffer](/0173_PARA_SYCL_Memory)》 |
| **多个 stream 没有重叠**                                 | 可分页内存、默认流、隐式同步                 | 见《[Stream 与异步](/0178_GPU_CUDA_Stream)》                        |
| **GPU 内核占满但慢**                                     | 内核本身低效                         | 用 Nsight Compute 分析该内核                                        |
| **多 GPU 中某卡早结束**                                   | 负载不均                           | 见《[负载均衡](/0160_PARA_Sync_LoadBalance)》                        |
| **NCCL 通信与计算串行**                                   | 梯度同步没有重叠                       | 调整 DDP 分桶、通信重叠，见《[oneCCL](/0170_LIB_OneAPI_oneCCL)》的类似思路      |
| **CPU 线程大量时间在锁/`futex`**                           | 同步瓶颈                           | 见《[锁竞争](/0158_PARA_Sync_LockContention)》                      |

表中三列：「现象」，「可能原因」，「对策」。

## 命令行统计

``` bash
nsys stats --report cuda_gpu_kern_sum report.nsys-rep      # 按内核汇总：次数、总时间、平均、占比 → 找 Top 内核
nsys stats --report cuda_api_sum report.nsys-rep           # CUDA API 调用汇总（同步调用耗时）
nsys stats --report cuda_gpu_mem_time_sum report.nsys-rep  # 拷贝时间
nsys stats --report nvtx_sum report.nsys-rep               # NVTX 区间汇总
```

`cuda_gpu_kern_sum` 给出**耗时最多的内核列表**，作为下一步用 Nsight Compute 深入的目标（`ncu
--kernel-name regex:xxx`）。

## 与其他工具的关系

| 工具                       | 关注                                                                                                                     |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------------- |
| **Nsight Systems**       | **整体时间线、系统级**（CPU+GPU+传输+同步）                                                                                           |
| **Nsight Compute**       | **单个内核的微观分析**（占用率、访存、指令、Roofline），见《[Nsight Compute](/0180_GPU_Nsight_Compute)》                                        |
| **nvidia-smi / DCGM**    | 实时监控利用率、功耗，见硬件系列《[nvidia-smi](https://junxnone.github.io/xwiki/#/0393_Hardware_GPU_NVIDIA_SMI)》                        |
| **PyTorch Profiler**     | 框架级算子时间线，可导出到 TensorBoard/Chrome Trace，见《[PyTorch Profiler](/0181_AI_PyTorch_Profiler)》                                |
| **Intel VTune / GPU 分析** | Intel 平台的对应工具，见《[Vtune GPU Hotspots](/0069_Tools_Vtune_AT_GPUHotspots)》《[Vtune XPU Offload](/0068_Tools_Vtune_AT_XPU)》 |

表中两列：「工具」，「关注」。典型流程：**Nsight Systems 找瓶颈阶段 → Nsight Compute 优化 Top 内核 →
再回到 Systems 验证整体效果**，见《[基线](/0084_OPT_Method_Baseline)》。

## 注意事项

1.  **采集开销**：默认较小，但开启过多 trace（如 `osrt` + 高频采样）会增大；**跳过预热**、缩短采集时长；
2.  **时间线对齐**：CPU 与 GPU 时间戳由工具对齐，多机多卡需注意时钟；
3.  **大报告**：长时间采集文件很大，按需用 `--capture-range`；
4.  **权限**：采集 CPU 采样/OS 事件可能需要 `perf_event_paranoid`
    设置，见《[strace](/0098_Tools_Linux_Strace)》中类似的权限提示；
5.  **容器**：需要挂载驱动与 CUPTI 权限。

## 小结

  - Nsight Systems = **CPU+GPU 统一时间线**的系统级剖析工具，回答"时间花在哪、GPU
    是否空闲、是否重叠、同步在哪"；
  - 用 **NVTX** 标注阶段，`nsys profile` 采集，`nsys stats`/`nsys-ui` 分析；
  - 常见发现：**数据加载慢、内核太碎、同步阻塞、传输占比、重叠缺失**；
  - 找到 Top 内核后交给 **Nsight Compute**。

## Reference

  - [NVIDIA Nsight Systems](https://developer.nvidia.com/nsight-systems)
  - [Nsight Systems User
    Guide](https://docs.nvidia.com/nsight-systems/UserGuide/index.html)
