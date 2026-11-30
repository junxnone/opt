-----

| Title     | OPT Branch LookupTable                             |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:21:08Z`                             |
| Updated @ | `2026-11-30T10:21:08Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/122) |

-----

# 查表替代分支

**查表（Lookup Table，LUT）** 把"根据输入选择不同结果"的 `if/else if/switch`
链，替换成**预先算好的数组，用输入作为下标直接取值**。一次内存读取代替若干次比较与跳转，**没有分支预测失败**，也常常**更容易向量化**。它是一种经典的"**用空间换时间**"，适合**输入取值范围小**、**函数计算比查表慢**的场景。分支代价见《[分支预测失败代价](/0119_OPT_Branch_Misprediction)》。

## 基本例子

### 用数组代替 if/switch 链

``` cpp
// 分支版：根据月份返回天数（忽略闰年）
int days(int m) {
    if (m == 1 || m == 3 || m == 5 || m == 7 || m == 8 || m == 10 || m == 12) return 31;
    if (m == 4 || m == 6 || m == 9 || m == 11) return 30;
    return 28;
}

// 查表版：一次内存读取
static const uint8_t DAYS[13] = {0, 31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31};
int days(int m) { return DAYS[m]; }
```

### 字符分类：256 项的表

``` cpp
// 判断字节是否为字母或数字：用一张 256 项表（每个 uint8_t 对应一个字符）
static uint8_t IS_ALNUM[256];                       // 初始化时填好
bool is_alnum(unsigned char c) { return IS_ALNUM[c]; }   // 代替多个范围比较
// <ctype.h> 里的 isalnum 等在很多 libc 中就是这样实现的
```

### 位计数 popcount（分块查表）

``` cpp
static uint8_t POP8[256];                           // POP8[i] = i 中 1 的个数
int popcount32(uint32_t x) {
    return POP8[x & 255] + POP8[(x >> 8) & 255] + POP8[(x >> 16) & 255] + POP8[x >> 24];
}
// 现代 CPU 有 POPCNT 指令（__builtin_popcount），应优先使用
```

### 函数值的近似：用表 + 插值

``` cpp
// sin 的查表 + 线性插值（精度与表大小成正比，需评估误差）
float sin_lut(float x) {              // x ∈ [0, 2π)
    float t = x * (N / (2*M_PI));
    int   i = (int)t; float f = t - i;
    return SIN[i] + f * (SIN[i+1] - SIN[i]);
}
```

适用于**图像处理（gamma 校正、色彩映射）**、**信号处理（三角函数）**、**CRC 计算**、**量化/反量化**等。

## 表什么时候比分支/计算更快

``` mermaid
flowchart TB
    A{"输入范围小？\n(表放得进缓存)"} -->|否| X["不适合：表太大会缓存缺失"]
    A -->|是| B{"分支/计算开销 > 一次缓存命中的读取？"}
    B -->|是| Y["查表更快"]
    B -->|否| Z["保持分支/计算（可能更快）"]
```

图中：先看**表能否放进缓存**（L1 约 32–48 KB），再比较**原来的分支/计算开销**与**一次缓存命中读取的开销**（约 4–5
个周期）。如果表需要从 L2/L3/DRAM 取，延迟 10–200 个周期，就**可能比直接计算更慢**。

量化条件：

$$ t\_{\\text{表}} = p\_{\\text{hit}}\\cdot t\_{L1} +
(1-p\_{\\text{hit}})\\cdot t\_{\\text{miss}} ;\<; t\_{\\text{计算}} $$

其中：

  - $t\_{\\text{表}}$：查表的平均耗时；
  - $p\_{\\text{hit}}$：表项命中 L1 的概率；
  - $t\_{L1}$：L1 命中延迟（约 4–5 周期）；$t\_{\\text{miss}}$：缺失的平均代价（几十到上百周期）；
  - $t\_{\\text{计算}}$：不用表时直接计算（含分支预测失败的期望代价）的耗时。

可见**表越大、访问越随机，$p\_{\\text{hit}}$ 越低，越不划算**。

## 查表的变体

| 变体                   | 说明                                                                                                                |
| -------------------- | ----------------------------------------------------------------------------------------------------------------- |
| **直接寻址表**            | 输入直接当下标，最快；范围要小                                                                                                   |
| **哈希/二级表**           | 范围大但稀疏时，用哈希或分级（如 Unicode 属性的两级表）                                                                                  |
| **跳转表（jump table）**  | `switch` 的编译器实现：下标 → 目标地址，**间接跳转**，仍可能预测失败，见《[分支预测失败代价](/0119_OPT_Branch_Misprediction)》；若 case 只是返回值，改成**数据表**更好 |
| **函数指针表**            | 按类型选择处理函数，类似虚函数，是间接调用                                                                                             |
| **SIMD 查表（shuffle）** | 用 `pshufb`/`vpermb` 对**寄存器内的小表**（16/32/64 项）做并行查找，一次查 16–64 个字节，位计数、base64、nibble 查表常用                            |
| **状态机转移表**           | 词法分析、协议解析：`state = T[state][byte]`，无分支                                                                            |

表中两列：「变体」，「说明」。

### SIMD 查表示例（pshufb）

``` cpp
// 用 4 位索引在 16 字节表中并行查找 16 个值
__m128i table = _mm_setr_epi8(0,1,1,2,1,2,2,3,1,2,2,3,2,3,3,4);  // 每个 nibble 的 1 的个数
__m128i idx   = _mm_and_si128(v, _mm_set1_epi8(0x0F));
__m128i res   = _mm_shuffle_epi8(table, idx);                     // 一次完成 16 次查表
```

## 注意事项

1.  **缓存占用**：表常驻缓存会**挤占其他数据的缓存空间**；大表在微基准里表现好（热缓存），真实程序里可能更差，见《[Microbenchmark
    陷阱](/0095_OPT_Bench_Pitfalls)》；
2.  **表要 `const` 并对齐**，放在只读段，多线程共享无同步成本；
3.  **初始化成本**：运行时生成的表（`static` 初始化）要摊销；编译期用 `constexpr` 生成，见 C++
    `constexpr` 数组；
4.  **精度**：函数近似表存在误差，需验证；
5.  **越界**：下标必须保证在范围内（先 clamp 或掩码 `& 255`），否则是越界读；
6.  **现代 CPU
    往往有专用指令**（`popcnt`、`lzcnt`、`tzcnt`、`pdep/pext`、`vpshufbitqmb`），能替代表，应优先使用，见硬件系列《[SIMD
    原理](https://junxnone.github.io/xwiki/#/0008_Hardware_SIMD_原理)》。

## 小结

  - 查表 = **预计算 + 下标取值**，用**一次缓存命中读取**代替分支链或计算，**消除分支预测失败**；
  - 条件：**表小（放得进 L1）、计算/分支开销大于读取**；
  - 变体：**直接表、跳转表、SIMD shuffle 查表、状态机表**；
  - 注意**缓存占用与微基准偏差**，用实测决定。

## Reference

  - [Bit Twiddling
    Hacks](https://graphics.stanford.edu/~seander/bithacks.html)
  - Wojciech Muła, [SIMD-friendly algorithms for substring searching /
    popcount](http://0x80.pl/)
