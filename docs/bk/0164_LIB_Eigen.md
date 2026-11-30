-----

| Title     | LIB Eigen                                          |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:43:41Z`                             |
| Updated @ | `2026-11-30T10:43:41Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/164) |

-----

# Eigen

**Eigen** 是一个**纯头文件（header-only）的 C++
线性代数模板库**：向量、矩阵、数组、分解、求解器、几何变换。它的特色是**表达式模板（Expression
Templates）**：写成自然的数学表达式 `D = A * B +
C`，编译期被转换成**融合的、无临时对象的循环**，并**自动向量化**（SSE/AVX/AVX-512/NEON）。使用方便、无需链接，被
ROS、TensorFlow、PCL、Ceres、OpenCV 等广泛使用。BLAS
库见《[OpenBLAS](/0163_LIB_OpenBLAS)》，数学库总览见《[性能库](/0044_LIB)》。

## 基本使用

``` cpp
#include <Eigen/Dense>
using namespace Eigen;

MatrixXf A = MatrixXf::Random(1000, 1000);     // 动态大小，float
VectorXf x = VectorXf::Random(1000);
Matrix4d T = Matrix4d::Identity();             // 固定大小 4x4 double

VectorXf y = A * x + 2.0f * x;                 // 表达式：一次遍历，无中间临时
MatrixXf C = A.transpose() * A;                // 矩阵乘
VectorXf s = A.colPivHouseholderQr().solve(x); // 线性方程组求解
```

编译：`g++ -O3 -march=native -I /path/to/eigen
main.cpp`（**务必开优化和目标指令集**，Debug 模式下极慢）。

## 表达式模板与惰性求值

``` mermaid
flowchart LR
    A["a + b * c"] --> E["构造表达式树<br/>(CwiseBinaryOp&lt;...&gt; 类型，不计算)"] --> F["赋值给 D 时才求值<br/>融合成一个循环：d[i] = a[i] + b[i]*c[i]"]
```

图中：`a + b * c`
不会立即产生中间结果，而是生成一个**表示该计算的类型**；赋值时一次性展开成**单个循环**，**没有临时数组**，访存只有一遍，也便于向量化，对应《[循环合并](/0063_Loop_Fusion)》的效果。

### 陷阱：别名与 `auto`

``` cpp
auto e = A * B;          // e 是表达式对象，不是矩阵！保存了对 A、B 的引用；A 或 B 失效/改变后结果错误
MatrixXf C = A * B;      // 正确：立即求值
A = A * B;               // 矩阵乘默认认为有别名，会先计算到临时再赋值（正确但多一次拷贝）
A.noalias() = A1 * B;    // 确定无别名时，避免临时，写法 noalias()
```

规则：**对 `auto` 谨慎**；矩阵乘的左右侧若含目标矩阵，Eigen 默认创建临时；明确无别名时用 `.noalias()` 提速。

## 性能要点

### 1\. 固定大小 vs 动态大小

| 类型                                                      | 说明                                   |
| ------------------------------------------------------- | ------------------------------------ |
| `Matrix3f`/`Vector4d` 等**固定大小**（编译期已知，一般 ≤ 16 个元素量级最合适） | 栈上分配、完全展开、**无动态分配**，小矩阵极快（计算机图形、机器人） |
| `MatrixXf`/`VectorXd` **动态大小**                          | 堆分配，用于大矩阵；循环不展开但内部有分块                |

表中两列：「类型」，「说明」。**大的固定大小矩阵**会撑爆栈和编译时间，应改用动态大小。

### 2\. 内存布局与对齐

  - **默认列主序**（column-major，与 Fortran/BLAS
    一致）；`Matrix<float,-1,-1,RowMajor>`
    切换为行主序。**遍历顺序要与布局匹配**：列主序下应按列访问，见《[Loop
    Interchange](/0124_Loop_Interchange)》；
  - **向量化对齐**：固定大小的向量化类型（如 `Vector4f`、`Matrix4f`、`Vector2d`）要求 16/32
    字节对齐。作为类成员或放进 `std::vector` 时需要
    `EIGEN_MAKE_ALIGNED_OPERATOR_NEW` 或
    `Eigen::aligned_allocator`（**C++17 起 `new` 已支持对齐，多数情况自动解决**）；
  - 动态大小矩阵的数据由 Eigen 自动对齐分配。

### 3\. 编译选项

``` bash
g++ -O3 -march=native -DNDEBUG main.cpp       # -DNDEBUG 关闭 Eigen 的断言（越界检查），显著影响速度
# 可选宏：EIGEN_NO_DEBUG、EIGEN_USE_BLAS / EIGEN_USE_MKL_ALL（把大矩阵乘转交给 BLAS/MKL）
# -fopenmp：开启 Eigen 内置的 OpenMP 并行（用于大矩阵乘），线程数由 OMP_NUM_THREADS 或 Eigen::setNbThreads 控制
```

要点：

  - 没有 `-O2/-O3` 与 `-DNDEBUG`，Eigen **可能慢几十倍**（模板展开与内联依赖优化）；
  - 大矩阵乘法 Eigen 自带分块与向量化内核，一般**弱于 MKL/OpenBLAS**；可以通过
    `EIGEN_USE_MKL_ALL` 或 `EIGEN_USE_BLAS` 让 Eigen 把 **GEMM、分解**转给高度优化的
    BLAS/LAPACK，保留 Eigen 的接口。

### 4\. 避免临时与动态分配

``` cpp
// 循环里每次构造 VectorXf 会堆分配，见《避免热循环内分配》
for (...) { VectorXf tmp = A * x; ... }
// 预分配并复用：
VectorXf tmp(n);
for (...) { tmp.noalias() = A * x; ... }
```

使用 `.noalias()`、`Ref<>`、`Map<>`（把已有内存当作 Eigen 矩阵，**零拷贝**）减少拷贝：

``` cpp
Map<MatrixXf> M(ptr, rows, cols);              // 包装外部数组（如 NumPy/OpenCV 的缓冲区）
```

见《[避免热循环内分配](/0118_Mem_Allocator_HotLoop)》。

### 5\. 分解与求解器选择

| 问题          | 选择                                                                                    | 说明                |
| ----------- | ------------------------------------------------------------------------------------- | ----------------- |
| 一般方阵 $Ax=b$ | `PartialPivLU`                                                                        | 快，足够稳定            |
| 病态/需要更稳     | `ColPivHouseholderQR`、`FullPivLU`                                                     | 更稳健但更慢            |
| 对称正定        | **`LLT`（Cholesky）/`LDLT`**                                                            | **最快**            |
| 最小二乘        | `HouseholderQR`（快）、`CompleteOrthogonalDecomposition`、**`BDCSVD`/`JacobiSVD`**（最稳健，最慢） | 精度与速度权衡           |
| 特征值         | `SelfAdjointEigenSolver`（对称）、`EigenSolver`                                            |                   |
| 稀疏系统        | `Eigen::SparseMatrix` + `SimplicialLDLT`、`SparseLU`、`ConjugateGradient`、`BiCGSTAB`    | 稀疏模块，大型 FEM/图优化常用 |

表中三列：「问题」，「选择」，「说明」。

## 与其他库的选择

| 场景                             | 建议                                                                                    |
| ------------------------------ | ------------------------------------------------------------------------------------- |
| 小矩阵（≤ 4×4\~16×16）、几何运算、嵌入式、机器人 | **Eigen**（固定大小展开极快，无依赖）                                                               |
| 大矩阵稠密乘/分解，追求极限性能               | **BLAS/LAPACK（MKL/OpenBLAS）** 或 `EIGEN_USE_MKL_ALL`，见《[OpenBLAS](/0163_LIB_OpenBLAS)》 |
| 需要自然的 C++ 数学表达式                | Eigen                                                                                 |
| 需要统一的 SIMD 编程                  | 见《[std::simd](/0168_LIB_stdsimd)》《[xsimd](/0169_LIB_xsimd)》                           |
| 深度学习算子                         | oneDNN、框架自带                                                                           |
| GPU                            | cuBLAS/cuSOLVER；Eigen 的 CUDA 支持有限                                                     |

表中两列：「场景」，「建议」。

## 小结

  - Eigen = **header-only C++ 线性代数库**，**表达式模板**融合运算、自动向量化；
  - 性能关键：**`-O3 -march=native
    -DNDEBUG`、固定/动态大小选择、列主序遍历、`noalias`、避免临时与动态分配、用
    `Map` 零拷贝**；
  - 小矩阵强，大矩阵可用 **MKL/BLAS 后端**；
  - 小心 **`auto` 与表达式生命周期**。

## Reference

  - [Eigen 官网](https://eigen.tuxfamily.org/)
  - [Eigen: Lazy Evaluation and
    Aliasing](https://eigen.tuxfamily.org/dox/TopicLazyEvaluation.html)
