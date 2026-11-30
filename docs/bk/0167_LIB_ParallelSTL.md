-----

| Title     | LIB ParallelSTL                                    |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:43:50Z`                             |
| Updated @ | `2026-11-30T10:43:50Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/167) |

-----

# C++17 并行 STL

**C++17 并行算法（Parallel STL）**
给标准库里的大多数算法（`std::for_each`、`std::transform`、`std::reduce`、`std::sort`、`std::find`
等）增加了**执行策略（execution policy）** 参数，只需在调用里加一个
`std::execution::par`，**同一份代码就能并行执行**，无需手写线程。它让常见数据并行任务**用最少的代码获得多核加速**，也是学习并行的最低门槛入口。线程底层见《[std::thread](/0148_PARA_Thread_StdThread)》，TBB
见《[oneTBB](/0166_LIB_OneAPI_oneTBB)》。

## 执行策略

``` cpp
#include <algorithm>
#include <execution>
#include <numeric>
#include <vector>

std::vector<float> v(10'000'000), w(10'000'000);

std::transform(std::execution::par, v.begin(), v.end(), w.begin(), [](float x){ return x * 2.f; });
std::sort(std::execution::par_unseq, v.begin(), v.end());
float s = std::reduce(std::execution::par, v.begin(), v.end(), 0.0f);
```

| 策略                             | 含义                | 对 lambda 的要求                                 |
| ------------------------------ | ----------------- | -------------------------------------------- |
| `std::execution::seq`          | 串行（与不带策略相同）       | 无                                            |
| `std::execution::par`          | **多线程并行**         | 不同元素的调用**可以同时在不同线程上执行**，需避免数据竞争；**允许**使用互斥锁  |
| `std::execution::unseq`（C++20） | **向量化**（单线程 SIMD） | 同一线程内多个元素的调用可能**交错/向量化**；**不能使用锁**，不能有会阻塞的操作 |
| `std::execution::par_unseq`    | **并行 + 向量化**      | 同时满足上述两个约束，**不允许加锁**、不能分配内存等"向量化不安全"操作       |

表中三列：「策略」，「含义」，「对 lambda 的要求」。

## 常见算法

| 算法                                                                          | 说明                                                                                                   |
| --------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `transform`、`for_each`、`fill`、`copy`、`replace`、`generate`                   | **Map** 类，见《[Map](/0143_PARA_Patterns_Map)》                                                          |
| `reduce`、`transform_reduce`                                                 | **归约**（要求运算满足**结合律与交换律**，允许乱序）；`accumulate` **没有**并行版本，见《[Reduction](/0144_PARA_Patterns_Reduction)》 |
| `inclusive_scan`、`exclusive_scan`、`transform_*_scan`                        | **前缀和**，见《[Scan](/0145_PARA_Patterns_Scan)》                                                          |
| `sort`、`stable_sort`、`partial_sort`、`nth_element`、`merge`                   | 并行排序/合并                                                                                              |
| `find`、`find_if`、`any_of`、`all_of`、`count`、`min_element`、`equal`、`mismatch` | 并行搜索与判断                                                                                              |
| `partition`、`remove_if`、`unique`                                            | 并行重排（内部多用 scan，见流压缩）                                                                                 |

表中两列：「算法」，「说明」。

## 需要遵守的规则

1.  **元素访问函数不能引发数据竞争**：并行策略下，lambda 被不同线程**并发调用**。写共享变量要用原子/归约；
    ``` cpp
    int cnt = 0;
    std::for_each(std::execution::par, v.begin(), v.end(), [&](int x){ if (x>0) ++cnt; });   // 数据竞争！UB
    ```
    应改用 `std::count_if`、`transform_reduce`，或 `std::atomic<int>`（慢）；
2.  **异常**：并行算法中元素函数抛出异常会导致 `std::terminate`（标准规定）；
3.  **迭代器要求**：并行版本要求至少是**前向迭代器**（`std::list` 可用但性能差），**随机访问迭代器**最佳；
4.  **`par_unseq` 的限制**：函数内不能使用
    `std::mutex`、`new`/`delete`（可能阻塞/分配）等"向量化不安全"的操作，否则是
    UB；
5.  **`reduce`
    的运算要满足结合律与交换律**，浮点加法不严格满足，**结果可能每次运行略有不同**，见《[快速数学](/0136_OPT_Math_FastMath)》；
6.  **算法行为**：`std::sort` 并行版本的比较函数要求与串行一致。

## 编译与链接

并行算法在标准库中的实现常**依赖 oneTBB**：

``` bash
# GCC (libstdc++)：需要 TBB 头文件与库，链接 -ltbb
g++ -O3 -std=c++17 main.cpp -ltbb
# 没有安装 TBB 时，<execution> 可能编译失败，或运行时退化为串行
# Clang/libc++：并行算法支持较新（需要启用 -fexperimental-library 或较新版本的 libc++），以具体版本为准
# MSVC：自带实现（基于 Windows 线程池）
# Intel oneDPL：提供功能更全的并行 STL（oneapi::dpl::execution::par_unseq，含 SYCL 设备策略），见《oneDPL》
```

底层线程由 TBB 提供，所以线程数、`tbb::global_control`
等同样生效，见《[oneTBB](/0166_LIB_OneAPI_oneTBB)》《[超额订阅](/0151_PARA_Thread_Oversubscription)》。oneDPL
见《[oneDPL](/0043_LIB_OneAPI_oneDPL)》。

## 性能：什么时候真的更快

| 因素          | 说明                                                                                                                                                                 |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **数据量要足够大** | 并行有启动/调度/同步开销；小数组（几千元素）并行反而更慢，常见盈亏点在 $10^4$–$10^5$ 个元素量级（取决于每元素计算量）                                                                                                |
| **每元素计算量**  | 计算简单（`a[i]+b[i]`）时受**内存带宽**限制，线程数增加到一定程度就不再提速，见《[Roofline 分析](/0107_Tools_Advisor_Roofline)》；计算重的（超越函数）扩展性好                                                        |
| **算法本身并行度** | 排序/扫描有额外工作，并行加速一般低于线性                                                                                                                                              |
| **迭代器类型**   | 随机访问最佳；链表遍历几乎无法并行                                                                                                                                                  |
| **内存分配**    | 并行 `sort` 等可能内部分配临时内存                                                                                                                                              |
| **NUMA/绑核** | 标准接口无法控制，NUMA 机器上扩展性有限，见《[NUMA](/0072_Mem_NUMA)》                                                                                                                   |
| **可复现性/调度** | 无法选择调度策略、粒度（对比 OpenMP `schedule`、TBB `partitioner`，见《[schedule 调度策略](/0152_PARA_OpenMP_Schedule)》《[parallel\_for 与 parallel\_reduce](/0154_PARA_TBB_ParallelFor)》） |

表中两列：「因素」，「说明」。

**测量**：始终与串行版本对比，在目标数据规模与线程数下实测，见《[基线](/0084_OPT_Method_Baseline)》《[Scalability](/0079_OPT_Method_Scalability)》。

## 何时选择

| 场景                       | 建议                                                            |
| ------------------------ | ------------------------------------------------------------- |
| 快速让现有 STL 代码多核加速、改动最小    | 并行 STL（`par`）                                                 |
| 需要细粒度控制（调度、粒度、绑核、嵌套、任务图） | TBB / OpenMP                                                  |
| 需要 GPU/加速器               | oneDPL（SYCL 策略）、`std::par` 的 NVIDIA `nvc++ -stdpar`（可卸载到 GPU） |
| 追求极致性能                   | 手写/库内核 + SIMD                                                 |

表中两列：「场景」，「建议」。

## 小结

  - C++17 并行算法通过**执行策略**（`seq/par/unseq/par_unseq`）让标准算法并行，代码改动极小；
  - 约束：**无数据竞争、`par_unseq` 不能加锁/阻塞、异常会终止、`reduce` 需结合/交换**；
  - 依赖后端（常为 **oneTBB**）；数据量要足够大才有收益；
  - 控制力有限，复杂场景用 TBB/OpenMP。

## Reference

  - [C++ reference: Execution
    policies](https://en.cppreference.com/w/cpp/algorithm/execution_policy_tag_t)
  - [oneDPL](https://github.com/oneapi-src/oneDPL)
