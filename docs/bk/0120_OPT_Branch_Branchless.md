-----

| Title     | OPT Branch Branchless                              |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:21:02Z`                             |
| Updated @ | `2026-11-30T10:21:02Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/120) |

-----

# Branchless 写法

**无分支（Branchless）编程**用**算术、位运算、条件移动（`cmov`）或 SIMD 掩码**代替
`if/else`，让两条路径的结果都被计算，再**选择**其中一个。这样 CPU
没有分支需要预测，也就**没有预测失败的代价**，并且更容易被**向量化**。它适合**分支难以预测**的场景，见《[分支预测失败代价](/0119_OPT_Branch_Misprediction)》。

## 基本思想

``` mermaid
flowchart LR
    subgraph B["有分支"]
        b1["if (cond)"] -->|真| b2["计算 A"]
        b1 -->|假| b3["计算 B"]
    end
    subgraph N["无分支"]
        n1["同时计算 A 和 B"] --> n2["按 cond 选择结果<br/>(cmov / 掩码 / 算术)"]
    end
```

图中：

  - 有分支：根据条件走一条路径，**预测错时代价大**，但只做一份计算；
  - 无分支：**两条路径都计算**，再用条件选择结果，**代价固定**，没有预测问题；
  - 因此无分支适合**两条路径计算量都很小**的情形；如果某条路径很重（函数调用、大量计算），无分支会白白多做。

## 常用技巧

### 1\. 条件移动（cmov）与三元运算符

``` cpp
int r = cond ? a : b;     // 编译器常把简单三元表达式编译成 cmov（无分支）
```

编译器是否生成 `cmov` 取决于它对分支可预测性的估计；可以看汇编确认，也可以用 PGO
指导，见《[PGO](/0082_OPT_Compiler_PGO)》。

### 2\. 比较结果当作 0/1 参与运算

``` cpp
sum += (x >= 128) * x;           // 条件乘法：x>=128 时加 x，否则加 0
count += (x < 0);                // 条件计数
```

比较表达式的值是 0 或 1，直接参与算术，代替 `if (…) sum += x`。

### 3\. 位掩码选择

``` cpp
// 取 a, b 中的较小值（无分支）
int min(int a, int b) { int m = -(a < b); return (a & m) | (b & ~m); }

// 绝对值
int abs_(int x) { int m = x >> 31; return (x ^ m) - m; }   // 算术右移得到符号掩码（0 或 -1）

// 带符号的 clamp，位运算形式
x = x < lo ? lo : (x > hi ? hi : x);    // 通常编译为 cmov/minmax 指令
```

要点：`mask = -(cond)` 得到全 1（真）或全 0（假）的掩码，`(a & mask) | (b & ~mask)`
实现"cond ? a : b"。

### 4\. 使用现成的 min/max 与饱和指令

`std::min/std::max`、`_mm_min_epi32`、`_mm_max_ps`、饱和加减（`_mm_adds_epu8`）都是**单条无分支指令**。

### 5\. SIMD 掩码（向量化的无分支）

``` cpp
// 对数组每个元素：x >= 128 则累加
__m256i thr = _mm256_set1_epi32(127);
__m256i acc = _mm256_setzero_si256();
for (int i = 0; i < n; i += 8) {
    __m256i v    = _mm256_loadu_si256((__m256i*)(a + i));
    __m256i mask = _mm256_cmpgt_epi32(v, thr);          // v > 127 → 全 1
    acc = _mm256_add_epi32(acc, _mm256_and_si256(v, mask));
}
```

向量比较产生**掩码**，再用与、混合（`blendv`）或 AVX-512
的掩码寄存器选择，**一次处理多个元素且没有分支**，见《[掩码与尾部处理](/0135_PARA_SIMD_Mask)》。

### 6\. 查表

用数组下标代替 `if/switch` 链，见《[查表替代分支](/0122_OPT_Branch_LookupTable)》。

### 7\. 二分查找的无分支版本

``` cpp
// 无分支二分：每步用 cmov 更新区间，而不是 if/else
size_t lo = 0, n = size;
while (n > 1) {
    size_t half = n / 2;
    lo += (a[lo + half - 1] < key) ? half : 0;    // 编译器生成 cmov
    n -= half;
}
```

经典二分里的 `if (a[mid] < key)` 分支几乎完全不可预测，无分支写法在大数组上能明显更快（还可以配合预取）。

## 何时不该用

| 情况                        | 原因                                   |
| ------------------------- | ------------------------------------ |
| 分支**高度可预测**（如 99% 一个方向）   | 有分支几乎没代价，而无分支必须算两边，还会引入数据依赖，**可能更慢** |
| 一条路径**很重**（函数调用、IO、大量计算）  | 无分支要把重路径也算一遍，浪费                      |
| 路径有**副作用**（写内存、异常、可能越界读取） | 提前计算两边可能越界、改变状态                      |
| 可读性要求高、非热点                | 技巧代码难维护，只用在剖析确认的热点                   |
| 编译器**已经**生成了 `cmov`       | 手写没有额外收益                             |

表中两列：「情况」，「原因」。

## 依赖链的代价

无分支写法把**控制依赖**变成**数据依赖**：结果必须等条件算出来才能选择，而分支预测正确时 CPU
可以提前推测执行后续指令，**没有这种等待**。所以：

  - 分支预测**很准**时，有分支版本可能更快；
  - 分支预测**很差**时，无分支版本更快；
  - 临界点大致在预测失败率 **约 5%–15%** 之间，随微架构与路径长度而变，**以实测为准**。

## 验证方法

1.  `perf stat -e branches,branch-misses` 看失败率是否显著下降；
2.  看汇编：是否真的出现 `cmov`、`pcmpgt`、`blend` 而不是 `jcc`，见《[Compiler
    Explorer](https://junxnone.github.io/xwiki/#/0253_Tools_CompilerExplorer)》；
3.  在**真实分布**的数据上测量，而不是单一输入，见《[Microbenchmark
    陷阱](/0095_OPT_Bench_Pitfalls)》；
4.  对比前后总时间，见《[基线](/0084_OPT_Method_Baseline)》。

## 小结

  - 无分支 = **两边都算 + 条件选择**，消除预测失败代价，便于向量化；
  - 技巧：**`cmov`/三元、比较结果当 0/1、位掩码、min/max、SIMD 掩码、查表**；
  - 只在**分支难以预测且路径便宜**时使用；
  - 以**预测失败率与实测**为准，注意数据依赖。

## Reference

  - [Wikipedia: Branch
    predictor](https://en.wikipedia.org/wiki/Branch_predictor)
  - [Bit Twiddling
    Hacks](https://graphics.stanford.edu/~seander/bithacks.html)
