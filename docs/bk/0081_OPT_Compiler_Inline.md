-----

| Title     | OPT Compiler Inline                               |
| --------- | ------------------------------------------------- |
| Created @ | `2026-11-30T10:08:54Z`                            |
| Updated @ | `2026-11-30T10:08:54Z`                            |
| Labels    | \`\`                                              |
| Edit @    | [here](https://github.com/junxnone/opt/issues/81) |

-----

# 内联 inline

**内联（Inline）**
是把函数调用替换成函数体本身的优化。它不仅省去调用开销，更重要的是**暴露更多优化机会**：内联之后，编译器可以跨过原来的函数边界做常量传播、死代码消除、向量化。内联也是代价与收益并存的优化：过度内联会膨胀代码，降低指令缓存命中率。

## 内联节省了什么

``` mermaid
flowchart LR
    A["调用点<br/>准备参数 · 压栈 · call"] --> B["被调函数<br/>prologue · 函数体 · epilogue · ret"]
    A -. 内联后 .-> C["直接展开函数体<br/>无调用开销，可继续优化"]
```

图中：

  - 普通调用要经历参数传递、保存/恢复寄存器、`call`/`ret`、栈帧建立与销毁，开销约几个到十几个周期；
  - 内联后函数体直接展开在调用点，**调用开销消失**，且编译器看到的是更大的上下文，可以继续优化。

真正的收益往往来自后者。例如：

``` cpp
inline int square(int x) { return x * x; }
int f() { return square(3) + square(4); }   // 内联后可以被折叠成常量 25
```

小函数在热循环中被调用时，不内联会阻碍向量化（循环里有函数调用，编译器无法向量化），内联后循环体变成纯算术，才能自动向量化，见《[自动向量化](https://junxnone.github.io/xwiki/#/0387_Hardware_SIMD_AutoVec)》。

## 内联的代价

| 代价         | 说明                                                                                                 |
| ---------- | -------------------------------------------------------------------------------------------------- |
| **代码膨胀**   | 每个调用点都复制一份函数体，二进制变大                                                                                |
| **指令缓存压力** | 代码变大，热代码占用更多 L1 指令缓存，命中率下降（见《[Cache](https://junxnone.github.io/xwiki/#/0016_Hardware_CPU_Cache)》） |
| **寄存器压力**  | 展开后活跃变量增多，可能引起寄存器溢出                                                                                |
| **编译时间**   | 展开后代码量增加                                                                                           |
| **调试困难**   | 栈回溯里看不到被内联的函数                                                                                      |

表中两列：「代价」，「说明」。因此**只内联小而热的函数**，大函数内联收益小而代价大。

## 编译器如何决定

编译器基于**成本模型**判断是否内联，考虑函数大小、调用次数、是否在循环内、是否递归等。你可以影响它：

| 手段                                                   | 说明                                                  |
| ---------------------------------------------------- | --------------------------------------------------- |
| `inline` 关键字                                         | C++ 中主要意义是**允许在多个翻译单元定义**（ODR），对是否内联只是**提示**        |
| `__attribute__((always_inline))` / `__forceinline`   | 强制内联，慎用                                             |
| `__attribute__((noinline))` / `__declspec(noinline)` | 禁止内联，用于冷路径、便于剖析、避免膨胀                                |
| 定义在头文件或类内                                            | 成员函数在类内定义默认是 `inline`，且编译器可见函数体才能内联                 |
| `-O2` / `-O3`                                        | 提高优化级别，放宽内联阈值，见《[编译优化选项](/0080_OPT_Compiler_Flags)》 |
| `-finline-limit=N`、`-mllvm -inline-threshold=N`      | 调整阈值                                                |
| **LTO**                                              | 让跨文件的函数也能内联，见《[LTO](/0083_OPT_Compiler_LTO)》        |
| **PGO**                                              | 根据真实运行热度决定内联，见《[PGO](/0082_OPT_Compiler_PGO)》       |

表中两列：「手段」，「说明」。

## 能不能内联：常见障碍

  - 函数体对编译器**不可见**（定义在另一个 `.cpp` 且没有 LTO）；
  - **虚函数**通过基类指针调用（需要去虚化才能内联；`final` 类或编译器能确定类型时可以）；
  - **函数指针**或 `std::function` 间接调用（`std::function` 有类型擦除，通常不能内联；模板和
    lambda 可以）；
  - **递归**函数；
  - 函数体过大。

在性能敏感的代码里，用**模板参数、lambda、CRTP** 代替 `std::function` 和虚调用，让编译器能内联。

## 怎么确认是否被内联

``` bash
g++ -O2 -g -fopt-info-inline-optimized main.cpp   # GCC 报告被内联的调用
# 或查看汇编，看是否还有 call 指令
objdump -d --no-show-raw-insn a.out | grep -A20 '<main>:'
```

也可以用 [Compiler
Explorer](https://junxnone.github.io/xwiki/#/0253_Tools_CompilerExplorer)
对比不同选项下的汇编。

## 小结

  - 内联消除调用开销，更重要的是**暴露跨函数的优化机会**（常量传播、向量化）；
  - 代价是**代码膨胀与指令缓存压力**，只内联小而热的函数；
  - 通过**可见的函数体、模板/lambda、LTO、PGO**让编译器做出更好的决定；
  - 用报告和汇编**确认**，而不是猜测。

## Reference

  - [GCC: Inline](https://gcc.gnu.org/onlinedocs/gcc/Inline.html)
  - [C++ reference: inline
    specifier](https://en.cppreference.com/w/cpp/language/inline)
