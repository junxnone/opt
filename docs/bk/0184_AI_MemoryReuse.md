-----

| Title     | AI MemoryReuse                                     |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:51:55Z`                             |
| Updated @ | `2026-11-30T10:51:55Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/184) |

-----

# 内存复用

深度学习推理（和训练）会产生**大量中间张量（激活）**。如果**每个张量都独立分配内存**，峰值内存等于所有中间结果之和，既**占用显存/内存**，也让**分配/释放与缓存局部性**成为开销。**内存复用（Memory
Reuse / Buffer Reuse）**
利用一个事实：**不同张量的生命周期往往不重叠**——一个张量用完后，它的缓冲区可以**交给之后的张量复用**。这样峰值内存可降到**同一时刻活跃张量**之和。相关思想见《[内存池](/0116_Mem_Allocator_Pool)》《[避免热循环内分配](/0118_Mem_Allocator_HotLoop)》。

## 生命周期与复用

``` mermaid
flowchart LR
    subgraph T["算子序列：A → B → C → D"]
        t1["张量 t1 (A的输出) 生命：A后 ~ B"]
        t2["张量 t2 (B的输出) 生命：B后 ~ C"]
        t3["张量 t3 (C的输出) 生命：C后 ~ D"]
    end
    T --> R["t1 在 B 结束后已无人使用<br/>→ t3 可以直接复用 t1 的内存"]
```

图中：线性网络里每个中间张量只被下一个算子使用，**t1 在 B 执行完后就失效**，其缓冲区可以分给
t3；于是只需**两块缓冲区交替使用**（"乒乓"），峰值内存从
$3\\times$ 降到 $2\\times$ 张量大小。

形式化：设张量 $i$ 的大小为 $m\_i$，生命周期区间为 $\[b\_i, e\_i\]$（产生到最后一次使用），则峰值内存下界为：

$$ M\_{\\text{peak}} \\ge \\max\_{t}\\ \\sum\_{i:\\ b\_i \\le t \\le
e\_i} m\_i $$

其中：

  - $t$：执行的时间步（第几个算子）；
  - 求和对在时刻 $t$ **同时活跃**（生命周期包含 $t$）的所有张量的大小；
  - 最大值就是**任何分配方案都至少需要的内存**。**内存规划**的目标就是用尽量接近这个下界的内存来安排所有张量。

## 内存规划方法

这是一个**动态存储分配（DSA）问题**，一般是 NP 难，实践中用启发式：

| 方法                           | 思路                                                                             |
| ---------------------------- | ------------------------------------------------------------------------------ |
| **按生命周期排序 + 首次适应/最佳适应**      | 把所有张量按大小/开始时间排序，依次放入一块大内存中第一个能放下且**生命周期不冲突**的偏移                                |
| **贪心：大张量优先（Greedy by size）** | 先放最大的，再放小的填缝，降低碎片                                                              |
| **线性扫描 / 复用空闲块**             | 张量释放时把缓冲区还给**空闲列表**，新张量优先复用                                                    |
| **图着色/区间着色**                 | 生命周期重叠的张量用不同"颜色"（缓冲区），不重叠可同色                                                   |
| **离线整体规划**                   | 静态图在编译期就确定所有张量偏移，**运行时零分配**（TFLite、OpenVINO、TVM、ONNX Runtime 的 memory planner） |
| **运行时缓存分配器**                 | 动态图（PyTorch）用**缓存分配器（caching allocator）**：释放的显存不还给驱动而是留在池里，下次同大小请求直接复用         |

表中两列：「方法」，「思路」。静态图适合**离线最优规划**；动态图依赖**运行时缓存分配器**，但碎片与形状变化会带来额外占用。

## 原地操作（In-place）

输出直接**覆盖输入的缓冲区**，省去一块内存：

``` python
x = torch.relu_(x)          # 下划线后缀：原地版本
x.add_(1)                   # 原地加
nn.ReLU(inplace=True)
```

| 注意        | 说明                                                 |
| --------- | -------------------------------------------------- |
| **推理中安全** | 输入不再需要时，原地操作最划算（框架的图优化会自动做 "in-place relu/add"）    |
| **训练中危险** | 反向传播需要保存输入/输出时，原地覆盖会破坏计算图，报错或结果错误；要确认自动求导不再需要      |
| **别名与视图** | 对视图的原地修改会影响底层数据                                    |
| **与融合配合** | 融合内核可以直接写回输入缓冲区，见《[算子融合](/0183_AI_OperatorFusion)》 |

表中两列：「注意」，「说明」。

## 训练中的内存：用重计算换内存

训练要保存**前向激活**供反向使用，显存占用随层数/批大小增长。

  - **激活重计算（Activation / Gradient
    Checkpointing）**：前向时只保存**部分检查点**，其余激活在反向时**重新计算**，以**约
    30% 额外计算换取大幅降低激活内存**（`torch.utils.checkpoint`）；
  - **混合精度**：激活用 FP16/BF16 存储，内存减半，见硬件系列《[FP16 与
    BF16](https://junxnone.github.io/xwiki/#/0351_Hardware_Precision_FP16BF16)》；
  - **优化器状态分片（ZeRO/FSDP）**、**梯度累积**（小 micro-batch）、**CPU/NVMe 卸载**；
  - 显存构成与估算见《[PyTorch Profiler](/0181_AI_PyTorch_Profiler)》的
    `profile_memory`。

## 推理中的内存

| 项                  | 说明                    | 复用方法                                                                                                                                                         |
| ------------------ | --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **权重**             | 常驻，大小固定               | 量化（INT8/INT4）、权重共享、多实例共享一份（mmap），见 AI 系列量化文章                                                                                                                 |
| **激活（中间张量）**       | 随算子产生、很快失效            | **内存规划/复用**（本文）、融合、原地操作                                                                                                                                      |
| **KV Cache（LLM）**  | 随序列长度与并发线性增长，常是显存主要消耗 | **分页管理（PagedAttention）**：把 KV 按固定大小块分配，**按需增长、释放块复用**，消除碎片与预留浪费；前缀共享；KV 量化，见硬件系列《[LLM 推理基准](https://junxnone.github.io/xwiki/#/0449_Hardware_Perf_LLMBench)》 |
| **工作区（workspace）** | 卷积/GEMM 的临时缓冲         | 多个算子**共享同一块工作区**（取最大需求）                                                                                                                                      |
| **输入/输出缓冲**        | 与请求相关                 | 复用缓冲池，避免每次请求分配                                                                                                                                               |
| **多流/多请求并发**       | 每个请求各自的中间张量           | 按流划分内存池，或限制并发                                                                                                                                                |

表中三列：「项」，「说明」，「复用方法」。

## 运行时分配器与碎片

PyTorch 的 CUDA 缓存分配器：

  - 释放的块留在池里，**同大小请求复用**，避免频繁 `cudaMalloc/cudaFree`（它们很慢且会同步）；
  - 问题：**碎片**（大量不同大小的块）导致"总空闲足够但找不到连续块"→ OOM；
  - 缓解：
    ``` bash
    export PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True       # 可扩展段，减少碎片
    export PYTORCH_CUDA_ALLOC_CONF=max_split_size_mb:128          # 限制大块拆分
    ```
    ``` python
    torch.cuda.memory_summary(); torch.cuda.memory_allocated(); torch.cuda.max_memory_allocated()
    torch.cuda.empty_cache()                                       # 把缓存块还给驱动（一般不必，会引起重新分配开销）
    ```
  - 形状**频繁变化**（变长序列）加剧碎片，用**分桶/填充到固定几种形状**、`dynamic`
    形状策略，见《[torch.compile](/0182_AI_TorchCompile)》。

CPU 侧同理：用高效分配器（jemalloc/tcmalloc），见《[jemalloc 与
tcmalloc](/0115_Mem_Allocator_JemallocTcmalloc)》；oneDNN/OpenVINO 的
scratchpad 机制复用临时缓冲。

## 缓存与局部性的额外收益

复用同一块缓冲区还有**性能**上的好处：热点缓冲区常驻缓存，**更少的缺页、TLB 缺失与缓存冷启动**，见《[Mem
Locality](/0110_Mem_Locality)》《[Mem
TLB](/0073_Mem_TLB)》。预分配好的内存还避免推理时的**分配抖动**，利于**尾延迟**，见《[Latency
与 Throughput](/0078_OPT_Method_LatencyThroughput)》。

## 评估

1.  **峰值内存**：`torch.cuda.max_memory_allocated()`、`nvidia-smi`、OpenVINO/ONNX
    Runtime 的内存统计；
2.  **内存时间线**：`profile_memory=True` 的内存曲线，找峰值发生位置与持有者；
3.  **复用率**：规划后的总内存 ÷ 所有张量大小之和；
4.  **性能**：分配次数、分配耗时是否下降，见《[基线](/0084_OPT_Method_Baseline)》。

## 小结

  - 内存复用利用**张量生命周期不重叠**，让缓冲区被后续张量复用，峰值降到**同时活跃张量之和**；
  - 手段：**静态内存规划（离线）、缓存分配器（运行时）、原地操作、共享工作区**；
  - 训练用**激活重计算**换内存；LLM 推理用 **PagedAttention** 管理 KV Cache；
  - 注意**碎片、动态形状、原地操作与自动求导的冲突**。

## Reference

  - Kwon et al., *Efficient Memory Management for Large Language Model
    Serving with PagedAttention*, SOSP 2023
  - [PyTorch: CUDA semantics - Memory
    management](https://pytorch.org/docs/stable/notes/cuda.html#memory-management)
