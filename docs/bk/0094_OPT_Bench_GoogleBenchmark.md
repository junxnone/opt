-----

| Title     | OPT Bench GoogleBenchmark                         |
| --------- | ------------------------------------------------- |
| Created @ | `2026-11-30T10:09:47Z`                            |
| Updated @ | `2026-11-30T10:09:47Z`                            |
| Labels    | \`\`                                              |
| Edit @    | [here](https://github.com/junxnone/opt/issues/94) |

-----

# Google Benchmark

**Google Benchmark** 是 C++ 的微基准测试库，帮你**自动决定迭代次数、预热、重复多次并输出统计结果**，避免手写
`chrono` 循环常见的错误。它适合测量**函数或小代码片段**的性能，并可以纳入 CI
做回归检测。使用时仍要注意避免被编译器优化掉，见《[Microbenchmark
陷阱](/0095_OPT_Bench_Pitfalls)》。

## 安装与最小例子

``` bash
# CMake 方式
git clone https://github.com/google/benchmark.git
cmake -S benchmark -B build -DCMAKE_BUILD_TYPE=Release -DBENCHMARK_DOWNLOAD_DEPENDENCIES=ON
cmake --build build && sudo cmake --install build
```

``` cpp
#include <benchmark/benchmark.h>
#include <vector>
#include <numeric>

static void BM_Sum(benchmark::State& state) {
    std::vector<int> v(state.range(0), 1);
    for (auto _ : state) {                       // 框架决定循环次数
        int s = std::accumulate(v.begin(), v.end(), 0);
        benchmark::DoNotOptimize(s);              // 防止结果被优化掉
    }
    state.SetItemsProcessed(state.iterations() * state.range(0));
    state.SetBytesProcessed(state.iterations() * state.range(0) * sizeof(int));
}
BENCHMARK(BM_Sum)->Range(1 << 10, 1 << 20);       // 输入规模 1K .. 1M
BENCHMARK_MAIN();
```

``` bash
g++ -O2 -std=c++17 bm.cpp -lbenchmark -lpthread -o bm && ./bm
```

输出示例：

    Benchmark          Time      CPU   Iterations  items_per_second
    BM_Sum/1024      230 ns    230 ns      3000000       4.4G/s
    BM_Sum/1048576   190 us    190 us         3600       5.5G/s

输出各列：`Time` 是每次迭代的墙上时间，`CPU` 是 CPU 时间，`Iterations`
是框架自动选取的迭代次数（保证总时间足够长以降低计时误差），`items_per_second`
是用 `SetItemsProcessed` 设置的吞吐。

## 关键 API

| API                                                       | 作用                             |
| --------------------------------------------------------- | ------------------------------ |
| `for (auto _ : state)`                                    | 被测循环，框架自动调整迭代次数                |
| `benchmark::DoNotOptimize(x)`                             | 告诉编译器 `x` 被"使用"，**阻止被消除**      |
| `benchmark::ClobberMemory()`                              | 强制编译器认为内存被修改，防止写操作被优化掉         |
| `state.range(i)` / `->Arg()` / `->Range()` / `->Args()`   | 参数化输入规模                        |
| `->RangeMultiplier(2)`                                    | 指定范围乘数                         |
| `->Complexity()` + `SetComplexityN`                       | 拟合时间复杂度 $O(N)$、$O(N\\log N)$ 等 |
| `state.PauseTiming()/ResumeTiming()`                      | 排除准备代码（开销较大，慎用）                |
| `->Repetitions(n)` + `--benchmark_report_aggregates_only` | 重复 n 次并输出均值、中位数、标准差、变异系数       |
| `->UseRealTime()` / `->MeasureProcessCPUTime()`           | 多线程或等待场景选择计时方式                 |
| `->Threads(n)` / `->ThreadRange()`                        | 多线程基准                          |
| `SetItemsProcessed` / `SetBytesProcessed`                 | 报告吞吐                           |
| `state.counters["name"]`                                  | 自定义指标                          |

表中两列：「API」，「作用」。

## 统计输出

``` bash
./bm --benchmark_repetitions=20 --benchmark_report_aggregates_only=true
# 输出 mean / median / stddev / cv
./bm --benchmark_filter=BM_Sum/1024         # 只运行匹配的
./bm --benchmark_format=json --benchmark_out=result.json
```

重复多次并看**中位数与 CV**，见《[方差与统计显著性](/0093_OPT_Bench_Statistics)》。

## 比较两次结果

Google Benchmark 附带 `compare.py`（在 `tools/` 目录）：

``` bash
python3 tools/compare.py benchmarks old.json new.json
```

它会输出每个基准的**相对变化**，并可以使用 **Mann–Whitney U 检验**给出 p 值，帮助判断变化是否显著。适合纳入 CI
做性能回归检测，见《[基线](/0084_OPT_Method_Baseline)》。

## 使用注意

1.  **用 Release
    构建**，和生产用相同的优化选项（`-O2`、`-march`），见《[编译优化选项](/0080_OPT_Compiler_Flags)》；
2.  关闭 CPU 频率调节波动：`sudo cpupower frequency-set -g
    performance`，库启动时若检测到调节器不是 performance 会提示警告；
3.  **避免被优化掉**：用 `DoNotOptimize` 保护结果，用 `ClobberMemory` 保护写；
4.  **不要在循环内做准备工作**（构造数据放循环外），`PauseTiming` 自身有约几十到几百纳秒开销，不适合纳秒级基准；
5.  **绑核**：`taskset -c 2 ./bm`，减少迁移；
6.  微基准的结果反映的是**热缓存、理想条件**下的数据，不等同于真实应用性能；
7.  多线程基准用 `->Threads()`，并注意 `UseRealTime()`。

## 与其他工具的对比

| 工具                                                               | 特点                        |
| ---------------------------------------------------------------- | ------------------------- |
| **Google Benchmark**                                             | C++，自动迭代、统计、JSON 输出，业界最常用 |
| **Catch2 BENCHMARK**                                             | 与测试框架集成，自带统计分析            |
| **nanobench**                                                    | 单头文件，输出精简                 |
| **criterion**（Rust）/ **JMH**（Java）/ **pytest-benchmark**（Python） | 其他语言的对应工具                 |
| Quick C++ Benchmark（网页）                                          | 在线对比，适合快速试验               |

表中两列：「工具」，「特点」。

## 小结

  - Google Benchmark 自动处理**迭代次数、预热、重复与统计**；
  - 用 **`DoNotOptimize`/`ClobberMemory`** 防止被优化，用 `Range` 参数化规模，用
    `compare.py` 对比；
  - Release 构建、性能调节器、绑核、重复多次看中位数；
  - 结果是微基准，结合真实负载验证。

## Reference

  - [google/benchmark](https://github.com/google/benchmark)
  - [Google Benchmark User
    Guide](https://github.com/google/benchmark/blob/main/docs/user_guide.md)
