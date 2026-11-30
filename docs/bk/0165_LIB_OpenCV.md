-----

| Title     | LIB OpenCV                                         |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:43:44Z`                             |
| Updated @ | `2026-11-30T10:43:44Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/165) |

-----

# OpenCV 优化

**OpenCV** 是最常用的计算机视觉库，其核心图像处理函数（滤波、缩放、颜色转换、形态学等）**已经做了大量性能优化**：SIMD
内建函数、多线程、可选的 IPP/OpenCL
后端。使用得当，不需要自己手写优化；使用不当（数据拷贝、错误的数据类型、不匹配的线程配置）会浪费大量性能。本文概述
OpenCV 的**优化层次**与**使用层面的优化要点**。已有更详细的专题见 [CPU
Optimizations](https://junxnone.github.io/aiwiki/#/0438_OpenCV_CPUOpt)、[HAL](https://junxnone.github.io/aiwiki/#/0435_OpenCV_HAL)、[parallel\_for\_](https://junxnone.github.io/aiwiki/#/0437_OpenCV_ParallelFor)、[IPP](https://junxnone.github.io/aiwiki/#/0430_OpenCV_IPP)、[OpenCL/TAPI](https://junxnone.github.io/aiwiki/#/0436_OpenCV_TAPI)。

## OpenCV 的性能层次

``` mermaid
flowchart TB
    A["应用调用 cv::xxx(...)"] --> B{"选择后端"}
    B --> C["HAL / 硬件加速<br/>(IPP, Carotene, KleidiCV, 厂商 HAL)"]
    B --> D["通用 C++ 实现 + Universal Intrinsics<br/>(SSE/AVX2/AVX-512/NEON 的统一封装)"]
    B --> E["OpenCL (cv::UMat / TAPI) → GPU"]
    D --> F["多线程：cv::parallel_for_ (OpenMP/TBB/pthreads/GCD)"]
    C --> F
```

图中：

  - **同一个函数**可能走不同的实现：优先使用已启用的 **HAL**（如 Intel IPP 的优化版本）；否则用 OpenCV
    自带的、基于 **Universal Intrinsics** 的 SIMD 实现；传入 `UMat` 时可走
    **OpenCL**；
  - 外层再用 **`parallel_for_`** 多线程并行；
  - 运行时**按 CPU 能力派发**（`cv::getCPUFeaturesLine()`、`CPU_DISPATCH`）。

## 查看构建信息

``` python
import cv2
print(cv2.getBuildInformation())     # 看 Parallel framework、CPU 优化选项、IPP、OpenCL 是否启用
print(cv2.useOptimized(), cv2.getNumThreads(), cv2.ocl.haveOpenCL())
```

关注：

| 项                                        | 含义                                          |
| ---------------------------------------- | ------------------------------------------- |
| `CPU/HW features: Baseline / Dispatched` | 编译的 SIMD 级别（如 `SSE4_2 / AVX2 / AVX512_SKX`） |
| `Parallel framework`                     | 多线程后端（`TBB`、`OpenMP`、`pthreads`、`GCD`）      |
| `Intel IPP`                              | 是否启用 IPP 加速（见《[Intel IPP](/0038_LIB_IPP)》）  |
| `OpenCL`                                 | 是否可用 OpenCL                                 |
| 优化开关                                     | `cv2.setUseOptimized(True/False)`：用于对比优化效果  |

表中两列：「项」，「含义」。**pip 安装的 `opencv-python` 预编译包**通常启用了 SIMD 和 pthreads/部分
OpenMP，但不含 IPP/TBB/OpenCL 之外的某些优化，**从源码自行构建**可启用更多，见 [Debug
OpenCV](https://junxnone.github.io/aiwiki/#/0434_OpenCV_Debug)。

## 使用层面的优化要点

### 1\. 避免不必要的拷贝与转换

``` python
# 差：每步产生新数组、类型来回转换
img = cv2.imread(p)
f = img.astype(np.float32) / 255.0
g = cv2.GaussianBlur(f, (5,5), 1.0)
out = (g * 255).astype(np.uint8)

# 好：尽量在 uint8 上处理（SIMD 对 8 位吞吐最高），必要处才转换；使用 dst 参数复用输出缓冲区
out = np.empty_like(img)
cv2.GaussianBlur(img, (5,5), 1.0, dst=out)
```

  - **`uint8` 通常比 `float32` 快**（每个向量装的元素多 4 倍，带宽少 4
    倍），见《[紧凑数据类型](/0113_Mem_Layout_CompactTypes)》；
  - 使用 `dst=` 复用输出，避免反复分配，见《[避免热循环内分配](/0118_Mem_Allocator_HotLoop)》；
  - **ROI 与视图**（切片）不拷贝数据，但**非连续**的视图有的函数会内部拷贝，必要时
    `np.ascontiguousarray`。

### 2\. 内存布局与连续性

  - OpenCV `Mat` 是**行主序、通道交错（HWC，如 BGRBGR…）**；NumPy 数组需 `C-contiguous`
    才可零拷贝传入；
  - 深度学习前处理中 HWC→CHW
    转换的拷贝成本不容忽视，可融合成一次操作（`cv2.dnn.blobFromImage`），见《[AoS
    与 SoA](/0111_Mem_Layout_AoSSoA)》；
  - 图像宽度对齐到 Cache Line/向量宽度的倍数（`step`/stride）有利于性能。

### 3\. 选择合适的算法与参数

| 例子            | 说明                                                                                        |
| ------------- | ----------------------------------------------------------------------------------------- |
| **滤波核大小**     | 高斯模糊**可分离**（OpenCV 已用两次一维）；大核可考虑下采样后处理或 FFT/box 近似；`boxFilter`/`blur` 用**积分/滑动窗口**，与核大小无关 |
| **缩放插值**      | `INTER_NEAREST` 最快，`INTER_LINEAR` 常用，`INTER_AREA` 缩小时质量好且优化过，`INTER_CUBIC/LANCZOS` 较慢     |
| **颜色转换**      | `cvtColor` 有优化实现；避免多次来回转换                                                                 |
| **边界处理**      | `BORDER_*` 选项影响速度（`BORDER_REPLICATE`/`REFLECT_101` 对优化路径友好）                               |
| **降低分辨率**     | 检测类任务先下采样（金字塔）再处理，见 CV 基础                                                                 |
| **双边滤波等昂贵算子** | 复杂度高，注意尺寸与 sigma，必要时用近似（如 `cv2.ximgproc.fastBilateralSolverFilter`）                       |

表中两列：「例子」，「说明」。

### 4\. 多线程配置

``` python
cv2.setNumThreads(4)                 # 设置 OpenCV 内部线程数（0 表示关闭，-1 默认）
print(cv2.getNumThreads())
```

  - OpenCV 内部线程与**外部并行**（多进程/线程池/Python 多线程/PyTorch
    DataLoader）叠加时会**超额订阅**：外部并行度高时应设
    `cv2.setNumThreads(1)`，见《[超额订阅](/0151_PARA_Thread_Oversubscription)》；
  - 小图像多线程反而慢（同步开销），OpenCV 会根据数据量决定是否并行；
  - 线程后端（TBB/OpenMP/pthreads）与应用其他库一致更好，见《[oneTBB](/0166_LIB_OneAPI_oneTBB)》。

### 5\. 利用 IPP 与 OpenCL

  - **IPP**：Intel 平台上启用 `WITH_IPP=ON`，许多函数（滤波、几何变换、色彩转换）有更优的实现，见《[Intel
    IPP](/0038_LIB_IPP)》；
  - **OpenCL / `UMat`（T-API）**：`cv::UMat` 让函数透明地用 GPU
    执行，但**主机↔设备拷贝**有成本，只有**连续多步在 GPU
    上处理**才划算，见
    [TAPI](https://junxnone.github.io/aiwiki/#/0436_OpenCV_TAPI)、[OpenCL](https://junxnone.github.io/aiwiki/#/0432_OpenCV_OpenCL)。

### 6\. 视频与 I/O

  - `VideoCapture` 的解码常是瓶颈：使用**硬件解码后端**（`CAP_FFMPEG` 的
    `hw_acceleration`、`CAP_GSTREAMER` +
    VA-API/NVDEC），见硬件系列《[媒体引擎](https://junxnone.github.io/xwiki/#/0440_Hardware_GPU_MediaEngine)》；
  - 读取与处理用**流水线**重叠（线程/队列），见《[Pipeline](/0146_PARA_Patterns_Pipeline)》；
  - 避免逐帧 `imshow`/写盘成为瓶颈。

### 7\. G-API

对多步骤图像处理流水线，**G-API**（图执行 API）可以**融合算子、管理缓冲、并行流水**，见
[G-API](https://junxnone.github.io/aiwiki/#/0439_OpenCV_GAPI)。

## 剖析与验证

``` bash
perf record -g python app.py && perf report        # 看热点是否在 OpenCV 内核还是在 Python/拷贝
python -c "import cv2; cv2.setUseOptimized(False)"  # 关闭优化对比，评估优化是否生效
```

  - 用 `cv2.getTickCount()` 或 `time.perf_counter()`
    计时，**预热、多次取中位数**，见《[方差与统计显著性](/0093_OPT_Bench_Statistics)》；
  - OpenCV 自带性能测试（`opencv_perf_*`），见 [Performance
    Test](https://junxnone.github.io/aiwiki/#/0431_OpenCV_PerfTest)；
  - Python 端注意**循环逐像素访问极慢**，改用向量化（NumPy/OpenCV 函数），见 Python 性能优化相关文章。

## 小结

  - OpenCV 内部优化层次：**HAL/IPP → Universal Intrinsics SIMD →
    多线程（parallel\_for\_） → OpenCL**；
  - 使用层面：**用 `uint8`、复用输出、保持连续内存、选合适算法与参数、配置线程避免超额订阅、选对后端**；
  - 用 `getBuildInformation` 确认构建选项，用 profile 确认瓶颈；
  - 不要手写逐像素循环。

## Reference

  - [OpenCV: Performance and
    Optimization](https://docs.opencv.org/4.x/dc/d71/tutorial_py_optimization.html)
  - [OpenCV: CPU optimization / Universal
    Intrinsics](https://docs.opencv.org/4.x/d6/dd1/tutorial_univ_intrin.html)
