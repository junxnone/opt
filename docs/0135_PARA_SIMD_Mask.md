---
Title | PARA SIMD Mask
-- | --
Created @ | `2026-11-30T10:28:48Z`
Updated @| `2026-11-30T10:28:48Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/opt/issues/135)

---
# 掩码与尾部处理

向量化循环有两个常见难题：**循环次数不是向量宽度的整数倍**（剩下一小段"尾部"），以及**循环体里有条件**（只有部分元素需要处理）。**掩码（Mask）** 就是解决这两个问题的工具：用一个**逐通道的开关**标记哪些元素参与运算，其余通道不执行、不写回、也不会触发异常。它让向量代码不必退化成标量循环。

## 为什么需要

```mermaid
flowchart LR
    A["数组长度 n = 21<br/>向量宽度 8 (AVX2 FP32)"] --> B["主循环处理 16 个<br/>(2 个满向量)"]
    A --> C["尾部剩 5 个<br/>不足一个向量"]
    C --> D{"怎么处理？"}
    D --> D1["标量循环（5 次）"]
    D --> D2["掩码向量（1 次，只开 5 个通道）"]
    D --> D3["填充到 8 的倍数（需要多分配）"]
```

图中：尾部不足一个向量时有三种办法——**标量循环**（简单，但对短循环占比大）、**掩码向量**（一次完成）、**填充**（浪费内存，要保证不越界），见《[Loop Peeling](/0128_Loop_Peeling)》。

## 三种常见处理

### 1. 标量尾部循环

```cpp
size_t i = 0;
for (; i + 8 <= n; i += 8) { /* AVX2 主循环 */ }
for (; i < n; ++i)         { /* 标量处理最后 n % 8 个 */ }
```

最简单、最通用。**缺点**：尾部最多 7 个元素，但标量循环逐个处理；当**每次调用的 n 很小**（比如 5–30）时，尾部占总耗时的比例可达一半以上，还带来分支预测与代码膨胀。

### 2. AVX-512 / SVE 的掩码寄存器（最干净）

```cpp
__mmask16 m = (n - i >= 16) ? 0xFFFF : (__mmask16)((1u << (n - i)) - 1);   // 低 (n-i) 位置 1
__m512 v = _mm512_maskz_loadu_ps(m, a + i);        // 掩码为 0 的通道不读内存（不会越界、不触发缺页）
v = _mm512_mul_ps(v, k);
_mm512_mask_storeu_ps(b + i, m, v);                // 只写掩码为 1 的通道
```

要点：

- `maskz_load`：掩码为 0 的通道**不访问内存**，**即使越过数组末尾也安全**（不会触发 segfault）；
- `mask_store`：只写掩码为 1 的位置；
- 整个循环可以统一写成**每轮都用掩码**（最后一轮自然处理尾部），不需要独立的尾部循环；
- **ARM SVE** 的 **predicate** 思路相同，并且有 `whilelt` 指令自动生成循环谓词，写出的循环天然无尾部，见硬件系列《[ARM NEON 与 SVE](https://junxnone.github.io/xwiki/#/0416_Hardware_SIMD_ARM)》。

### 3. AVX2 上的掩码加载/存储

AVX2 没有掩码寄存器，但有**基于向量的掩码**加载/存储（`vmaskmov`）：

```cpp
// 生成 "前 r 个通道有效" 的掩码（r = n - i < 8）
alignas(32) static const int mask_tbl[16] = {-1,-1,-1,-1,-1,-1,-1,-1, 0,0,0,0,0,0,0,0};
__m256i m = _mm256_loadu_si256((const __m256i*)(mask_tbl + 8 - r));   // 滑动窗口取前 r 个 -1
__m256 v  = _mm256_maskload_ps(a + i, m);          // 掩码为 0 的通道不读内存，返回 0
v = _mm256_mul_ps(v, k);
_mm256_maskstore_ps(b + i, m, v);
```

`vmaskmov` 的性能在某些微架构上较弱（尤其是 AMD 旧核的 maskstore），使用前要实测。

### 4. 重叠最后一个向量（overlapping tail）

当**可以重复计算**且**操作是幂等**（相同输入得到相同输出，如逐元素 `b[i] = f(a[i])`）时，最后一个向量从 `n - 8` 开始加载：

```cpp
if (n >= 8) {
    for (; i + 8 <= n; i += 8) process(a + i, b + i);
    if (i < n) process(a + n - 8, b + n - 8);      // 尾部与前一个向量重叠，部分元素被重复计算一次
}
```

**要求**：`n >= 向量宽度`，且重复计算无副作用（不适用于原地累加、`+=` 等）。**无需掩码、无分支循环**，常用于字符串/字节处理。

## 条件操作：用掩码代替分支

循环里有 `if` 时，把"条件"变成**掩码**，两条路径都算，再选择：

```cpp
// for i: if (a[i] > 0) b[i] = a[i] * k; else b[i] = 0;
__mmask16 m = _mm512_cmp_ps_mask(va, zero, _CMP_GT_OQ);
__m512 r = _mm512_maskz_mul_ps(m, va, vk);     // 掩码为 0 的通道清零
```

| 操作 | AVX-512 | AVX2 |
| -- | -- | -- |
| 比较得到掩码 | `cmp_ps_mask` → `__mmask16` | `cmp_ps` → 全 1/全 0 的向量 |
| 按掩码选择 | `mask_blend_ps` / `mask_mov` | `blendv_ps` |
| 掩码清零 | `maskz_*` | `and` 掩码向量 |
| 掩码合并（保留原值） | `mask_*` | `blendv` |
| **压缩存储**（只存满足条件的元素，紧凑排列） | `mask_compressstoreu_ps` | 需要用查表 + shuffle 模拟 |
| 掩码计数 | `popcnt(mask)` / `kpopcnt` | `movemask` + `popcnt` |

表中三列：「操作」，AVX-512 与 AVX2 的做法。这相当于《[Branchless 写法](/0120_OPT_Branch_Branchless)》的 SIMD 版本。

## 掩码与"被屏蔽通道的异常"

掩码为 0 的通道：

- **不会产生浮点异常**（如除零），**不会读/写内存**（因此不会因越界而崩溃）；
- 但**依然会占用执行资源**（掩码只是"丢弃结果"，指令照样发射，**吞吐不变**）。所以**掩码不会让稀疏条件更快**，只是正确与方便；若条件很稀疏（1% 满足），更适合先**压缩出索引再处理**。

## 小结

- **掩码**解决向量化的**尾部**与**条件**问题：逐通道开关，屏蔽通道不写内存、不抛异常；
- 尾部处理方案：**标量尾部、掩码向量（AVX-512/SVE 最佳）、AVX2 `maskload`、重叠尾部**；
- 条件操作用**比较生成掩码 + 选择/清零/压缩**；
- 注意掩码**不省执行资源**，极稀疏条件应先压缩。

## Reference

- [Intel Intrinsics Guide: mask operations](https://www.intel.com/content/www/us/en/docs/intrinsics-guide/index.html)

