-----

| Title     | Loop Vectorization Restrict                        |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:28:38Z`                             |
| Updated @ | `2026-11-30T10:28:38Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/132) |

-----

# 指针别名与 restrict

**别名（Aliasing）**
指两个不同的指针（或引用）**指向同一块内存**。对编译器来说，只要**无法证明**两个指针不重叠，就必须**保守地假设它们可能重叠**。这会**阻止许多优化**：向量化、指令重排、把值留在寄存器里、循环不变量外提。**`restrict`**
关键字就是程序员向编译器做的一个**承诺：在这个指针的作用域内，通过它访问的内存不会被其他指针访问**。

## 问题：别名让编译器无法优化

``` cpp
void scale(float* a, const float* b, float k, int n) {
    for (int i = 0; i < n; ++i) a[i] = b[i] * k;
}
```

编译器的顾虑：`a` 与 `b` 可能重叠，例如 `scale(p + 1, p, k, n)`。此时 `a[i]` 写入会改变后面要读的
`b[i+1]`（即 `p[i+1]`），**必须按顺序一个一个算**，不能一次读 8 个元素做
SIMD。所以编译器要么**放弃向量化**，要么**生成运行时重叠检查**（一个检查
+ 向量化和标量两份代码，**代码变大**，且循环次数少时可能不划算）。

``` mermaid
flowchart LR
    A["a 与 b 可能重叠？<br/>(无法证明)"] -->|保守假设：是| B["写 a[i] 可能改变 b[j]<br/>→ 不能重排/并行读取<br/>→ 不向量化、重复加载"]
    A -->|"restrict：承诺否"| C["可以自由重排、向量化、<br/>把值保留在寄存器"]
```

图中：编译器默认走上面的路径；你用 `restrict` 承诺不重叠后，走下面的路径，打开向量化与指令重排。

## 其他受影响的优化

``` cpp
void update(int* p, int* q) {
    *p += 1;
    *q += 1;
    *p += 1;      // 若 p 和 q 可能相同：第三行需要重新读 *p（q 的写可能改变它）
}
```

编译器必须在 `*q += 1` 之后**重新加载 `*p`**；若有 `restrict`，可以把 `*p` 保留在寄存器里，合并成 `*p
+= 2`。同理，别名还妨碍**循环不变量外提**：循环里写 `a[i]` 可能改变 `*k`，所以每次迭代都要重新读 `*k`，见《[Loop
Invariant Code Motion](/0127_Loop_InvariantMotion)》。

## 用法

### C99：`restrict`；C++：`__restrict`（扩展）

``` cpp
void scale(float* __restrict a, const float* __restrict b, float k, int n) {
    for (int i = 0; i < n; ++i) a[i] = b[i] * k;
}
// GCC / Clang / MSVC / ICX 均支持 __restrict（C++ 中非标准但广泛支持）
```

规则（简化）：**在 `restrict`
指针的生命周期内，若有对象通过它被修改，则该对象只能通过它（或基于它派生的指针）访问**。如果违反（调用时
`a` 和 `b` 其实重叠），行为是**未定义的**，结果可能出错且难以排查。

### 其他表达"无依赖"的办法

| 办法                                            | 说明                                                                                                                 |
| --------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| `#pragma omp simd`                            | 承诺**循环迭代之间无依赖**，允许向量化，见《[OpenMP SIMD](/0025_PARA_OpenMP_SIMD)》                                                     |
| `#pragma GCC ivdep` / `#pragma ivdep`（Intel）  | 承诺**忽略假定的**循环携带依赖                                                                                                  |
| `#pragma clang loop vectorize(assume_safety)` | Clang 的类似声明                                                                                                        |
| **局部变量副本**                                    | 把 `*k` 读到局部变量 `float kk = *k;` 再使用，编译器知道局部变量不会被别名                                                                  |
| **`const` 引用不够**                              | `const float* b` 只保证不通过 `b` 修改，**不保证别人不修改同一内存**，所以 `const` 不能代替 `restrict`                                         |
| **不同类型不别名（严格别名）**                             | C/C++ 的**严格别名规则**：`int*` 与 `float*` 不会指向同一对象（`char*` 例外），编译器据此假设；违反（类型双关）是 UB，需用 `memcpy` 或 `-fno-strict-aliasing` |
| **使用 `std::span`/数组引用 + 文档约定**                | 不能表达不重叠，但配合 `restrict` 使用                                                                                          |

表中两列：「办法」，「说明」。

## 严格别名规则（strict aliasing）

C/C++ 规定：**不同类型的指针一般不会指向同一块内存**（除了 `char`、`unsigned char`、`std::byte`
及兼容类型）。GCC 在 `-O2` 起默认启用 `-fstrict-aliasing`：

``` cpp
float f = 1.0f;
int bits = *reinterpret_cast<int*>(&f);      // 违反严格别名，UB，可能被编译器优化掉
int bits2; std::memcpy(&bits2, &f, sizeof f); // 正确的类型双关写法（编译为一条 mov）
// C++20：std::bit_cast<int>(f)
```

严格别名**帮助**编译器做优化（认为 `float*` 写不会影响 `int*`
的值）；违反它的代码在高优化级别下可能"碰巧能工作"之后突然出错。

## 如何验证是否生效

1.  **向量化报告**：加 `restrict` 前报告"possible dependence between
    data-refs"，加后变成 "loop
    vectorized"，见《[向量化报告](/0131_Loop_Vectorization_Report)》；
2.  **汇编**：重叠检查的分支消失，只剩向量循环；
3.  **测试**：用 AddressSanitizer / 单元测试保证调用方**真的没有重叠**（可以在调试版加 `assert`
    检查地址范围不相交）；
4.  对比耗时，见《[基线](/0084_OPT_Method_Baseline)》。

## 使用建议

1.  **只在确信不重叠时加 `restrict`**，并在接口文档里写明"参数不得重叠"（如 BLAS 的约定）；
2.  **优先加在热点函数的参数**，尤其是向量化的循环；
3.  **原地操作（in-place）**要小心：`a == b` 的调用对 `restrict` 版本是 UB，此时可以**另写一个不带
    restrict 的原地版本**；
4.  **类成员指针**也可以加 `__restrict`，但 C++ 中支持有限（某些编译器忽略）；
5.  优先用**局部变量**缓存循环不变量，不依赖 `restrict`；
6.  多线程与别名无关，但 `restrict` 说明的是单线程语义下的无别名。

## 小结

  - **别名**让编译器保守地假设指针可能重叠，阻止**向量化、重排、寄存器缓存、LICM**；
  - **`__restrict`** 是**对编译器的承诺**；违反则 UB；
  - 其他手段：**`omp simd`、`ivdep`、局部副本**；`const` 不等于无别名；
  - 注意**严格别名**规则，用向量化报告与汇编验证。

## Reference

  - [C99: 6.7.3.1 Formal definition of
    restrict](https://en.cppreference.com/w/c/language/restrict)
  - [GCC: Restricting Pointer
    Aliasing](https://gcc.gnu.org/onlinedocs/gcc/Restricted-Pointers.html)
