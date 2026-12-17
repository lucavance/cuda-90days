# Day 048 · CUDA Global Memory Coalescing / CUDA 全局内存合并访存

Date / 日期: 2026-12-17

## Topic / 主题

**English:** How stride and starting alignment affect the number of 32-byte sectors a warp touches when reading global memory.

**中文：** 访问步长和起始地址的对齐方式如何影响一个 Warp 读取全局内存时涉及的 32 字节扇区（Sector）数。

## Goal / 目标

**English:** Map each thread's array index to a sector, count distinct sectors for one load instruction, and calculate how much of their capacity the warp uses.

**中文：** 根据每个线程访问的数组下标确定扇区编号，统计一条加载指令涉及的不同扇区数，并计算 Warp 对这些扇区的容量利用率。

## Setup / 题设

**English:** Consider the first warp of a one-dimensional block on a GPU with compute capability 6.0 or higher. All 32 threads execute the same load instruction. Each reads one four-byte `float` from a sufficiently large array `A`. Its base address is 32-byte aligned. We number sectors relative to that address, starting at 0.

**中文：** 在计算能力为 6.0 或更高的 GPU 上，考察一维线程块的第一个 Warp。32 个线程执行同一条加载指令，每个线程从长度足够的数组 `A` 中读取一个占 4 字节的 `float`。数组首地址按 32 字节对齐，扇区从该地址开始相对编号，起始编号为 0。

**English:** Let `i` be `threadIdx.x`, ranging from 0 to 31. Both stride and offset are measured in array elements. Each question uses a different choice of these parameters or examines a different part of the same access.

**中文：** 用 `i` 表示 `threadIdx.x`，取值为 0 到 31。步长和偏移量都以数组元素为单位。各题会改变这两个参数，或从不同角度分析同一次访问。

```cpp
int i = threadIdx.x;
float x = A[i * stride + offset];
```

## 10 Concept Questions / 10 个概念问题

### 1. Consecutive aligned reads / 连续且对齐的读取

**Question (English):** If each thread reads `A[i]`, how many 32-byte transactions does the warp need?

**问题（中文）：** 每个线程读取 `A[i]`，整个 Warp 需要多少次 32 字节的内存事务？

**Explanation (English):** One sector holds eight floats. Threads 0–7 read the first sector, threads 8–15 read the second, and the two remaining groups of eight read the next two sectors. The GPU can combine requests within each sector.

**解说（中文）：** 一个扇区能容纳 8 个浮点数。线程 0–7 读取第一个扇区，线程 8–15 读取第二个扇区，剩下两组各 8 个线程分别读取后两个扇区。GPU 可以合并同一扇区内的读取请求。

**Correct Answer (English):** Four transactions cover sectors 0–3. The warp uses all 128 bytes.

**正确答案（中文）：** 共 4 次事务，覆盖扇区 0–3。Warp 用到了全部 128 字节。

### 2. Stride two within one sector / 步长为 2 时单个扇区的使用情况

**Question (English):** For `A[i * 2]`, how many elements of sector 0 does the warp read? Which ones?

**问题（中文）：** 访问 `A[i * 2]` 时，Warp 读取扇区 0 中的几个元素？具体是哪些？

**Explanation (English):** Sector 0 contains indices 0–7. The first four threads read the even indices in this range. Thread 4 reads index 8, which starts sector 1.

**解说（中文）：** 扇区 0 包含下标 0–7。前 4 个线程读取这个范围内的偶数下标。线程 4 读取下标 8，正好进入扇区 1。

**Correct Answer (English):** The four elements are `A[0]`, `A[2]`, `A[4]`, and `A[6]`. They occupy 16 of the 32 bytes.

**正确答案（中文）：** 共 4 个元素，分别为 `A[0]`、`A[2]`、`A[4]` 和 `A[6]`，占 32 字节中的 16 字节。

### 3. Stride two across the warp / 步长为 2 时整个 Warp 的访问范围

**Question (English):** With the same stride of two, how many distinct sectors do all 32 threads touch?

**问题（中文）：** 保持步长为 2，全部 32 个线程共访问多少个不同的扇区？

**Explanation (English):** Each group of four threads reads four elements from one sector. The last group reads indices 56, 58, 60, and 62 in sector 7.

**解说（中文）：** 每组 4 个线程从一个扇区中读取 4 个元素。最后一组读取扇区 7 中下标为 56、58、60 和 62 的元素。

**Correct Answer (English):** The warp touches 8 sectors, numbered 0–7, and uses 50% of their capacity.

**正确答案（中文）：** Warp 访问了 8 个扇区，编号为 0–7，容量利用率为 50%。

### 4. Stride four within one sector / 步长为 4 时单个扇区的使用情况

**Question (English):** For `A[i * 4]`, how many threads read from each sector the warp touches?

**问题（中文）：** 访问 `A[i * 4]` 时，Warp 涉及的每个扇区各有几个线程读取？

**Explanation (English):** Threads 0 and 1 read indices 0 and 4. Thread 2 reaches index 8 in the next sector. This pattern repeats for every pair of threads.

**解说（中文）：** 线程 0 和 1 读取下标 0 和 4。线程 2 读取下标 8，进入下一个扇区。此后每两个线程重复这一规律。

**Correct Answer (English):** Two threads read from each sector. Together they use 8 bytes, or 25% of the sector.

**正确答案（中文）：** 每个扇区供 2 个线程读取，共用到 8 字节，占该扇区的 25%。

### 5. Stride four across the warp / 步长为 4 时整个 Warp 的访问范围

**Question (English):** How many sectors does the whole warp touch when reading `A[i * 4]`?

**问题（中文）：** 读取 `A[i * 4]` 时，整个 Warp 共访问多少个扇区？

**Explanation (English):** Group the 32 threads into pairs. Each pair reads from a different sector. The final pair reads indices 120 and 124 in sector 15.

**解说（中文）：** 将 32 个线程两两分组，每组读取一个不同的扇区。最后一组读取扇区 15 中下标为 120 和 124 的元素。

**Correct Answer (English):** The 16 pairs touch 16 sectors, numbered 0–15.

**正确答案（中文）：** 16 组线程共访问 16 个扇区，编号为 0–15。

### 6. One sector per thread / 每个线程访问一个独立扇区

**Question (English):** For `A[i * 8]`, how many threads read each touched sector, how many sectors does the warp touch, and what fraction of their capacity does it use?

**问题（中文）：** 访问 `A[i * 8]` 时，每个被访问的扇区供几个线程读取？整个 Warp 涉及多少个扇区？容量利用率是多少？

**Explanation (English):** Eight floats span exactly 32 bytes. Successive threads read the first float of successive sectors, from index 0 in sector 0 to index 248 in sector 31.

**解说（中文）：** 8 个浮点数正好占 32 字节。相邻线程依次读取相邻扇区的第一个浮点数，从扇区 0 的下标 0 一直到扇区 31 的下标 248。

**Correct Answer (English):** One thread reads each of 32 sectors. It uses 4 of the 32 bytes in that sector, giving 12.5% utilization.

**正确答案（中文）：** 每个扇区供 1 个线程读取，共访问 32 个扇区。每个扇区的 32 字节中用到 4 字节，利用率为 12.5%。

### 7. Skipping whole sectors / 跳过整个扇区

**Question (English):** With `A[i * 16]`, does the warp touch 16, 32, or 64 distinct sectors? Why?

**问题（中文）：** 访问 `A[i * 16]` 时，整个 Warp 涉及 16、32 还是 64 个不同的扇区？为什么？

**Explanation (English):** Adjacent threads read 64 bytes apart. Thread `i` touches sector `2 * i`, so the sector IDs are 0, 2, 4, …, 62. No thread requests a value from an odd-numbered sector.

**解说（中文）：** 相邻线程访问的地址相隔 64 字节。线程 `i` 访问扇区 `2 * i`，所以扇区编号依次为 0、2、4、…、62。没有线程读取奇数编号扇区中的元素。

**Correct Answer (English):** The warp touches 32 sectors. Each thread still reads from its own sector, so utilization stays at 12.5%.

**正确答案（中文）：** Warp 共访问 32 个扇区。每个线程仍然独占一个扇区，利用率保持在 12.5%。

### 8. Shifting a contiguous access by one float / 连续读取时偏移一个浮点数

**Question (English):** How many sectors does the warp touch when it reads `A[i + 1]`? Why does a one-element shift matter?

**问题（中文）：** 读取 `A[i + 1]` 时，Warp 访问多少个扇区？为什么只偏移一个元素就会改变结果？

**Explanation (English):** The first seven threads read indices 1–7 in sector 0. The next 24 threads fill sectors 1–3. Thread 31 reads index 32, the first element of sector 4.

**解说（中文）：** 前 7 个线程读取扇区 0 中的下标 1–7。接下来 24 个线程用满扇区 1–3。线程 31 读取下标 32，恰好落在扇区 4 的起点。

**Correct Answer (English):** The warp touches 5 sectors. It uses 128 of their 160 bytes, giving 80% utilization.

**正确答案（中文）：** Warp 共访问 5 个扇区，160 字节中用到 128 字节，利用率为 80%。

### 9. Shifting by a full sector / 偏移一个完整扇区

**Question (English):** How many sectors does the warp touch for `A[i + 8]`? How does alignment explain the result?

**问题（中文）：** 访问 `A[i + 8]` 时，Warp 涉及多少个扇区？如何从对齐的角度解释这一结果？

**Explanation (English):** The offset of eight floats moves the starting address by 32 bytes. Index 8 starts sector 1 and index 39 ends sector 4. The warp skips sector 0 entirely.

**解说（中文）：** 偏移 8 个浮点数使起始地址后移 32 字节。下标 8 位于扇区 1 的起点，下标 39 位于扇区 4 的末尾。Warp 完全跳过扇区 0。

**Correct Answer (English):** The warp fills 4 sectors, numbered 1–4. The first access is still 32-byte aligned, so utilization is 100%.

**正确答案（中文）：** Warp 用满了编号 1–4 的 4 个扇区。首次访问的地址仍按 32 字节对齐，利用率为 100%。

### 10. Combining stride and offset / 同时改变步长与偏移量

**Question (English):** For `A[i * 2 + 2]`, which sectors contain the first and last reads? Does the warp skip any sectors between them? How many does it touch?

**问题（中文）：** 访问 `A[i * 2 + 2]` 时，首尾两次读取分别落在哪个扇区？中间有跳过整个扇区吗？共访问多少个扇区？

**Explanation (English):** Sector 0 supplies indices 2, 4, and 6. Each of sectors 1–7 supplies four elements. Thread 31 reads index 64 in sector 8. The groups account for all 32 threads.

**解说（中文）：** 扇区 0 提供下标为 2、4、6 的元素。扇区 1–7 各提供 4 个元素。线程 31 读取扇区 8 中下标为 64 的元素。这几组加起来正好覆盖全部 32 个线程。

```text
3 + 7 × 4 + 1 = 32
8 − 0 + 1 = 9
128 / (9 × 32) ≈ 44.44%
```

**Correct Answer (English):** The warp touches all 9 sectors from 0 through 8, with no gaps. Utilization is about 44.44%.

**正确答案（中文）：** Warp 访问了扇区 0 到 8 中的全部 9 个扇区，中间没有跳过任何扇区。利用率约为 44.44%。

## Summary / 总结

**English:** For this aligned array, divide each requested index by eight using integer division. Count the distinct results. All examples read 32 different floats, so the useful data stays at 128 bytes. Divide that by the combined capacity of the sectors touched.

**中文：** 对本题中首地址对齐的数组，将每个访问下标整除 8，再统计不同的商。所有例子都读取 32 个不同的浮点数，有效数据量始终为 128 字节。用它除以所涉及扇区的总容量，即可得到利用率。

| Access / 访问方式 | Sector IDs / 扇区编号 | Sector count / 扇区数 | Utilization / 利用率 |
| --- | --- | ---: | ---: |
| `A[i]` | 0–3 | 4 | 100% |
| `A[i + 1]` | 0–4 | 5 | 80% |
| `A[i + 8]` | 1–4 | 4 | 100% |
| `A[i * 2]` | 0–7 | 8 | 50% |
| `A[i * 2 + 2]` | 0–8 | 9 | ≈44.44% |
| `A[i * 4]` | 0–15 | 16 | 25% |
| `A[i * 8]` | 0–31 | 32 | 12.5% |
| `A[i * 16]` | 0, 2, …, 62 | 32 | 12.5% |
| `A[i * 32]` | 0, 4, …, 124 | 32 | 12.5% |

## Common Mistakes / 常见错误

**English:** Keep three counts separate. A sector holds eight floats, the stride determines which of them threads request, and the warp can touch many sectors. Dividing 32 by the number of threads per sector works only when every touched sector serves the same number of threads.

**中文：** 分清三个数量。一个扇区能容纳 8 个浮点数，步长影响其中哪些元素会被读取，整个 Warp 则可能访问多个扇区。只有各个被访问的扇区服务的线程数相同时，才能用 32 除以每个扇区服务的线程数来计算总扇区数。

**English:** Counting from the first sector through the last works only when every intervening sector is used. Compare question 7, which skips every odd sector, with question 10, which touches every sector in its range.

**中文：** 只有中间的每个扇区都被访问时，才能用末尾编号减去起始编号再加 1。第 7 题跳过了所有奇数编号的扇区，第 10 题则访问了范围内的每个扇区。

## Next Steps / 下一步建议

**English:** Day 049 can apply this method to a row-major matrix with `N` columns. Compare the sectors touched when a warp reads across a row with those touched when it reads down a column. Then examine the reads and writes of a matrix transpose separately.

**中文：** Day 049 可以把这个方法用到一个有 `N` 列、按行优先存储的矩阵上。先比较 Warp 沿行读取和沿列读取各自涉及的扇区数，再分别分析矩阵转置的读写操作。

```cpp
float along_row = A[row * N + i];
float along_column = A[i * N + col];
```

## Validation / 验证

**English:** A Python check enumerated all 32 byte offsets for each of the nine patterns above and verified the sector counts and utilization. These values describe one warp load. Cache reuse can affect actual DRAM traffic. GPU bandwidth and timing were not measured.

**中文：** 用 Python 枚举了表中 9 种访问方式各自的 32 个字节偏移量，核对了扇区数和利用率。这些数值描述的是一个 Warp 的一条加载指令。缓存复用会影响实际的显存流量。本次未测量 GPU 带宽或运行时间。

## References / 参考资料

- [CUDA C++ Best Practices Guide, Coalesced Access to Global Memory / CUDA C++ 最佳实践指南，全局内存合并访存](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#coalesced-access-to-global-memory)
- [Course 06, CUDA Optimization and Profiling / 课程 06，CUDA 优化与性能分析](../../courses/06/README.md)
