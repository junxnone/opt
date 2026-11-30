-----

| Title     | OPT Compiler PGO                                  |
| --------- | ------------------------------------------------- |
| Created @ | `2026-11-30T10:08:57Z`                            |
| Updated @ | `2026-11-30T10:08:57Z`                            |
| Labels    | \`\`                                              |
| Edit @    | [here](https://github.com/junxnone/opt/issues/82) |

-----

# PGO 配置文件引导优化

**PGO（Profile-Guided Optimization，配置文件引导优化）**
先让程序在**代表性负载**下运行并记录实际执行情况（哪些分支常走、哪些函数常被调用），再让编译器**依据真实数据重新编译**。编译器不再靠静态猜测，而是知道热点在哪，从而做出更好的内联、代码布局和分支决策。典型收益在
5%–30%，对分支多、控制流复杂的程序（编译器、解释器、数据库）收益尤其明显。

## 工作流程

``` mermaid
flowchart LR
    A["1 插桩编译<br/>-fprofile-generate"] --> B["2 用代表性负载运行<br/>生成 .gcda / .profraw"]
    B --> C["3 使用数据重编译<br/>-fprofile-use"]
    C --> D["优化后的二进制"]
```

图中：

  - **第 1 步**：编译出带计数器的程序（插桩），运行时会记录分支方向、函数调用次数等；
  - **第 2 步**：用**有代表性的输入**运行，生成 profile 数据文件；
  - **第 3 步**：编译器读取 profile，在相同源码上重新编译，生成最终二进制。

## GCC 与 Clang 用法

``` bash
# GCC
g++ -O2 -fprofile-generate=./pgo main.cpp -o app_instr
./app_instr < workload1; ./app_instr < workload2     # 多次运行会累积
g++ -O2 -fprofile-use=./pgo -fprofile-correction main.cpp -o app

# Clang（需要合并 profile）
clang++ -O2 -fprofile-instr-generate main.cpp -o app_instr
LLVM_PROFILE_FILE=app-%p.profraw ./app_instr < workload
llvm-profdata merge -output=app.profdata app-*.profraw
clang++ -O2 -fprofile-instr-use=app.profdata main.cpp -o app
```

要点：

  - **源码在 profile 之后不能随意改动**，否则 profile 与代码不匹配（GCC 会给出
    `-Wcoverage-mismatch` 警告）；
  - 插桩版运行较慢（常见 1.5–3 倍），因此应选用**小而有代表性的负载**；
  - Intel ICX 也支持类似流程（`-fprofile-instr-generate`、`-fprofile-instr-use`）。

## PGO 做了哪些优化

| 优化              | 依据                                                                                     |
| --------------- | -------------------------------------------------------------------------------------- |
| **内联决策**        | 热调用点积极内联，冷调用点不内联，见《[内联](/0081_OPT_Compiler_Inline)》                                    |
| **基本块布局**       | 把热路径排成连续的"直线"，冷路径移到别处，提高指令缓存与取指效率                                                      |
| **分支预测提示**      | 已知分支倾向，使编译器把 likely 分支放在顺序执行路径，见《[likely 与 unlikely](/0121_OPT_Branch_LikelyUnlikely)》 |
| **寄存器分配**       | 优先保证热路径的寄存器使用                                                                          |
| **函数排序与热冷分区**   | 把热函数放在一起，减少 iTLB/I-Cache 缺失                                                            |
| **虚调用的投机去虚化**   | 若某虚函数调用几乎总是同一个目标，直接内联该目标并加保护检查                                                         |
| **向量化与循环展开的取舍** | 依据循环的实际迭代次数决定                                                                          |

表中两列：「优化」，「依据」。

## 注意事项

1.  **代表性**：profile 与线上负载不一致，可能**反而变慢**（把冷路径当热路径优化）。应覆盖典型场景；
2.  **构建复杂度**：多一步运行，需要在 CI 中自动化；
3.  **可复现性**：profile 文件应纳入版本管理或构建产物，保证构建可复现；
4.  **与调试**：不影响调试符号，但优化后的代码布局不同于源码顺序；
5.  **采样式替代方案**：**AutoFDO / SamplePGO** 使用 `perf`
    采样产生的数据（无需插桩，开销低，可从生产环境采集），再用工具转换给编译器；
6.  链接时优化与 PGO 配合效果更好，见《[LTO](/0083_OPT_Compiler_LTO)》。

## 如何验证收益

1.  用同一负载对比有/无 PGO
    的版本，**多次运行取中位数**，见《[方差与统计显著性](/0093_OPT_Bench_Statistics)》；
2.  用 perf 观察 `branch-misses`、`L1-icache-load-misses`、IPC 的变化，见《[PMU 与
    perf](https://junxnone.github.io/xwiki/#/0410_Hardware_PMUs_Perf)》；
3.  如果收益不明显，说明程序瓶颈不在分支/取指，应转向其他优化。

## 小结

  - PGO = **运行一次收集热度 → 用数据重编译**；
  - 主要收益：**内联、代码布局、分支决策、去虚化**；
  - 关键是**代表性负载**与**源码不变**；
  - 可用 **AutoFDO** 在生产环境低成本采样；
  - 与 LTO 结合收益更大。

## Reference

  - [GCC: Instrumentation
    Options](https://gcc.gnu.org/onlinedocs/gcc/Instrumentation-Options.html)
  - [Clang: Profile Guided
    Optimization](https://clang.llvm.org/docs/UsersManual.html#profile-guided-optimization)
