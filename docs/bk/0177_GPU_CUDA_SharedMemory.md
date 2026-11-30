-----

| Title     | GPU CUDA SharedMemory                              |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:48:51Z`                             |
| Updated @ | `2026-11-30T10:48:51Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/177) |

-----

# CUDA Shared Memory

**Shared Memory（共享内存）** 是 NVIDIA GPU 每个 **SM（流多处理器）** 上的**片上高速存储**，由同一个
**thread block** 内的线程共享。它的延迟与带宽接近寄存器/L1（延迟约 20–30
周期，带宽极高），比全局显存（数百周期）快一个数量级，是
CUDA 优化中**最重要的手段之一**：用它**缓存重复使用的数据、在线程间交换数据、重排访存以实现合并**。SYCL
中对应的是**局部内存**，见《[Work-Group 与
Sub-Group](/0171_PARA_SYCL_WorkGroup)》《[Barrier](/0172_PARA_SYCL_Barrier)》。CUDA
基础见硬件系列《[CUDA
编程模型](https://junxnone.github.io/xwiki/#/0392_Hardware_GPU_NVIDIA_CUDA)》。

## GPU 存储层次中的位置

``` mermaid
flowchart LR
    R["寄存器<br/>线程私有，最快"] --> S["Shared Memory / L1<br/>block 共享，片上，~20–30 周期"] --> L2["L2 Cache<br/>全芯片共享"] --> G["全局显存 HBM/GDDR<br/>~数百周期，高带宽"]
```

图中：从左到右**容量变大、速度变慢**。Shared Memory 与 L1 缓存共用同一块片上 SRAM（可配置比例，如 Ampere 每
SM 总共 164–192 KB，其中 shared memory 最大约 100–164
KB，具体因架构而异），见硬件系列《[显存与带宽](https://junxnone.github.io/xwiki/#/0391_Hardware_GPU_Memory)》。

## 基本用法

``` cuda
__global__ void tile_kernel(const float* in, float* out, int n) {
    __shared__ float tile[256];                 // 静态共享内存：block 内共享
    int t = threadIdx.x, g = blockIdx.x * blockDim.x + t;
    if (g < n) tile[t] = in[g];                 // 1) 协作地从全局内存加载到共享内存
    __syncthreads();                            // 2) block 内同步（相当于 SYCL 的 group_barrier）
    float v = tile[(t + 1) % blockDim.x];       // 3) 读取其他线程加载的数据
    if (g < n) out[g] = tile[t] + v;
}
// 动态共享内存：大小在启动时指定
extern __shared__ float dyn[];
kernel<<<grid, block, /*shared bytes=*/ block.x * sizeof(float)>>>(...);
```

要点：

  - `__shared__` 变量是**每个 block 一份**，block 内所有线程可见，生命周期等于 block；
  - **必须
    `__syncthreads()`**：写入后、读取前同步，且**所有线程都要执行**（不能放在不一致的分支里，否则死锁，见《[Barrier](/0172_PARA_SYCL_Barrier)》）；
  - 每个 block 的共享内存量有上限（默认 48 KB，可通过属性 `cudaFuncSetAttribute(...,
    cudaFuncAttributeMaxDynamicSharedMemorySize, bytes)` 提高到架构上限）。

## 典型用途

| 用途                  | 说明                                                                                                                               |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| **数据复用（分块/Tiling）** | 矩阵乘、卷积、Stencil：把一个瓦片加载到共享内存，block 内线程**多次读取**，大幅减少全局访存，见《[Loop Tiling](/0125_Loop_Tiling)》《[Stencil 优化](/0139_OPT_Case_Stencil)》 |
| **线程间通信**           | 归约、前缀和、直方图：线程把中间结果放共享内存，其他线程读取，见《[Reduction](/0144_PARA_Patterns_Reduction)》《[Scan](/0145_PARA_Patterns_Scan)》                   |
| **改善访存合并**          | 全局内存读写以连续方式进行（合并），在共享内存里做**转置/重排**，如矩阵转置                                                                                         |
| **缓存只读小表**          | 查找表放共享内存（也可用常量内存/只读缓存）                                                                                                           |
| **软件管理的缓存**         | 比硬件缓存更可控                                                                                                                         |

表中两列：「用途」，「说明」。

### 示例：矩阵转置（合并 + 避免 bank 冲突）

``` cuda
#define TILE 32
__global__ void transpose(const float* in, float* out, int N) {
    __shared__ float tile[TILE][TILE + 1];                  // +1 填充：避免 bank 冲突（见下）
    int x = blockIdx.x * TILE + threadIdx.x, y = blockIdx.y * TILE + threadIdx.y;
    tile[threadIdx.y][threadIdx.x] = in[y * N + x];         // 合并读（沿行）
    __syncthreads();
    x = blockIdx.y * TILE + threadIdx.x; y = blockIdx.x * TILE + threadIdx.y;
    out[y * N + x] = tile[threadIdx.x][threadIdx.y];        // 合并写（转置在共享内存里完成）
}
```

直接转置会使读或写之一变成**跨步访问**（不合并，带宽仅数分之一）；借助共享内存，读写**都**连续。

## Bank 冲突（最重要的性能陷阱）

共享内存被组织成 **32 个 bank**（对应一个 warp 的 32 个线程），**每个 bank 每周期服务一个 32 位字**。同一个
warp 内的线程如果**访问不同 bank**，**一个周期完成**；如果**多个线程访问同一个 bank 的不同地址**，就发生
**bank 冲突**，访问被**串行化**：

$$ \\text{延迟倍数} \\approx \\text{同一 bank 上的最大并发访问数（冲突度 } k\\text{）} $$

其中 $k$-way 冲突意味着该次访问需要 $k$ 个周期。**例外**：多个线程访问**同一个地址**（广播）不算冲突。

``` mermaid
flowchart LR
    A["warp 的 32 个线程<br/>访问 tile[t][c]（列访问，步长 32 个 float）"] --> B["地址 = t*32 + c<br/>bank = (t*32 + c) mod 32 = c<br/>全部落在同一 bank"] --> C["32-way 冲突：串行 32 次"]
    D["填充：tile[t][c] 行宽 33"] --> E["bank = (t*33 + c) mod 32 = (t + c) mod 32<br/>32 个线程分布在 32 个不同 bank"] --> F["无冲突"]
```

图中：`float tile[32][32]` 按列访问时，一个 warp 的线程地址相差 32 个字，**映射到同一个
bank**（32-way 冲突，慢 32 倍）；把第二维改为 33（**填充 +1**），相邻行错开一个 bank，列访问变成无冲突。

| 常见冲突与解决                         | 说明                                                                                                   |
| ------------------------------- | ---------------------------------------------------------------------------------------------------- |
| **按列访问二维数组**                    | 行宽填充 1（`[N][N+1]`）                                                                                   |
| **跨步访问（步长为 2 的幂）**              | 改变步长、填充或 XOR 混淆下标（swizzle）                                                                           |
| **8 字节/16 字节元素（double、float4）** | 以 8/16 字节为粒度的访问有不同的 bank 映射规则（可配置 bank 大小/按半 warp 或四分之一 warp 处理）                                     |
| **检测**                          | Nsight Compute 的 `shared_load/store bank conflicts` 指标，见《[Nsight Compute](/0180_GPU_Nsight_Compute)》 |

表中两列：「常见冲突与解决」，「说明」。

## 容量与占用率

每个 SM 的共享内存总量固定，**每个 block 用得越多，同时驻留的 block 越少，占用率（occupancy）越低**：

$$ N\_{\\text{blocks/SM}} \\le \\left\\lfloor
\\frac{S\_{\\text{SM}}}{S\_{\\text{block}}} \\right\\rfloor $$

其中 $S\_{\\text{SM}}$ 是每 SM 可用共享内存总量，$S\_{\\text{block}}$ 是每个 block
使用量（还要同时满足寄存器、线程数、block 数限制，取最小）。占用率太低，访存延迟无法被其他 warp
掩盖；但也**不是越高越好**——有时更大的瓦片 + 较低占用率更快（更多复用）。用
**`cudaOccupancyMaxActiveBlocksPerMultiprocessor`** 或 Nsight Compute 评估。

## 进阶特性

| 特性                                            | 说明                                                                                                                   |
| --------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| **异步拷贝 `cp.async` / `memcpy_async`（Ampere+）** | 全局→共享内存**直接异步拷贝，绕过寄存器**，可与计算重叠，构成多级流水（`cuda::pipeline`），减少 `__syncthreads` 等待，见《[Stream 与异步](/0178_GPU_CUDA_Stream)》 |
| **TMA（Tensor Memory Accelerator，Hopper）**     | 硬件做多维张量块拷贝                                                                                                           |
| **Warp 级原语替代共享内存**                            | `__shfl_sync`、`__reduce_add_sync` 在寄存器间交换，**不用共享内存与块同步**，见《[Sub-Group 函数](/0175_PARA_SYCL_SubGroup)》                 |
| **分布式共享内存（Hopper 线程块集群）**                     | 集群内的 block 可以访问彼此的共享内存                                                                                               |
| **L1/共享内存分配比例**                               | `cudaFuncSetAttribute(..., cudaFuncAttributePreferredSharedMemoryCarveout, %)`                                       |

表中两列：「特性」，「说明」。

## 小结

  - Shared Memory = **SM 上的片上高速存储，block 内共享**，用于**数据复用、线程间通信、改善合并**；
  - 使用模式：**协作加载 → `__syncthreads()` → 读取计算**；
  - 最大陷阱：**bank 冲突**（32 个 bank，行宽填充 +1 可解决列访问冲突）；
  - 注意**容量与占用率**的权衡，现代 GPU 用 **`cp.async`/TMA、warp shuffle** 进一步优化。

## Reference

  - [CUDA C++ Programming Guide: Shared
    Memory](https://docs.nvidia.com/cuda/cuda-c-programming-guide/)
  - [CUDA C++ Best Practices
    Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/)
