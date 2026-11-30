-----

| Title     | Mem NonTemporal                                    |
| --------- | -------------------------------------------------- |
| Created @ | `2026-11-30T10:20:43Z`                             |
| Updated @ | `2026-11-30T10:20:43Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/opt/issues/114) |

-----

# Non-temporal Store

普通的写操作会把目标数据**读入缓存、在缓存里修改，之后再写回内存**（write-allocate）。但如果你要**写出大量数据，并且短期内不会再读它**（比如把一个大数组清零、拷贝大块内存、流式输出结果），把这些数据放进缓存**只会浪费**：先把旧内容读进来是多余的，还会**把有用的数据挤出缓存**（缓存污染）。**非临时存储（Non-temporal
Store，NT store，也叫流式存储 streaming store）** 绕过缓存，直接把数据写到内存。

## 普通写与非临时写

``` mermaid
flowchart LR
    subgraph N["普通 store (write-allocate)"]
        n1["写地址 A"] --> n2["缓存中没有 → 先从内存读入整条 Cache Line (RFO)"] --> n3["在缓存中修改"] --> n4["以后被驱逐时写回内存"]
    end
    subgraph T["非临时 store"]
        t1["写地址 A"] --> t2["数据进入写合并缓冲 (WC buffer)"] --> t3["凑满一条 Cache Line 后直接写内存<br/>不读旧数据，不污染缓存"]
    end
```

图中：

  - **普通 store**：写入前先通过 **RFO（Read For Ownership）** 把整条 Cache Line
    读进来——**一次纯写也产生一次内存读**，实际内存流量是"读 + 写"两份；
  - **非临时 store**：数据放进 CPU 的**写合并缓冲（Write-Combining buffer）**，凑满一条 Cache
    Line 后**整行直接写到内存**，**不需要先读旧数据**，也**不占用缓存**。

对一次写 $S$ 字节的流式写入，内存流量对比：

$$ \\text{普通写：} ; 2S;(\\text{RFO 读} + \\text{写回}) \\qquad \\text{NT 写：}
; S $$

因此在**内存带宽受限**的大块写入中，NT store 可以让写入吞吐接近**翻倍**（并减少缓存污染）。

## 如何使用

### 编译器内建函数（x86）

``` cpp
#include <immintrin.h>
// 对齐的 256 位非临时存储（地址需 32 字节对齐）
_mm256_stream_ps(float* p, __m256 v);
_mm_stream_si128((__m128i*)p, v);      // SSE2，16 字节对齐
_mm_stream_si32(int* p, int v);        // 标量版本
// 512 位：_mm512_stream_ps(p, v)（64 字节对齐）
_mm_sfence();                           // 写完后用 sfence 保证流式存储对其他核可见/有序
```

``` cpp
// 把大数组 a 复制到 b，使用 NT store 写 b
for (size_t i = 0; i < n; i += 8) {
    __m256 v = _mm256_load_ps(a + i);
    _mm256_stream_ps(b + i, v);
}
_mm_sfence();
```

### 库与编译器

  - **`memcpy`/`memset` 的大块实现**：glibc 对**足够大**（超过某个与缓存大小相关的阈值，称为
    non-temporal threshold）的拷贝**自动使用 NT store**；
  - 编译器选项（如 ICX 的 `-qopt-streaming-stores=always|auto|never`、GCC 的
    `__builtin_nontemporal_store`、`#pragma vector nontemporal`）；
  - 读取方面还有 **`MOVNTDQA`**（流式加载），但对普通内存（WB）作用有限，较少使用。

## 适用与不适用

| 适用                               | 不适用                                                         |
| -------------------------------- | ----------------------------------------------------------- |
| **大块数据写入**，工作集远大于缓存（如 \> L3 的数组） | 写入后**很快又会被读取**（NT 写的数据不在缓存里，再读要从内存取，更慢）                     |
| 流式处理：读 A 写 B，B 暂不使用              | 数据量小、放得进缓存                                                  |
| `memset` 大数组、结果输出缓冲、帧缓冲拷贝        | 写入不完整的 Cache Line（部分写会让 WC 缓冲提前刷出，效率低，需要 Read-Modify-Write） |
| 多线程写入不同大块内存、避免互相驱逐               | 地址未对齐、写入零散的随机位置                                             |

表中两列：「适用」，「不适用」。**NT store
是"我不再需要这份数据"的承诺**；如果后续马上要读，普通写反而更好。判断依据：下游是否很快读取、写入量与缓存容量之比，见《[Mem
Locality](/0110_Mem_Locality)》。

## 注意事项

1.  **对齐**：`_mm_stream_*` 要求地址按向量宽度对齐（16/32/64 字节），否则触发异常；
2.  **整行写入**：尽量一次性写满完整的 64 字节 Cache Line，才能高效合并，见《[Memory
    Cacheline](/0036_Mem_CacheLine)》；
3.  **顺序性与可见性**：NT store 是**弱序**的，写完后需要 `_mm_sfence()`
    才能保证对其他线程可见的顺序，见硬件系列《[内存模型](https://junxnone.github.io/xwiki/#/0408_Hardware_CPU_MemoryModel)》；
4.  **与预取的关系**：NT store
    不需要预取目标地址；读取源可以预取，见硬件系列《[预取](https://junxnone.github.io/xwiki/#/0433_Hardware_CPU_Cache_Prefetch)》；
5.  **多线程**：NT store 可以减少多线程写入造成的缓存一致性流量；
6.  **验证**：用 STREAM 之类的带宽基准对比（`-qopt-streaming-stores` 开关）以及 perf
    的内存带宽计数器，见硬件系列《[STREAM](https://junxnone.github.io/xwiki/#/0407_Hardware_Perf_STREAM)》。

## 小结

  - **NT store 绕过缓存直接写内存**，避免 **RFO 额外读**和**缓存污染**；
  - 适用于**大块、写后短期不再读取**的数据；
  - 需要**对齐、整行写、`sfence`**；
  - 大块 `memcpy`/`memset` 已自动使用，自写热点时再手动使用，并用带宽基准验证。

## Reference

  - [Intel Intrinsics Guide:
    \_mm256\_stream\_ps](https://www.intel.com/content/www/us/en/docs/intrinsics-guide/index.html)
  - Ulrich Drepper, [What Every Programmer Should Know About
    Memory](https://www.akkadia.org/drepper/cpumemory.pdf) §6.1
