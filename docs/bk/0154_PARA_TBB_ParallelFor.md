-----

| Title     | PARA TBB ParallelFor                               |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:39:45Z`                             |
| Updated @ | `2026-11-30T10:39:45Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/154) |

-----

# parallel\_for 与 parallel\_reduce

**oneTBB（Threading Building Blocks）** 的 `parallel_for` 和
`parallel_reduce` 是**任务式并行循环**的核心模板。与 OpenMP 的 `parallel for` 不同，TBB
不是"把迭代静态分给线程"，而是**把迭代范围递归地切分成许多任务**，由**工作窃取调度器**动态分配给线程池，天然适应负载不均衡与嵌套并行。本文介绍它们的用法、**Range
与 Partitioner（粒度控制）**，以及典型实践。TBB 总览见《[oneTBB](/0166_LIB_OneAPI_oneTBB)》。

## parallel\_for

``` cpp
#include <oneapi/tbb.h>
#include <vector>

std::vector<float> a(n), b(n), c(n);

// 方式一：给 [first, last) 与一个函数（逐个下标调用）
tbb::parallel_for(size_t(0), n, [&](size_t i) { c[i] = a[i] + b[i]; });

// 方式二：blocked_range，body 处理一个子区间（更高效，便于向量化）
tbb::parallel_for(tbb::blocked_range<size_t>(0, n),
    [&](const tbb::blocked_range<size_t>& r) {
        for (size_t i = r.begin(); i != r.end(); ++i) c[i] = a[i] + b[i];   // 内层是普通循环，可自动向量化
    });
```

方式二把**一段连续区间**交给一次函数调用，内层循环能被编译器向量化，调度开销也被摊薄，是更推荐的写法。

## 工作机制

``` mermaid
flowchart TB
    R["blocked_range [0, n)"] --> S1["split → [0, n/2)  &  [n/2, n)"]
    S1 --> S2["继续 split …"]
    S2 --> L["区间足够小（≤ grainsize）→ 作为一个任务执行 body"]
    L --> W["工作窃取：空闲线程偷取尚未切分的大块"]
```

图中：

  - **Range（范围）** 被**递归二分**，直到区间小到**不能再分（由 grainsize/partitioner
    决定）**，每个叶子区间对应一个任务；
  - 线程从**自己的任务栈**取最小的块（缓存友好），空闲时从其他线程**偷最大的块**，天然均衡负载，见《[Work
    Stealing](/0157_PARA_TBB_WorkStealing)》。

## 粒度控制：Range 与 Partitioner

**粒度（grain size）** 太小：任务调度开销远大于计算；太大：并行度不足、负载不均。TBB 提供 **partitioner**
来控制：

| Partitioner                | 行为                                            | 适合                                     |
| -------------------------- | --------------------------------------------- | -------------------------------------- |
| **`auto_partitioner`**（默认） | **自适应**：先分成约（线程数 × 几）块，**仅在发生窃取（负载不均）时**才继续细分 | 绝大多数情形，**推荐默认**                        |
| **`simple_partitioner`**   | 严格按 `grainsize` 切分到底                          | 需要精确控制块大小时；必须自己设置合适的 grainsize         |
| **`static_partitioner`**   | 静态均分给线程，**无动态负载均衡**，调度开销最低                    | 迭代耗时均匀；类似 OpenMP `static`，缓存/NUMA 局部性好 |
| **`affinity_partitioner`** | **记住上次哪个线程处理了哪个块**，下次尽量分给同一线程                 | **多次重复遍历同一数据**（迭代算法），让数据留在各核缓存         |

表中三列：「Partitioner」，「行为」，「适合」。

``` cpp
tbb::parallel_for(tbb::blocked_range<size_t>(0, n, /*grainsize=*/1024), body, tbb::simple_partitioner());
tbb::static_partitioner sp;  tbb::parallel_for(range, body, sp);
tbb::affinity_partitioner ap;                       // 必须在多次调用间保持存活
for (int iter = 0; iter < 100; ++iter) tbb::parallel_for(range, body, ap);
```

经验：**grainsize 使每个任务耗时在约 10–100 μs 以上**，且任务总数 ≫ 线程数。使用
`auto_partitioner`
时不用手动调。多维区间：`blocked_range2d`、`blocked_range3d`，分块天然适配**缓存分块**，见《[Loop
Tiling](/0125_Loop_Tiling)》。

## parallel\_reduce

``` cpp
// 并行求和
double sum = tbb::parallel_reduce(
    tbb::blocked_range<size_t>(0, n),
    0.0,                                                    // identity（单位元）
    [&](const tbb::blocked_range<size_t>& r, double local) { // 对一个子区间累加，返回局部结果
        for (size_t i = r.begin(); i != r.end(); ++i) local += a[i];
        return local;
    },
    std::plus<double>());                                    // 合并两个局部结果
```

参数：

  - **identity**：运算的单位元（加法 0，乘法 1，`min` 取 `+∞`）；
  - **函数（real body）**：在一个子区间上归约，接收并返回局部累积值；
  - **reduction（合并函数）**：把两个局部结果合并，**必须满足结合律**。

递归切分与合并的树形结构，与《[Reduction](/0144_PARA_Patterns_Reduction)》的并行归约一致，Span 为
$O(\\log n)$。

### 浮点可复现性

`parallel_reduce` 的**切分与合并顺序取决于运行时调度**，不同运行之间浮点结果可能略有不同。需要**确定性结果**时用：

``` cpp
double sum = tbb::parallel_deterministic_reduce(range, 0.0, body, std::plus<double>());
```

`parallel_deterministic_reduce` 使用**固定的切分方式**（只取决于范围与
grainsize，与线程数无关），结果**可复现**（代价：不使用
`auto_partitioner` 的自适应，可能略慢）。见《[快速数学](/0136_OPT_Math_FastMath)》。

### 命令式风格（旧版 Body 类）

也可以写成带 `join` 的类（`operator()` 累加、`join(Body&)` 合并、拆分构造函数 `Body(Body&,
tbb::split)`），灵活但啰嗦；上面的函数式风格足够大多数情形。

## 其他相关算法

| 算法                          | 用途                                                      |
| --------------------------- | ------------------------------------------------------- |
| `parallel_invoke`           | 并行执行几个独立函数，见《[Fork-Join](/0147_PARA_Patterns_ForkJoin)》 |
| `parallel_scan`             | 并行前缀和，见《[Scan](/0145_PARA_Patterns_Scan)》               |
| `parallel_sort`             | 并行排序                                                    |
| `parallel_pipeline`         | 流水线，见《[Pipeline](/0146_PARA_Patterns_Pipeline)》         |
| `parallel_for_each`         | 对容器元素并行处理（输入迭代器，可动态添加任务）                                |
| `task_group` / `task_arena` | 更灵活的任务与并发度控制                                            |
| `tbb::flow::graph`          | 数据流图，见《[Flow Graph](/0155_PARA_TBB_FlowGraph)》          |

表中两列：「算法」，「用途」。

## 与 OpenMP 的对比

| 对比    | TBB                                                 | OpenMP                                                      |
| ----- | --------------------------------------------------- | ----------------------------------------------------------- |
| 并行单元  | **任务**，由工作窃取调度                                      | 线程团队 + 工作共享（`schedule`）                                     |
| 负载均衡  | **自动**（窃取 + auto\_partitioner）                      | 靠 `schedule`，见《[schedule 调度策略](/0152_PARA_OpenMP_Schedule)》 |
| 嵌套    | **组合性好**，不会线程膨胀，见《[嵌套并行](/0153_PARA_OpenMP_Nested)》 | 默认串行化内层，开启后线程数相乘                                            |
| 语言集成  | 纯 C++ 模板库（lambda）                                   | 编译器指令（`#pragma`），C/C++/Fortran                              |
| 线程数控制 | `tbb::global_control`、`task_arena`                  | 环境变量/API                                                    |
| 向量化   | 自己的 body 内由编译器向量化，或配合 `#pragma omp simd`            | `parallel for simd`                                         |
| 适合    | 不规则/递归/嵌套、复杂 C++ 并行结构                               | 规则循环、HPC 代码、卸载到 GPU                                         |

表中三列：「对比」，「TBB」，「OpenMP」。

## 使用注意

1.  **Body 必须是线程安全的**：不同任务并发执行，不能写共享数据（除非同步/归约）；lambda 捕获 `[&]` 时小心共享变量；
2.  **不要在 body
    中做阻塞等待**（等待其他任务的结果），可能阻塞工作线程，见《[线程池](/0150_PARA_Thread_ThreadPool)》；
3.  **Range 要能切分**：自定义 Range 需实现 `empty()`、`is_divisible()`、拆分构造函数；
4.  **异常**：body 内异常会传播到调用 `parallel_for` 的线程；
5.  **线程数**：默认使用全部可用逻辑核，与其他库叠加要用 `global_control`
    限制，见《[超额订阅](/0151_PARA_Thread_Oversubscription)》；
6.  **伪共享**：不同任务写相邻元素的边界处可能共享 Cache Line，见《[Memory
    Cacheline](/0036_Mem_CacheLine)》；
7.  **NUMA**：用 `static_partitioner`/`affinity_partitioner` 与 first-touch
    对齐，见《[NUMA](/0072_Mem_NUMA)》。

## 小结

  - `parallel_for/parallel_reduce` 把迭代范围**递归切分成任务**，用**工作窃取**调度，自动均衡；
  - **blocked\_range + 内层循环**写法更高效；**partitioner** 控制粒度（默认 `auto`，均匀用
    `static`，重复遍历用 `affinity`）；
  - `parallel_reduce` 需提供**单位元与结合的合并**，需确定性时用
    `parallel_deterministic_reduce`；
  - 对不规则、嵌套、组合场景比 OpenMP 更灵活。

## Reference

  - [oneTBB 文档](https://oneapi-src.github.io/oneTBB/)
  - [oneTBB GitHub](https://github.com/oneapi-src/oneTBB)
