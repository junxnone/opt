-----

| Title     | PARA OpenMP Nested                                 |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:39:42Z`                             |
| Updated @ | `2026-11-30T10:39:42Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/153) |

-----

# 嵌套并行

**嵌套并行（Nested Parallelism）** 指**在一个并行区域内部再开启另一个并行区域**：比如外层 `parallel
for` 的每次迭代里调用了一个内部也用
OpenMP/并行库的函数。这种情况在**组合多个库**或**层次化算法**中很常见。如果处理不当，会造成**线程数爆炸（超额订阅）**，也可能**根本没有并行**（运行时默认串行化内层）。本文说明
OpenMP
对嵌套并行的处理、风险与替代方案。线程数问题见《[超额订阅](/0151_PARA_Thread_Oversubscription)》。

## 例子

``` cpp
void inner(float* a, int n) {
    #pragma omp parallel for           // 内层并行
    for (int j = 0; j < n; ++j) a[j] *= 2;
}

void outer(float** m, int rows, int n) {
    #pragma omp parallel for           // 外层并行
    for (int i = 0; i < rows; ++i) inner(m[i], n);     // 嵌套：外层每个线程再进入一个并行区域
}
```

``` mermaid
flowchart TB
    O["外层 parallel：T0 个线程"] --> I0["线程 0：内层 parallel（可能再开 T1 个线程）"]
    O --> I1["线程 1：内层 parallel"]
    O --> I2["线程 2：内层 parallel"]
```

图中：外层有 $T\_0$ 个线程，每个线程遇到内层 `parallel` 时，若允许嵌套，会**再创建 $T\_1$
个线程**，总活跃线程数可达 $T\_0 \\times T\_1$。

## OpenMP 的默认行为

  - OpenMP 默认**不启用嵌套并行**（`OMP_MAX_ACTIVE_LEVELS=1` 或
    `OMP_NESTED=false`）：内层的 `parallel` 区域**只由遇到它的那一个线程执行（团队大小为
    1）**，等于**内层被串行化**；
  - 启用：

<!-- end list -->

``` bash
export OMP_MAX_ACTIVE_LEVELS=2        # 允许 2 层活跃并行（OpenMP 5.0 起推荐）
export OMP_NUM_THREADS=4,4            # 各层线程数：外层 4，内层 4 → 最多 16 个线程
export OMP_NESTED=true                # 旧式（已弃用）
```

``` cpp
omp_set_max_active_levels(2);
#pragma omp parallel for num_threads(4)
for (...) {
    #pragma omp parallel for num_threads(2)    // 内层 2 个线程
    for (...) {...}
}
```

`OMP_NUM_THREADS` 可以给出**逗号分隔的列表**，对应各嵌套层的线程数。

## 嵌套并行的风险

| 风险                | 说明                                                                                                       |
| ----------------- | -------------------------------------------------------------------------------------------------------- |
| **线程数爆炸**         | $T\_0\\times T\_1\\times\\cdots$ 个线程挤在有限核上，造成**超额订阅**，性能下降，见《[超额订阅](/0151_PARA_Thread_Oversubscription)》 |
| **内层被串行化**        | 默认不嵌套时，内层并行代码**没有加速**，程序员却以为并行了                                                                          |
| **创建开销**          | 每次外层迭代都创建内层线程团队（运行时可能缓存线程，但仍有开销）                                                                         |
| **负载不均**          | 内层线程数与工作量不匹配                                                                                             |
| **缓存/NUMA 局部性破坏** | 线程迁移、绑核混乱，见《[OpenMP 绑核](/0027_PARA_OpenMP_BindCore)》                                                     |
| **与库叠加**          | 外层 OpenMP 调用 MKL/OpenBLAS 的多线程函数，库内部也开线程，见下                                                              |

表中两列：「风险」，「说明」。

## 何时嵌套是合理的

1.  **外层并行度不够**：外层迭代只有 2–4 个（核数更多），内层有大量并行度——需要两层一起才能占满核；此时让**外层线程数 ×
    内层线程数 ≈ 核数**；
2.  **多层 NUMA/硬件层次**：外层按 NUMA 节点划分，内层在节点内的核上并行（配合 `OMP_PLACES` 与
    `OMP_PROC_BIND=spread,close`）；
3.  **不规则工作**：外层任务内部有可并行的大块。

此时要**明确规划各层线程数与绑核**：

``` bash
export OMP_PLACES=cores
export OMP_PROC_BIND=spread,close          # 外层线程分散到各插槽，内层线程靠近外层线程所在核
export OMP_NUM_THREADS=2,16                # 2 个外层线程（每插槽 1 个），每个再用 16 个内层线程
```

## 更好的替代方案

| 方案                           | 说明                                                                                                                     |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| **`collapse(n)` 合并循环**       | 把两层嵌套的迭代空间合并成一个并行循环，一层并行就能提供足够的并行度：`#pragma omp parallel for collapse(2)`                                              |
| **只并行化一层**                   | 选择**迭代数多、粒度合适**的那层并行（通常外层，以降低同步次数），内层保持串行/向量化，见《[SIMD](/0013_PARA_SIMD)》                                               |
| **用 SIMD 做内层**               | `#pragma omp parallel for` + 内层 `#pragma omp simd`，线程级 + 向量级两层并行，没有线程膨胀                                                |
| **任务（task）**                 | 用 `#pragma omp task`/`taskloop` 表达嵌套，所有任务由**同一个线程池**调度，不会线程数爆炸，见《[OpenMP Task](/0019_PARA_OpenMP_Task)》                |
| **使用任务式运行时（TBB）**            | TBB 的嵌套 `parallel_for` 共享同一个线程池与工作窃取调度，**嵌套是安全且高效的**，见《[parallel\_for 与 parallel\_reduce](/0154_PARA_TBB_ParallelFor)》 |
| **`teams`/`distribute`（卸载）** | GPU 上的两级并行，见《[OpenMP Offload](/0024_PARA_OpenMP_Offload)》                                                              |

表中两列：「方案」，「说明」。其中 **TBB/任务**提供**组合性（composability）**：并行库嵌套不会导致线程数膨胀。

### collapse 示例

``` cpp
// 嵌套两层各自并行 → 容易超额订阅
// 合并成一层：迭代数 rows*cols，足够分配
#pragma omp parallel for collapse(2)
for (int i = 0; i < rows; ++i)
    for (int j = 0; j < cols; ++j) work(i, j);
```

`collapse` 要求两层循环**完美嵌套**（循环之间没有其他语句）、迭代空间是矩形。

## 与外部库的嵌套

  - **OpenMP 外层 + MKL**：MKL 默认也会使用 OpenMP 线程；在外层并行区域里调用 MKL，MKL
    检测到已在并行区域内（`MKL_DYNAMIC=true`
    默认）会**自动使用单线程**，避免嵌套，但行为依赖版本与线程层；也可以设置
    `MKL_NUM_THREADS=1` 或使用
    `mkl_set_num_threads_local`，见《[MKL](/0041_LIB_OneAPI_IntelMKL)》；
  - **OpenMP + TBB**：两个运行时各有线程池，容易叠加；使用 oneTBB 的 `global_control` 与
    OpenMP 的 `OMP_NUM_THREADS` **共同限制**；
  - **Python**：多进程（`multiprocessing`）+ NumPy/MKL 的多线程，常见的超额订阅来源，需要限制线程数。

## 如何检查

``` bash
OMP_DISPLAY_ENV=true ./app         # 打印运行时环境（含 max-active-levels、线程数）
OMP_DISPLAY_AFFINITY=true ./app    # 打印每个线程的绑核
export OMP_MAX_ACTIVE_LEVELS=1; ...# 对比关闭/开启嵌套的性能
```

并用 `top -H`、`pidstat -w`、VTune Threading 看线程总数与等待/自旋时间，见《[vmstat mpstat
pidstat](/0097_Tools_Linux_Vmstat)》《[Vtune
Threading](/0065_Tools_Vtune_AT_Threading)》。

## 小结

  - 嵌套并行 = **并行区域内再开并行区域**；OpenMP 默认**串行化内层**，开启后线程数相乘，易**超额订阅**；
  - 合理场景：外层并行度不足、NUMA 分层；需要规划**各层线程数与绑核**；
  - 优先用 **`collapse`、只并行一层、SIMD 作内层、task / TBB**（组合性好）；
  - 与库（MKL、TBB）叠加时统一限制线程数。

## Reference

  - [OpenMP Specification: Nested parallelism /
    max-active-levels](https://www.openmp.org/specifications/)
