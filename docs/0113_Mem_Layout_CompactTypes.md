---
Title | Mem Layout CompactTypes
-- | --
Created @ | `2026-11-30T10:20:40Z`
Updated @| `2026-11-30T10:20:40Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/opt/issues/113)

---
# 紧凑数据类型

**数据越小，搬运越少，缓存里装得越多，SIMD 一次处理的元素也越多。** 选择**刚好够用的最小数据类型**，是最直接的内存优化手段之一：用 `uint8_t` 代替 `int`，用 FP16/INT8 代替 FP32，用位域和位图代替布尔数组。它同时减少**内存占用、带宽需求、缓存压力**，并提高**向量化吞吐**。原则见《[Mem Locality](/0110_Mem_Locality)》。

## 收益

设数据元素从 $b_1$ 字节缩小到 $b_2$ 字节：

$$
\text{带宽需求比} = \frac{b_2}{b_1}, \qquad
\text{缓存容纳元素数比} = \frac{b_1}{b_2}, \qquad
\text{SIMD 通道数} = \frac{W}{8\,b}
$$

其中：

- $b_1, b_2$：缩小前后每个元素的字节数；
- $W$：向量寄存器宽度（bit），如 AVX2 为 256；
- $8b$：元素位宽；FP32（$b=4$）在 AVX2 上有 8 通道，INT8（$b=1$）有 32 通道。

把 `int32` 改成 `uint8` 后，同样的内存带宽可以多传 4 倍的元素，同样的 Cache 可以多装 4 倍，一条 SIMD 指令可以多处理 4 倍。对**带宽受限**的程序，收益可接近线性，见《[Roofline 分析](/0107_Tools_Advisor_Roofline)》。

## 常见手段

| 手段 | 例子 | 注意 |
| -- | -- | -- |
| **更小的整数类型** | `int` → `uint8_t`/`int16_t`；`size_t` 索引 → `uint32_t` | **溢出**风险；有符号/无符号转换；小类型在运算时会被**提升**为 `int`，需注意 |
| **缩小索引与指针** | 用 32 位索引代替 64 位指针（数组下标、对象池索引） | 地址空间受限（4G 个元素以内） |
| **降低浮点精度** | FP64→FP32→FP16/BF16；FP32→INT8 量化 | **精度与数值稳定性**，见硬件系列《[FP16 与 BF16](https://junxnone.github.io/xwiki/#/0351_Hardware_Precision_FP16BF16)》《[INT8 与量化](https://junxnone.github.io/xwiki/#/0353_Hardware_Precision_INT8)》 |
| **枚举用小底层类型** | `enum class Color : uint8_t` | 默认 `int`，4 字节 |
| **位域与位图** | 8 个布尔值打包进 1 字节；`std::bitset`、`std::vector<bool>`、`uint64_t` 位图 | 访问需要移位/掩码；`std::vector<bool>` 代理引用语义有坑；并发写同一字节有竞争 |
| **定点数** | 用整数模拟小数，见硬件系列《[定点数](https://junxnone.github.io/xwiki/#/0430_Hardware_Data_FixedPoint)》 | 范围与精度需人工管理 |
| **结构体字段重排与去除填充** | 字段按大小降序排列，`pahole` 查空洞 | 对齐要求；`#pragma pack` 可能导致未对齐访问变慢 |
| **字符串优化** | 小字符串内联（SSO）、字符串驻留、字典编码 | 复杂度 |
| **压缩/编码** | 增量编码（delta）、变长整数（varint）、字典编码、列式存储 | 编解码开销，需 SIMD 加速 |

表中三列：「手段」，「例子」，「注意」。

## 结构体填充示例

```cpp
struct A { char a; double b; char c; int d; };   // 布局：a(1)+pad(7) b(8) c(1)+pad(3) d(4) = 24 字节
struct B { double b; int d; char a; char c; };   // 布局：b(8) d(4) a(1) c(1)+pad(2) = 16 字节
```

两者含相同字段，仅因字段顺序不同，大小就相差 50%。按**对齐要求从大到小**排列字段可以消除大部分填充。用 `sizeof` 与 `offsetof` 或 `pahole` 检查。结合 Cache Line 对齐的更多说明见《[Memory Cacheline](/0036_Mem_CacheLine)》。

## 与 SIMD 的关系

更小的类型让每个向量寄存器装更多元素，是**量化推理**（INT8）和**图像处理**（8 位像素）能高速并行的根本原因：

- 8 位图像用 AVX2 一条指令处理 32 个像素；
- INT8 点积使用 **VNNI** 指令，一条指令完成 4 对 INT8 乘加，见硬件系列《[VNNI](https://junxnone.github.io/xwiki/#/0385_Hardware_SIMD_VNNI)》；
- 但小类型运算要小心**溢出**，需要饱和运算（`_mm256_adds_epu8`）或在更宽的累加器中累加。

## 风险与检查

1. **溢出与截断**：小类型能表示的范围有限，累加时要用更宽的累加器；
2. **隐式转换**：`uint8_t + uint8_t` 结果是 `int`，写回时被截断；开启 `-Wconversion`；
3. **符号性**：有符号/无符号混合比较的 UB 与警告；
4. **可读性**：用 `using` 定义语义化类型别名，`static_assert(sizeof(T)==N)` 固化布局；
5. **未对齐访问与原子性**：位域与紧凑结构的并发访问可能出现数据竞争；
6. **用基准验证**：确认确实是访存受限，缩小类型才有效；若瓶颈在计算，缩小类型的收益有限。

## 小结

- **更小的数据 = 更少的搬运 + 更高的缓存与 SIMD 利用率**；
- 手段：**小整数、窄索引、低精度浮点、位域/位图、结构体重排、压缩编码**；
- 注意**溢出、精度、对齐、并发安全**；
- 先确认**访存受限**，再做数据类型瘦身。

## Reference

- [Wikipedia: Data structure alignment](https://en.wikipedia.org/wiki/Data_structure_alignment)
- [C++ reference: std::bitset](https://en.cppreference.com/w/cpp/utility/bitset)

