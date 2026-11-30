-----

| Title     | Mem Layout AoSSoA                                  |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:20:25Z`                             |
| Updated @ | `2026-11-30T10:20:25Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/111) |

-----

# AoS 与 SoA

**AoS（Array of Structures，结构体数组）** 与 **SoA（Structure of Arrays，数组的结构体）**
是两种组织"一批对象"的内存布局。选择哪一种，直接决定**缓存利用率和能否被 SIMD 向量化**。这是数据导向设计（Data-Oriented
Design）最经典的一个例子。局部性背景见《[Mem Locality](/0110_Mem_Locality)》，Cache Line
见《[Memory Cacheline](/0036_Mem_CacheLine)》。

## 两种布局

``` cpp
// AoS：每个粒子的所有字段放在一起
struct Particle { float x, y, z, vx, vy, vz, mass; int id; };
Particle p[N];

// SoA：每个字段单独存成一个数组
struct Particles {
    float x[N], y[N], z[N];
    float vx[N], vy[N], vz[N];
    float mass[N];
    int   id[N];
};
```

``` mermaid
flowchart LR
    subgraph A["AoS 内存：字段交错"]
        a1["x0 y0 z0 vx0 vy0 vz0 m0 id0"] --> a2["x1 y1 z1 vx1 vy1 vz1 m1 id1"] --> a3["…"]
    end
    subgraph S["SoA 内存：同类字段连续"]
        s1["x0 x1 x2 x3 …"] --> s2["y0 y1 y2 y3 …"] --> s3["z0 z1 z2 z3 …"]
    end
```

图中：

  - **AoS**：同一个对象的字段相邻，**访问一个对象的全部字段很高效**；但如果只访问其中一个字段（如只更新所有粒子的 `x`），每个
    Cache Line 里混着大量用不上的字段；
  - **SoA**：同一个字段的所有对象相邻，**只访问某个字段时是连续的、紧密的**，Cache Line 里全是有用数据，也正好适合
    SIMD 一次加载多个同类元素。

## 为什么 SoA 常常更快

以"只对所有粒子的 `x` 加上 `vx * dt`"为例（读 `x`、`vx`，写 `x`）：

| 方面                          | AoS                                                                              | SoA                                        |
| --------------------------- | -------------------------------------------------------------------------------- | ------------------------------------------ |
| **每个 Cache Line（64 B）有用数据** | 结构体 32 字节，一条 Cache Line 含 2 个粒子，但只用到其中 8 字节 → **有用比例 25%**                       | 一条 Cache Line 含 16 个连续 `float`，**100% 有用** |
| **数据移动量**                   | 为了读 8 字节要搬 32 字节                                                                 | 只搬需要的                                      |
| **SIMD 加载**                 | 同类字段不连续，需要 gather 或 shuffle，见《[Gather 与 Scatter](/0134_PARA_SIMD_GatherScatter)》 | 直接 `loadu` 连续加载，自动向量化容易                    |
| **预取**                      | 步长为结构体大小，硬件预取器可处理但带宽浪费                                                           | 连续流，预取最理想                                  |

表中三列：「方面」，AoS 与 SoA 各自情况。有用数据占比 $\\eta$ 可粗略估算：

$$ \\eta = \\frac{\\text{本次访问使用的字节数}}{\\text{搬运的 Cache Line 总字节数}} $$

其中分子是循环里真正读写的字段字节数，分母是它们所在的整条 Cache Line 的字节数。AoS 访问部分字段时 $\\eta$
小，等价于有效内存带宽下降。

## AoS 更合适的情况

SoA 并非总是更好：

  - **一次访问对象的大多数字段**（如对每个粒子都读写全部字段）：AoS 的字段在同一条 Cache Line，**局部性更好**，SoA
    需要同时从多个数组读取（多路数据流，可能超出硬件预取器和 TLB 的处理能力）；
  - **随机访问单个对象**（按 id 取一个对象）：AoS 一次 Cache Miss 取到全部字段，SoA 需要 K 次；
  - **对象数量少**，数据全在缓存里；
  - 代码**可读性与对象语义**：AoS 更自然，接口更简单。

## 折中：AoSoA（分块混合）

**AoSoA**（Array of Structure of Arrays，也叫 tiled/blocked
SoA）把对象按固定大小的块分组，**块内用 SoA，块间用 AoS**：

``` cpp
constexpr int B = 8;                      // 块大小 = SIMD 宽度（AVX2 的 FP32 通道数）
struct Block { float x[B], y[B], z[B]; }; // 块内 SoA
Block blocks[N / B];                      // 块间数组
```

  - 块内同类字段连续，**一次 SIMD 加载刚好一个块的某个字段**；
  - 访问同一个对象的全部字段时，它们落在同一个块内（相距很近），**局部性也不差**；
  - 图形/物理引擎（如 Intel ISPC 的数据布局、粒子系统）常用。

## 如何选择

``` mermaid
flowchart TB
    Q1{"热循环是否只访问\n少数几个字段？"} -->|是| SOA["SoA (或 AoSoA)"]
    Q1 -->|否：用到大部分字段| Q2{"是否需要 SIMD 向量化？"}
    Q2 -->|是| AOSOA["AoSoA"]
    Q2 -->|否| AOS["AoS"]
```

图中：先看**热循环用到多少字段**——只用少数几个就选 SoA；用到大部分字段再看**是否要向量化**，需要则选 AoSoA，否则 AoS
足够。更一般的做法是**按访问模式分组**：经常一起访问的字段放一个结构（"热字段"），不常用的放另一个，见《[冷热数据分离](/0112_Mem_Layout_HotCold)》。

## 工程实践

1.  **先剖析再改**：用 VTune Memory Access / `perf` 确认是访存受限，且 Cache
    利用率低，见《[自顶向下排查](/0085_OPT_Method_TopDown)》；
2.  **对热点数据结构做 SoA 化**，其余保持 AoS；
3.  **封装访问接口**：用视图（view）、`std::mdspan` 或代理类隐藏布局，让调用方代码不依赖具体布局，便于切换；
4.  **对齐**：SoA 数组按 32/64
    字节对齐，便于对齐加载，见硬件系列《[数据对齐](https://junxnone.github.io/xwiki/#/0429_Hardware_Data_Alignment)》；
5.  **注意伪共享与数组间的 4K aliasing**：多个 SoA 数组起始地址相差 4 KB 整数倍时，可能出现 4K
    aliasing 误判而变慢，可加少量偏移填充；
6.  GPU 上同样适用：相邻线程访问相邻地址（合并访存）要求 SoA 风格，见《[GPU 性能优化](/0046_GPU)》。

## 小结

  - **AoS**：对象字段相邻，适合**整体访问对象**；**SoA**：同类字段相邻，适合**只访问部分字段与 SIMD**；
  - SoA 提高**Cache 有用数据比例**与**向量化友好度**；
  - **AoSoA** 兼顾两者；
  - 选择取决于**访问模式**，先测量再改。

## Reference

  - [Wikipedia: AoS and SoA](https://en.wikipedia.org/wiki/AoS_and_SoA)
  - Mike Acton, *Data-Oriented Design and C++*, CppCon 2014
