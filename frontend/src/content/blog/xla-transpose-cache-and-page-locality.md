---
title: "Why Fitting a Tensor Transpose in L2 Isn't Enough"
description: "A walkthrough of XLA's PJRT transpose optimization and how cache blocking, page locality, and sequential writes influence CPU performance."
pubDate: 2026-12-15
tags: ["systems-programming", "performance", "memory-locality", "tensor-compilers"]
draft: true
---

Transposing a tensor sounds like a relatively straightforward operation. Read an element from one memory location, calculate its new position, and write it to another.

There's very little arithmetic involved. Yet two implementations performing exactly the same number of reads and writes can have considerably different execution times.

On November 28, 2026, a [change to XLA's PJRT transpose implementation](https://github.com/tensorflow/tensorflow/commit/1ee3243cbb38306592c0717c8ab1e2119c2db0d4) introduced cache blocking and page-aware loop ordering. Across five tested Arm and x86 CPUs, the commit reports a **2.2% to 5.3% reduction in geometric mean CPU time** across the transpose benchmark suite, with considerably larger improvements on selected tensor shapes.

What's particularly interesting about this optimization is that fitting a block of data into the L2 cache only solves part of the problem.

Let's walk through the image tensor used in the commit and see why.

## Understanding the Tensor Transpose

Consider a batch of 64 RGB images, each with a resolution of 224 × 224 pixels, stored as 32-bit floating-point values.

The transpose moves the batch dimension from the first position to the last.

```text
Input:  [64, 224, 224, 3]
Output: [224, 224, 3, 64]
```

In the input, the three color channels of each pixel are contiguous. In the output, the values for the same pixel and color channel across all 64 images are contiguous.

Since the height, width, and channel dimensions maintain their relative order, we can merge them into a single dimension.

```text
224 × 224 × 3 = 150,528

[64, 150528] → [150528, 64]
```

We've effectively reduced a four-dimensional tensor transpose to a two-dimensional matrix transpose.

Here's a straightforward C++ implementation for contiguous, row-major buffers.

```cpp
constexpr int batch = 64;
constexpr int features = 224 * 224 * 3;

void transpose(const float* input, float* output) {
    for (int n = 0; n < batch; ++n) {
        for (int f = 0; f < features; ++f) {
            output[f * batch + n] = input[n * features + f];
        }
    }
}
```

Notice what happens every time we increment `f`.

- **Input address** advances by 4 bytes.
- **Output address** advances by `64 × 4 = 256` bytes.

We're reading sequentially while jumping 256 bytes between consecutive writes.

Swapping the loops gives us sequential writes, but now consecutive reads are `150528 × 4 = 602112` bytes apart.

This is the fundamental problem with a materialized transpose. A loop order that's ideal for one buffer can be particularly expensive for the other.

## Keeping the Working Set in L2 Cache

Each buffer in our example occupies a little under 37 MiB.

```text
64 × 150528 × 4 = 38,535,168 bytes
                = 36.75 MiB
```

The actual PJRT implementation already operates on small two-dimensional tiles. For this particular example, the execution plan described in the commit uses a `16 × 16` transpose kernel.

Each invocation processes 16 images and 16 features. On the output side, that means writing 16 consecutive floats into each of 16 rows.

The original plan looks approximately like this in pseudocode, where `transpose16x16` takes the starting image and feature indices.

```cpp
for (int n = 0; n < 64; n += 16) {
    for (int f = 0; f < 150528; f += 16) {
        transpose16x16(input, output, n, f);
    }
}
```

The inner loop executes **9,408 times** before moving on to the next group of 16 images.

Each iteration advances the output tile's starting address by 4,096 bytes.

```text
16 features × 64 images × 4 bytes = 4096 bytes
```

By the time the kernel returns to the first output row to write the next 16 values, it has traversed the entire 36.75 MiB output address range.

The new implementation introduces another level of blocking, targeting **256 KiB**, which the source describes as half of a typical L2 cache.

For this tensor, the calculation works out particularly nicely.

```text
256 KiB / 4096 bytes = 64 kernel iterations
64 × 16 features     = 1024 features per block
150528 / 1024        = 147 blocks
```

The resulting execution order looks like this.

```cpp
for (int block = 0; block < 150528; block += 1024) {
    for (int n = 0; n < 64; n += 16) {
        for (int f = block; f < block + 1024; f += 16) {
            transpose16x16(input, output, n, f);
        }
    }
}
```

The kernel still performs exactly `147 × 4 × 64 = 37,632` invocations. What changes is the distance between successive visits to the same output region.

| Execution plan | Original | Cache-blocked |
| :--- | ---: | ---: |
| Kernel iterations per inner pass | 9,408 | 64 |
| Output address range per pass | 36.75 MiB | 256 KiB |
| Total kernel invocations | 37,632 | 37,632 |

All four groups of images now finish writing their respective portions of a 256 KiB output region before moving on to the next one.

One important implementation detail here is that 256 KiB is a **planning target**. PJRT calculates the split using the larger of the input and output strides. It doesn't guarantee that the combined input and output working set will occupy exactly 256 KiB of physical cache.

## Why Page Locality Still Matters

There's another hardware resource involved every time we access memory through a virtual address.

The **Translation Lookaside Buffer (TLB)** caches mappings between virtual and physical memory pages. If the required translation isn't available in the translation caches, the processor may need to walk the page tables to resolve the address.

This is separate from looking up the actual data in the CPU cache.

Going back to our example, assume 4 KiB memory pages and a page-aligned output buffer.

Each `16 × 16` kernel writes 16 rows of 64 bytes each. The rows are 256 bytes apart, and the next kernel starts exactly one page further along.

```text
Kernel 0 → output offset     0 → page 0
Kernel 1 → output offset  4096 → page 1
Kernel 2 → output offset  8192 → page 2
Kernel 3 → output offset 12288 → page 3
...
```

The original inner loop visits 9,408 output pages before returning to the first one. The blocked version visits 64.

That's already a substantial improvement in translation reuse. However, the number of bytes occupied by a working set doesn't tell us how many page translations we need to access it.

Imagine reading 64 cache lines of 64 bytes each, starting at a page boundary.

| Access pattern | Useful data | Distinct 4 KiB pages |
| :--- | ---: | ---: |
| 64 consecutive cache lines | 4 KiB | 1 |
| One cache line every 4 KiB | 4 KiB | 64 |

Both access patterns bring the same amount of useful data into the cache. The second requires 64 different page translations.

Whether that produces expensive TLB misses depends on the processor, the page size, and the other translations competing for space. The important distinction is that **data can remain resident in L2 while its address translation has already been evicted from the TLB**.

### How PJRT Accounts for Page Strides

The previous loop-ordering heuristic estimated cache-line misses using a cost that saturated at a stride of 128 bytes.

That meant a 128-byte stride and a 4,096-byte stride received the same cache-line cost.

The new implementation adds a second term to distinguish them. Simplified into a standalone function, the calculation for one buffer is equivalent to the following.

```cpp
#include <algorithm>

double accessCost(double strideBytes) {
    constexpr double cacheLineBytes = 128.0;
    constexpr double pageBytes = 4096.0;
    constexpr double pagePenalty = 0.25;

    return std::min(1.0, strideBytes / cacheLineBytes)
         + pagePenalty * std::min(1.0, strideBytes / pageBytes);
}
```

Passing the absolute byte stride into this function gives us the following values.

| Stride | Previous cost | New cost |
| ---: | ---: | ---: |
| 64 B | 0.500 | 0.504 |
| 128 B | 1.000 | 1.008 |
| 1 KiB | 1.000 | 1.063 |
| 4 KiB | 1.000 | 1.250 |
| 64 KiB | 1.000 | 1.250 |

PJRT calculates this cost for both buffers, applying an additional weight to the output side when combining them.

The constants are heuristic parameters. The `0.25` penalty doesn't imply that a TLB miss costs 25% of a cache miss, and the 128-byte threshold doesn't require the processor to have 128-byte cache lines.

The purpose is to give the loop planner enough information to distinguish two access patterns that previously looked equally expensive.

## Preserving Sequential Writes

At this point, it might seem reasonable to keep reducing the block size until the working set fits comfortably inside an even smaller cache.

There's a downside to doing that, particularly when the operation inside the loop is already a contiguous memory copy.

Consider a loop that reads from widely separated input regions while writing sequentially to the destination. If the planner chooses a block size based on the large input stride, it could end up writing only 512 bytes before jumping to a completely different output region.

Repeatedly interrupting an otherwise sequential write stream can outweigh the benefits of the smaller working set.

To address this, the PJRT change introduces a **minimum output-write burst of 4 KiB** when deciding whether to split a loop.

The relevant part of the decision can be expressed in simplified pseudocode.

```cpp
constexpr int64_t targetBytes = 256 * 1024;
constexpr int64_t minWriteBytes = 4096;

const auto step = increment * std::max(
    std::abs(inputStride),
    std::abs(outputStride)
);

const auto factor = (targetBytes / step) * increment;

if (factor * std::abs(outputStride) < minWriteBytes) {
    // Keep the original loop.
    return;
}
```

The actual implementation includes additional checks for valid strides, loop lengths, and tile boundaries. The output-stride calculation is an estimate of the output extent covered by the split. For strided operations, it doesn't guarantee that every byte in that extent will be written consecutively.

What's interesting is that the same 4 KiB value appears in two different decisions.

- The **page-stride penalty** discourages loop orders that repeatedly move between pages.
- The **minimum write burst** prevents cache blocking from fragmenting sequential output into excessively small runs.

There's also a useful optimization in how the planner handles the newly created loops. If the loop-ordering algorithm leaves the outer and inner parts of a split next to each other, PJRT merges them back into a single loop.

Splitting the loop is only useful when another dimension can be interleaved between its two parts.

## What the Benchmarks Show

The [commit](https://github.com/tensorflow/tensorflow/commit/1ee3243cbb38306592c0717c8ab1e2119c2db0d4) reports the following results across five Arm and x86 CPUs.

| Benchmark scope | Reported improvement |
| :--- | :--- |
| Full transpose benchmark suite | 2.2%–5.3% lower geometric mean CPU time |
| Selected large image-like and 3D transposes | 30%–89% speedups |

The difference between the aggregate results and the larger individual improvements makes sense given how dependent a transpose is on its shape. A small tensor that already fits comfortably in cache has very different constraints from a tensor that traverses thousands of pages before returning to the same output region.

The change also updates how default two-dimensional kernel blocks are sized after contiguous dimensions have been merged, and fixes padding behavior around software-generated block boundaries.

That matters when interpreting the results. The published numbers cover the combined change. They don't isolate how much of the improvement came from cache blocking, page-aware ordering, or kernel sizing individually.

If you're profiling a similar implementation, three measurements are particularly useful alongside execution time.

1. **L2 cache misses** to understand how effectively the implementation reuses data.
2. **Data TLB misses and page walks** to identify address translation overhead.
3. **Store throughput** to check whether smaller blocks are disrupting efficient writes.

Keeping the tensor shape, thread count, alignment, and page configuration consistent between runs makes those comparisons considerably more useful.

## Conclusion

The most interesting part of this PJRT optimization is how much can be achieved by changing the order in which an existing kernel executes.

In our image example, the same `16 × 16` kernel runs 37,632 times in both execution plans. The difference is whether it traverses nearly 37 MiB of output or just 256 KiB before returning to the same region.

Cache blocking shortens that distance. Page-aware loop ordering accounts for the translations required along the way. The minimum write burst protects the sequential access patterns that were already efficient.

The next time you're optimizing a memory-intensive loop, it's worth looking beyond how many bytes fit in cache. Calculate the byte strides, count the pages touched between successive visits, and check how much of the destination gets written before the next jump.

Those three calculations can tell you quite a bit about what the CPU is actually being asked to do.

## Sources

- [TensorFlow / XLA – PJRT per-chunk cache blocking and page-aware loop ordering, commit 1ee3243](https://github.com/tensorflow/tensorflow/commit/1ee3243cbb38306592c0717c8ab1e2119c2db0d4)
- [The Consensus Weekly – November 29, 2026](https://theconsensus.dev/n/2026/11/29/weekly.html)
- [Linux Kernel Documentation – Page Tables, MMU, TLB, and Page Faults](https://docs.kernel.org/next/mm/page_tables.html)
