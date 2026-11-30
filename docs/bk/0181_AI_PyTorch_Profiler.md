-----

| Title     | AI PyTorch Profiler                                |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:51:45Z`                             |
| Updated @ | `2026-11-30T10:51:45Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/181) |

-----

# PyTorch Profiler

**PyTorch Profiler（`torch.profiler`）** 是 PyTorch
内置的**性能剖析器**：记录**每个算子（op）在 CPU 与 GPU
上的耗时、调用次数、内存使用、调用栈**，并能导出**时间线（Chrome Trace /
TensorBoard）**。它回答"**模型的时间花在哪些算子上**、**CPU 与 GPU
是否匹配**、**数据加载是否拖慢训练**"，是深度学习性能优化的第一个工具。更底层的 GPU
分析见《[Nsight Systems](/0179_GPU_Nsight_Systems)》《[Nsight
Compute](/0180_GPU_Nsight_Compute)》，Intel 平台的 VTune 分析 PyTorch 见《[Vtune
分析 PyTorch](/0064_Tools_Vtune_pytorch)》。

## 基本使用

``` python
import torch
from torch.profiler import profile, record_function, ProfilerActivity

model = MyModel().cuda().eval()
x = torch.randn(32, 3, 224, 224, device="cuda")

with profile(activities=[ProfilerActivity.CPU, ProfilerActivity.CUDA],
             record_shapes=True, profile_memory=True, with_stack=True) as prof:
    with record_function("inference"):          # 自定义标注区间
        with torch.no_grad():
            model(x)

print(prof.key_averages().table(sort_by="cuda_time_total", row_limit=15))   # 按 GPU 总时间排序
prof.export_chrome_trace("trace.json")          # 导出时间线，用 chrome://tracing 或 Perfetto 打开
```

| 参数                    | 作用                                                  |
| --------------------- | --------------------------------------------------- |
| `activities`          | 采集 `CPU`（算子、框架开销）、`CUDA`（GPU 内核；Intel GPU 用 `XPU`）等 |
| `record_shapes=True`  | 记录每个算子的**输入形状**，便于区分不同形状的同名算子                       |
| `profile_memory=True` | 记录张量内存分配/释放                                         |
| `with_stack=True`     | 记录 Python/C++ **调用栈**（开销大，可导出火焰图）                   |
| `with_flops=True`     | 估算部分算子的 FLOPs                                       |
| `schedule=...`        | **调度**：控制哪些迭代采集（见下）                                 |
| `on_trace_ready=...`  | 采集完成回调（如写入 TensorBoard）                             |

表中两列：「参数」，「作用」。

## 训练循环中的调度

采集整个训练开销大且不必要，用 **`schedule`** 跳过预热，只采集几个迭代：

``` python
from torch.profiler import schedule, tensorboard_trace_handler
sched = schedule(wait=1, warmup=1, active=3, repeat=1)    # 跳过1步，预热1步，采集3步

with profile(activities=[ProfilerActivity.CPU, ProfilerActivity.CUDA],
             schedule=sched,
             on_trace_ready=tensorboard_trace_handler("./log"),
             record_shapes=True, profile_memory=True, with_stack=True) as prof:
    for step, (data, label) in enumerate(loader):
        train_step(data, label)
        prof.step()                                        # 每个迭代结束调用，驱动调度
        if step >= 5: break
```

`wait`（不采集）→ `warmup`（采集但丢弃，让 profiler 本身预热）→
`active`（正式采集）。**预热必不可少**，首个迭代包含 cuDNN
选择、编译、缓存分配，会严重失真，见《[基线](/0084_OPT_Method_Baseline)》。

## 解读结果表

    Name              Self CPU %  Self CPU  CPU total  Self CUDA  CUDA total  # of Calls
    aten::conv2d         0.8%     1.2ms     35ms       0          28ms        53
    aten::addmm          1.5%     2.3ms     40ms       0          22ms        12
    aten::batch_norm     …

| 列                          | 含义                                                                                       |
| -------------------------- | ---------------------------------------------------------------------------------------- |
| **Self CPU**               | 算子**自身**在 CPU 上的耗时（不含子算子）                                                                |
| **CPU total**              | 含子算子的总 CPU 耗时                                                                            |
| **Self CUDA / CUDA total** | 算子在 GPU 上的内核耗时                                                                           |
| **\# of Calls**            | 调用次数                                                                                     |
| 排序依据                       | `self_cuda_time_total`（找 GPU 热点）、`self_cpu_time_total`（找 CPU 开销大的算子）、`cuda_memory_usage` |

表中两列：「列」，「含义」。

### 诊断要点

| 现象                                                        | 含义                                    | 对策                                                                                                                    |
| --------------------------------------------------------- | ------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| **CPU 总时间 ≫ CUDA 时间**，GPU 行有大量空白                          | **CPU 成为瓶颈**：Python 开销、小算子过多、数据预处理、同步 | 算子融合、`torch.compile`、CUDA Graph、增大批、异步数据加载，见《[torch.compile](/0182_AI_TorchCompile)》《[算子融合](/0183_AI_OperatorFusion)》 |
| **某几个算子占大部分 GPU 时间**                                      | 热点算子（卷积、`matmul`、注意力、`softmax`）       | 选用更优实现（FlashAttention、融合内核、混合精度）；深入用 Nsight Compute                                                                   |
| **大量 `aten::copy_`、`cudaMemcpy`、`to(device)`**            | 主机↔设备传输、类型转换多                         | 数据驻留 GPU、`pin_memory` + `non_blocking=True`，见《[Stream 与异步](/0178_GPU_CUDA_Stream)》                                    |
| **大量 `aten::contiguous`、`permute`、`transpose`、`reshape`** | 布局转换开销                                | 统一布局（`channels_last`）、避免重复转换                                                                                          |
| **`cudaStreamSynchronize`/`item()`/`cpu()` 阻塞**           | 隐式同步，GPU 流水线被打断                       | 避免在热路径调用 `.item()`、`.cpu()`、`print(tensor)`                                                                           |
| **DataLoader 等待时间长**（`DataLoader.__next__`）               | 数据加载是瓶颈                               | 增加 `num_workers`、预取、`persistent_workers`、数据预处理移到 GPU                                                                  |
| **内存增长/峰值高**                                              | `profile_memory` 显示分配热点               | 激活重计算、混合精度、及时释放、见《[内存复用](/0184_AI_MemoryReuse)》                                                                       |
| **算子在 fp32 而非 fp16/bf16**                                 | 未使用混合精度/Tensor Core                   | `torch.autocast`，见硬件系列《[Tensor Core](https://junxnone.github.io/xwiki/#/0420_Hardware_GPU_NVIDIA_TensorCore)》         |

表中三列：「现象」，「含义」，「对策」。

## 时间线视图

导出 Chrome Trace 或用 TensorBoard 的 **PyTorch Profiler
插件**（`torch_tb_profiler`）查看：

  - **Overview**：GPU 利用率、各阶段耗时占比、优化建议；
  - **Operator view**：算子耗时排序；
  - **Kernel view**：GPU 内核耗时、占用率估计；
  - **Trace view**：时间线——CPU 线程上的 `aten::` 算子 → `cudaLaunchKernel` → GPU
    流上的内核，可看**启动延迟与空闲**，与《[Nsight
    Systems](/0179_GPU_Nsight_Systems)》的时间线类似但**带有框架语义**（算子名、形状）。

## 注意事项

1.  **GPU 计时是异步的**：用 `torch.cuda.synchronize()` 后再计时，或使用 profiler/CUDA
    Event，否则只测到启动时间：
    ``` python
    torch.cuda.synchronize(); t0 = time.perf_counter(); model(x); torch.cuda.synchronize(); dt = time.perf_counter() - t0
    ```
2.  **预热与稳态**：排除首次迭代；多次测量取中位数，见《[方差与统计显著性](/0093_OPT_Bench_Statistics)》；
3.  **开销**：`with_stack`、`record_shapes`、`profile_memory` 会增加开销（可能 2–10
    倍），**用于定位，不用于测绝对时间**；
4.  **Intel GPU（XPU）**：`ProfilerActivity.XPU`（需
    `intel-extension-for-pytorch`）；CPU 端也可用 VTune ITT 标注，见《[Vtune 分析
    PyTorch](/0064_Tools_Vtune_pytorch)》；
5.  **多 GPU/分布式**：每个 rank 单独采集；NCCL
    通信算子（`nccl:all_reduce`）显示在时间线上，查看是否与计算重叠；
6.  算子级别耗时与硬件极限对比用 Roofline，见《[Roofline
    分析](/0107_Tools_Advisor_Roofline)》。

## 小结

  - `torch.profiler` 记录**算子级 CPU/GPU 耗时、形状、内存、调用栈**，可导出时间线；
  - 用 **`schedule` 跳过预热**，只采集少数迭代；
  - 看 **GPU 空白（CPU 瓶颈）、Top 算子、拷贝/同步、数据加载、混合精度**；
  - 定位后用 `torch.compile`/融合/Nsight 进一步优化；**计时要 `synchronize`**。

## Reference

  - [PyTorch Profiler](https://pytorch.org/docs/stable/profiler.html)
  - [PyTorch Profiler
    Recipe](https://pytorch.org/tutorials/recipes/recipes/profiler_recipe.html)
