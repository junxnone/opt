-----

| Title     | AI TorchCompile                                    |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:51:48Z`                             |
| Updated @ | `2026-11-30T10:51:48Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/182) |

-----

# torch.compile

**`torch.compile`**（PyTorch 2.x）把 PyTorch 模型**编译成优化后的内核**：它用
**TorchDynamo** 从 Python 字节码中**捕获计算图**，用 **AOTAutograd** 生成前向/反向图，再由
**后端编译器（默认 TorchInductor）** 做**算子融合、内存规划、自动生成 Triton（GPU）/C++
OpenMP（CPU）内核**。一行代码就能获得**常见 1.3–2 倍**（视模型而定）的加速，主要来源是**减少访存（融合）与降低
Python/框架开销**。相关背景见《[算子融合](/0183_AI_OperatorFusion)》《[PyTorch
Profiler](/0181_AI_PyTorch_Profiler)》。

## 使用

``` python
import torch
model = MyModel().cuda().eval()
compiled = torch.compile(model)                       # 默认：backend="inductor", mode="default"
y = compiled(x)                                       # 第一次调用触发编译（慢，几十秒~几分钟），之后快
# 选项
torch.compile(model, mode="reduce-overhead")          # 用 CUDA Graph 降低启动开销，适合小批量/小内核
torch.compile(model, mode="max-autotune")             # 对 matmul/卷积的内核配置做自动调优（编译更久，可能更快）
torch.compile(model, fullgraph=True)                  # 要求整个模型一张图，遇到图中断就报错（便于排查）
torch.compile(model, dynamic=True)                    # 支持动态形状，避免因形状变化重复编译
```

也可以用于函数，`@torch.compile` 装饰器。训练时同样适用（编译前向与反向）。

## 工作流程

``` mermaid
flowchart LR
    A["Python 模型代码"] --> B["TorchDynamo<br/>捕获 FX 计算图<br/>(遇到不支持的操作 → 图中断)"]
    B --> C["AOTAutograd<br/>生成前向/反向图，分解为 ATen 算子"]
    C --> D["TorchInductor<br/>融合、布局、内存规划<br/>→ 生成 Triton / C++ 内核"]
    D --> E["编译缓存 + 执行<br/>(守卫 guards 检查，条件变化则重新编译)"]
```

图中：

  - **TorchDynamo** 在 Python 帧评估层**拦截**执行，把**张量运算**提取成图；其余 Python
    代码照常运行；
  - **AOTAutograd** 提前把前向/反向展开成低层 ATen 算子图；
  - **TorchInductor** 做图优化（融合、常量折叠、布局选择）并**生成内核**：GPU 上用 **Triton**，CPU
    上生成 **C++/OpenMP（可用 AVX-512/AMX 等向量化）**；
  - 编译结果被缓存；**守卫（guards）**检查输入形状/类型/全局状态是否变化，变化则**重新编译**。

## 加速来源

| 来源                              | 说明                                                                                                                                                                            |
| ------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **算子融合（Fusion）**                | 把逐元素算子（加、乘、激活、归一化等）融合成一个内核，**中间结果留在寄存器**，不写回显存。对**带宽受限**的小算子序列收益最大，见《[算子融合](/0183_AI_OperatorFusion)》《[循环合并](/0063_Loop_Fusion)》《[Roofline 分析](/0107_Tools_Advisor_Roofline)》 |
| **减少 Python/框架开销**              | 去掉逐算子的 Python 调度与 Dispatcher 开销，对**小算子多、批小**的模型显著                                                                                                                             |
| **内存规划**                        | 复用缓冲区，减少分配与峰值内存，见《[内存复用](/0184_AI_MemoryReuse)》                                                                                                                               |
| **布局优化**                        | 选择更优的内存布局（如 channels\_last），减少转置                                                                                                                                              |
| **自动调优（max-autotune）**          | 对 matmul/卷积尝试多种 Triton 模板/配置，选最快者                                                                                                                                             |
| **CUDA Graph（reduce-overhead）** | 一次提交整个图，降低内核启动延迟，见《[Stream 与异步](/0178_GPU_CUDA_Stream)》                                                                                                                       |
| **CPU 向量化**                     | Inductor 为 CPU 生成 SIMD 代码，可结合 oneDNN 对 conv/linear 的优化，见《[OpenMP SIMD](/0025_PARA_OpenMP_SIMD)》                                                                               |

表中两列：「来源」，「说明」。\*\*已经是大算子、算力受限的模型（大矩阵乘为主）\*\*收益有限，因为大矩阵乘本来就调用 cuBLAS
的优化内核。

## 图中断（Graph Break）

Dynamo 遇到**无法追踪**的 Python 构造时会**切断图**，退回到 eager
执行，再从后面继续捕获——图被分成多段，**融合机会减少**，并有切换开销：

| 常见图中断原因                                              | 处理                                                                             |
| ---------------------------------------------------- | ------------------------------------------------------------------------------ |
| **数据依赖的控制流**：`if x.sum() > 0:`（依赖张量值）                | 改用 `torch.where`/`torch.cond`，或把判断移出模型                                         |
| **`.item()`、`.tolist()`、`print(tensor)`、`.numpy()`** | 避免在模型内使用（还会引发 GPU 同步，见《[PyTorch Profiler](/0181_AI_PyTorch_Profiler)》）         |
| **不支持的第三方库调用/Python 内建**                             | 重写为 PyTorch 算子，或用 `torch.compiler.disable` 隔离                                  |
| **动态形状 / 数据依赖输出形状**（`nonzero`、`masked_select`）       | 使用 `dynamic=True`、固定形状、`torch._dynamo.config.capture_dynamic_output_shape_ops` |
| **全局变量/副作用修改**                                       | 避免                                                                             |

表中两列：「常见图中断原因」，「处理」。

``` python
import torch._dynamo as dynamo
print(dynamo.explain(model)(x))                 # 查看图数量、图中断位置与原因
torch.compile(model, fullgraph=True)             # 有图中断即报错，便于逐个修复
# 环境变量 TORCH_LOGS="graph_breaks,recompiles" 打印中断与重编译信息
```

## 编译开销与重编译

  - **首次编译耗时**：模型越大越久（几十秒到几分钟）；推理服务需要**预热**，部署时可用**编译缓存**（FX graph
    cache、`TORCHINDUCTOR_CACHE_DIR`）或 AOTInductor 提前编译；
  - **重编译（recompile）**：输入**形状、dtype、设备、requires\_grad**等变化会触发新的编译（有上限
    `torch._dynamo.config.cache_size_limit`）。变长序列/变批大小可用
    `dynamic=True`、`torch._dynamo.mark_dynamic`，或把形状**分桶/填充**到几个固定值；
  - **查看**：`TORCH_LOGS=recompiles`；
  - **多进程/训练**：每个 rank 都编译（可共享缓存）。

## 如何评估收益

``` python
# 公平比较：先预热，再计时，GPU 要同步
for _ in range(3): model(x); compiled(x)
torch.cuda.synchronize()
# 比较 eager 与 compiled 的中位数耗时，并考察输出数值差异（允许小的数值差异）
```

1.  **预热后**测量（排除编译时间），**多次取中位数**，见《[方差与统计显著性](/0093_OPT_Bench_Statistics)》；
2.  对比**吞吐/延迟与峰值显存**；
3.  用 **Profiler** 查看内核数量是否减少、GPU 空白是否消失，见《[PyTorch
    Profiler](/0181_AI_PyTorch_Profiler)》；
4.  **数值一致性**：融合会改变浮点运算顺序，结果有微小差异，对照 eager
    容差检查，见《[快速数学](/0136_OPT_Math_FastMath)》；
5.  对比不同 `mode`：`default` vs `reduce-overhead` vs `max-autotune`。

## 与其他推理加速方案的关系

| 方案                                     | 特点                                                                         |
| -------------------------------------- | -------------------------------------------------------------------------- |
| **`torch.compile`**                    | 保持 PyTorch 生态、动态性好、改动最小；适合训练与推理                                            |
| **TorchScript/`torch.jit`**            | 较旧的图捕获方式，限制多                                                               |
| **ONNX Runtime / OpenVINO / TensorRT** | 导出为静态图，**部署场景优化更激进**（量化、专用内核），见《[OpenVINO 优化](/0185_AI_OpenVINO_Optimize)》 |
| **`torch.export` + AOTInductor**       | 导出可部署的编译产物                                                                 |
| **自定义 Triton/CUDA 内核**                 | 极致性能（如 FlashAttention），可与 compile 共存                                       |

表中两列：「方案」，「特点」。

## 小结

  - `torch.compile` = **Dynamo 捕获图 + AOTAutograd + Inductor
    生成融合内核（Triton/C++）**；
  - 收益主要来自**算子融合、降低 Python/启动开销、内存规划**，对**带宽受限、小算子多**的模型最明显；
  - 注意**图中断、重编译、首次编译耗时、数值差异**；
  - 用 `fullgraph=True`、`TORCH_LOGS` 排查，**预热后**对比，并配合 Profiler。

## Reference

  - [torch.compile
    官方文档](https://pytorch.org/docs/stable/torch.compiler.html)
