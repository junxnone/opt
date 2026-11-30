-----

| Title     | OPT Case Stencil                                   |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:29:01Z`                             |
| Updated @ | `2026-11-30T10:29:01Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/139) |

-----

# Stencil 优化

**Stencil（模板计算）**
是一类每个输出点**只依赖其邻域内固定模式的少量输入点**的计算：热扩散、波动方程、流体模拟、图像滤波、地震成像（RTM）、康威生命游戏。每个格点更新
= 对周围若干格点做加权求和。计算规则、访存规律固定，但**算术强度低**，通常**受内存带宽限制**，优化的核心是**提高数据复用**。已有的
3D 有限差分示例见
[iso3dfd](https://junxnone.github.io/xwiki/#/0209_X_iso3dfd)，与卷积的关系见《[卷积优化](/0138_OPT_Case_Convolution)》。

## 例子：1D/2D/3D

``` cpp
// 1D 3 点 stencil
for (i = 1; i < N-1; ++i) out[i] = c0*in[i] + c1*(in[i-1] + in[i+1]);

// 2D 5 点 stencil（十字形）
out[y][x] = c0*in[y][x] + c1*(in[y-1][x] + in[y+1][x] + in[y][x-1] + in[y][x+1]);

// 3D 7 点 / 更高阶（如 iso3dfd 的 8 阶：每个方向取半径 R=4）
```

``` mermaid
flowchart LR
    A["输出点 (y,x)"] --- B["读 (y-1,x)"]
    A --- C["读 (y+1,x)"]
    A --- D["读 (y,x-1)"]
    A --- E["读 (y,x+1)"]
    A --- F["读 (y,x) 自身"]
```

图中：一个输出点读取自身与四个邻居，共 5 个输入；**相邻输出点的邻域大部分重叠**——同一个输入点会被周围约 5
个输出使用，这是**可复用**的来源。

## 算术强度

以 2D 5 点（FP32）为例，每个输出点 6 次乘法 + 4 次加法 ≈ 9–10 FLOP；若无缓存复用，每点读 5 个输入、写 1
个输出 = 24 字节：

$$ I \\approx \\frac{9\\ \\text{FLOP}}{24\\ \\text{B}} \\approx 0.4\\
\\text{FLOP/B} $$

其中 $I$ 是算术强度；理想复用下每点只需**读 1 个新输入 + 写 1 个输出 = 8 字节**，$I\\approx 1.1$
FLOP/B。两者都**远低于现代 CPU 的屏脊点**（几十 FLOP/B），所以 Stencil
基本是**带宽受限**，见《[Roofline
分析](/0107_Tools_Advisor_Roofline)》。**优化目标就是让每个输入只从内存读一次**。

## 优化手段

### 1\. 缓存分块（空间分块）

把网格切成能放进缓存的块，块内处理完再换下一块，使相邻行/平面的数据**在被换出前复用**：

``` cpp
// 2D：沿 y 方向把整行划成 tile，块内保存 3 行
for (int yy = 1; yy < H-1; yy += TY)
  for (int xx = 1; xx < W-1; xx += TX)
    for (int y = yy; y < min(yy+TY, H-1); ++y)
      for (int x = xx; x < min(xx+TX, W-1); ++x)
        out[y][x] = ...;
```

3D 时尤其重要：只在最内维（unit-stride）不切分，**对其余两维分块**，保证若干平面能留在 L2；块的工作集估算见《[Loop
Tiling](/0125_Loop_Tiling)》。

### 2\. 向量化（沿最内维）

最内维连续，天然适合 SIMD：`in[x-1]`、`in[x]`、`in[x+1]` 对应 3 次**未对齐加载**（错开 1 个元素）。现代
CPU 的未对齐加载几乎无惩罚；也可以用**寄存器 shuffle/align**
减少加载次数。见《[向量化报告](/0131_Loop_Vectorization_Report)》《[AVX-512
实战](/0133_PARA_SIMD_AVX512)》。

### 3\. 寄存器复用与"滑动窗口"

沿某个方向滑动时，**上一次迭代读到的数据在下一次仍有用**，保留在寄存器里：

``` cpp
// 1D 滑动：保持 prev, cur, next 三个寄存器
float prev = in[0], cur = in[1];
for (i = 1; i < N-1; ++i) {
    float next = in[i+1];
    out[i] = c0*cur + c1*(prev + next);
    prev = cur; cur = next;        // 每个输入只加载一次
}
```

高维时沿一个方向做"滚动缓冲"（rolling buffer，只保留 $2R+1$ 个平面/行）。

### 4\. 时间分块（时间倾斜）

Stencil 通常迭代很多时间步：$t+1$ 的结果依赖 $t$。普通做法每个时间步都扫描整个网格（读写
DRAM）。**时间分块（temporal blocking，如 wavefront、diamond
tiling、split tiling）** 在一个空间块上**连续推进多个时间步**再换块，使数据在缓存里被多次使用：

$$ \\text{DRAM 访问量} \\approx \\frac{\\text{原访问量}}{T\_b} $$

其中 $T\_b$ 是一次连续推进的时间步数；理论上访存量可降低 $T\_b$
倍，但**块边界要处理依赖的"光锥"**，实现复杂。适合内存带宽成为明显瓶颈的大规模计算。

### 5\. 非临时存储与 First-touch

  - 输出数据**写后不立即读**时，用**非临时存储**避免 RFO 读，见《[Non-temporal
    Store](/0114_Mem_NonTemporal)》；
  - 多线程 + NUMA：用**与计算相同的并行划分**初始化数组（first-touch），使数据落在使用它的线程所在 NUMA
    节点，见《[NUMA](/0072_Mem_NUMA)》。

### 6\. 多线程并行

沿最外维切分，每个线程处理若干行/平面；线程间边界（halo/幽灵区）仅在**时间步之间**需要同步。注意**负载均衡**与 **False
Sharing**（相邻线程写边界行），见《[负载均衡](/0160_PARA_Sync_LoadBalance)》《[Memory
Cacheline](/0036_Mem_CacheLine)》。

### 7\. 数据布局

  - 多变量时用 **SoA**（每个物理量单独数组），见《[AoS 与 SoA](/0111_Mem_Layout_AoSSoA)》；
  - 避免**数组行长为 2 的幂**引起的缓存冲突与 4K aliasing，必要时**填充**（padding），见《[Memory
    Cacheline](/0036_Mem_CacheLine)》；
  - 大页减少 TLB
    缺失，见硬件系列《[大页](https://junxnone.github.io/xwiki/#/0375_Hardware_Memory_HugePage)》。

## 边界处理

边界点的邻居不完整。常用办法：

| 办法                        | 说明                                                            |
| ------------------------- | ------------------------------------------------------------- |
| **幽灵区（Halo/Ghost cells）** | 数组四周多开 $R$ 层，预先填好边界值，内部循环无需判断                                 |
| **分离内部与边界**               | 内部用最优的规则循环，边界单独处理（循环剥离，见《[Loop Peeling](/0128_Loop_Peeling)》） |
| **条件分支**                  | 简单但慢，不推荐用于热循环                                                 |

表中两列：「办法」，「说明」。

## 评估

1.  **带宽利用率**：实测带宽 ÷ STREAM 测得的可用带宽，应接近
    70%–90%，见硬件系列《[STREAM](https://junxnone.github.io/xwiki/#/0407_Hardware_Perf_STREAM)》；
2.  **Roofline 位置**：是否已贴近 DRAM 斜线；
3.  缓存缺失、TLB 缺失、向量化效率，见《[Advisor Roofline
    分析](/0107_Tools_Advisor_Roofline)》；
4.  参考实现：iso3dfd 优化示例，见
    [iso3dfd](https://junxnone.github.io/xwiki/#/0209_X_iso3dfd)。

## 小结

  - Stencil 每个点依赖固定邻域，**算术强度低、带宽受限**；
  - 优化核心是**数据复用**：**空间分块、滑动窗口/寄存器复用、时间分块**；
  - 配合**向量化、NUMA first-touch、非临时存储、多线程**；
  - 注意**边界处理、数组填充、False Sharing**，以带宽利用率评估。

## Reference

  - Datta et al., *Stencil Computation Optimization and Auto-tuning on
    State-of-the-Art Multicore Architectures*, SC 2008
  - [Wikipedia: Stencil
    code](https://en.wikipedia.org/wiki/Stencil_code)
