-----

| Title     | OPT Branch LikelyUnlikely                          |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:21:05Z`                             |
| Updated @ | `2026-11-30T10:21:05Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/121) |

-----

# likely 与 unlikely

`likely`/`unlikely`
是给**编译器**的**分支概率提示**：告诉它"这个条件**大概率为真/为假**"。编译器据此调整**代码布局**，让**常见路径成为顺序执行的"直线"**，把罕见路径挪到别处，从而改善**取指效率与指令缓存利用率**。它**不会让预测器预测得更准**，主要影响的是**代码排布**。分支预测背景见《[分支预测失败代价](/0119_OPT_Branch_Misprediction)》。

## 用法

### C++20：属性 `[[likely]]` / `[[unlikely]]`

``` cpp
if (x > 0) [[likely]] {
    fast_path();
} else [[unlikely]] {
    handle_error();
}

switch (op) {
    case Add: [[likely]] return a + b;
    case Div: [[unlikely]] return slow_div(a, b);
}
```

### GCC/Clang：`__builtin_expect`

``` cpp
#define likely(x)   __builtin_expect(!!(x), 1)
#define unlikely(x) __builtin_expect(!!(x), 0)

if (unlikely(ptr == nullptr)) { return error(); }
for (...) { if (likely(a[i] != 0)) { ... } }
```

Linux 内核里大量使用这两个宏。`!!(x)` 把任意值规范成 0/1。

### 其他相关提示

| 提示                                                   | 作用                                                      |
| ---------------------------------------------------- | ------------------------------------------------------- |
| `__builtin_unreachable()` / `[[assume(...)]]`（C++23） | 告诉编译器某处**不可达**或某条件**恒成立**，可删除检查，**用错则是未定义行为**           |
| `__attribute__((cold))` / `((hot))`                  | 标记**函数**冷/热：冷函数放到单独段、按体积优化；热函数积极优化                      |
| `__builtin_expect_with_probability`                  | 给出具体概率                                                  |
| `noinline`                                           | 阻止冷函数被内联进热路径，保持热路径紧凑，见《[内联](/0081_OPT_Compiler_Inline)》 |

表中两列：「提示」，「作用」。

## 编译器做了什么

``` mermaid
flowchart LR
    subgraph U["无提示：编译器猜测"]
        u1["if (err) { 错误处理 } ; 正常代码"] --> u2["错误处理代码夹在中间<br/>可能占用热路径的取指带宽"]
    end
    subgraph L["有 unlikely 提示"]
        l1["正常代码连续排布（fall-through）"] --> l2["错误处理代码移到函数末尾/冷段"]
    end
```

图中：

  - 无提示时，编译器不知道哪边常走，布局可能让**常走路径出现跳转**，或把冷代码夹在热代码之间；
  - 有提示后，**常见路径顺序执行（fall-through）**，冷路径被**移到函数尾部或 `.text.unlikely`
    段**，热代码更紧凑，**减少跳转、改善 I-Cache/uop cache 利用率**，见《[Front-End
    Bound](/0090_OPT_TMA_FrontEnd)》；
  - 还会影响**内联决策、寄存器分配、循环展开**的倾向。

## 效果的边界

| 事实             | 说明                                                                  |
| -------------- | ------------------------------------------------------------------- |
| **不改变硬件分支预测**  | 现代 x86 **没有静态分支提示前缀**被使用（早期 Pentium 4 有，后来被忽略），预测器靠运行时历史学习          |
| **主要改变布局**     | 热路径连续，冷路径靠后；收益通常**几个百分点以内**，在分支密集、前端受限的代码里更明显                       |
| **对难预测的分支无帮助** | 数据相关的随机分支，提示也无法让预测变准，应改用《[Branchless](/0120_OPT_Branch_Branchless)》 |
| **提示错误有害**     | 写反了会把热路径推到冷段，反而变慢                                                   |
| **PGO 更可靠**    | PGO 用真实运行数据自动确定概率，比手写提示准确，见《[PGO](/0082_OPT_Compiler_PGO)》          |

表中两列：「事实」，「说明」。

## 使用建议

1.  **只在有把握的地方使用**：错误检查、断言失败、罕见的边界情况、`nullptr` 检查等**确定很少发生**的路径标
    `unlikely`；
2.  **不要滥用**：到处加提示会降低可读性，且实际概率变化后提示变成误导；
3.  **优先使用 PGO**，手写提示用于不便跑 PGO 的场景；
4.  **与冷函数配合**：错误处理放进 `[[gnu::cold]]`/`noinline` 函数，热路径里只留一个调用，让热函数体积更小；
5.  **验证**：
      - 看汇编（Compiler Explorer）确认冷路径确实被移走，见《[Compiler
        Explorer](https://junxnone.github.io/xwiki/#/0253_Tools_CompilerExplorer)》；
      - 对比 `perf stat` 的
        `L1-icache-load-misses`、总耗时，见《[基线](/0084_OPT_Method_Baseline)》。

## 小结

  - `likely/unlikely` 是**分支概率提示**，影响**代码布局**，让**热路径连续**；
  - **不会改善硬件预测**，对随机分支无效；
  - 提示错误有副作用；**PGO 优先**，手写提示用于确定的冷路径；
  - 配合 `cold`/`noinline` 缩小热函数。

## Reference

  - [C++ reference: \[\[likely\]\] and
    \[\[unlikely\]\]](https://en.cppreference.com/w/cpp/language/attributes/likely)
  - [GCC: Other Builtins
    (\_\_builtin\_expect)](https://gcc.gnu.org/onlinedocs/gcc/Other-Builtins.html)
