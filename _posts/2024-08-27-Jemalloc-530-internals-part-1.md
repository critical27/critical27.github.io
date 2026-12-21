---
layout: single
title: Jemalloc 5.3.0 internals, part 1
date: 2024-08-27 00:00:00 +0800
categories: 源码
tags: Linux
---

jemalloc 5.3.0 在分层和概念上与之前的版本有不少出入。之前研究过的 `core_analyzer` 也能分析 jemalloc 的 page allocator，借此机会正好深入了解一下 jemalloc 内部是如何管理内存的。整个介绍会分成几篇，第一篇聚焦于用户层面的 `malloc` 和 jemalloc 的逻辑层。

## 逻辑层

jemalloc 不同版本中的概念和命名有所变化，读源码时很容易混淆。这里以 5.3.0 为例，从用户的分配请求出发，自顶向下介绍各个层次。

### size class

jemalloc 把可分配的对象大小划分为一系列离散的档位，称为 **size class**。对于普通的 `malloc` 请求，jemalloc 会选择能容纳这次请求的最小档位。比如 `malloc(10)` 和 `malloc(16)` 都落在 16 字节这一档。

jemalloc 根据 size class 将对象分为 small 和 large 两类，两者采用不同的内存管理方式。多个相同 size class 的 small 对象可以共用一块内存，而每个 large 对象独占一段按页分配的内存。

以本文的运行环境为例，页大小为 4 KiB，最大的 small size class 为 14 KiB，最小的 large size class 为 16 KiB。

### 多层概念

jemalloc 为了减少多线程分配内存时的锁竞争，引入了两级内存管理机制：线程私有的 **tcache** 和多个线程可以共享的 **arena**。

- tcache 是线程本地的对象缓存，内部按照 size class 划分为多个 **cache bin**，每个 cache bin 缓存一种大小的对象。线程申请内存时，优先从对应的 cache bin 中获取对象，只有在缓存无法满足请求时，才需要向 arena 申请。
- arena 负责管理实际用于对象分配的内存。对于 small 对象，arena 同样按照 size class 划分为多个 **arena bin**，每个 arena bin 管理若干个 **slab**。一个 slab 是一段连续的虚拟内存，被划分为多个大小相同的 **region**，每个 region 可以容纳一个 small 对象。
- 无论是 small 对象使用的 slab，还是 large 对象独占的内存，在 jemalloc 内部都以 **extent** 为基本的内存管理单位。slab 实际上是一种用于分配 small 对象的 extent。

![jemalloc 如何按 size class 组织内存](<{{'/archive/Jemalloc-0.png' | prepend: site.baseurl}}>)

从图中可以看到，tcache 中缓存的是对象指针。一个 small 对象被释放到 tcache 后，其所在 slab 中对应的 region 仍然处于已分配状态，arena 并不知道这个对象已经被用户释放。只有当该对象从 tcache 归还给 arena 时，对应的 region 才会重新变为可分配状态。对于 large 对象也是如此，只要对象仍然缓存在 tcache 中，其对应的 extent 就不会被归还给 page allocator。

下面整理一下这些概念及其关系。

| 概念                   | 含义及关系                                                                                                                                                                                                                                                                                                |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| tcache（thread cache） | 线程本地的对象缓存。默认情况下，每个线程拥有自己的 tcache，内部包含多个 cache bin，使线程能够在不获取 arena 相关锁的情况下完成常见的分配和释放操作。                                                                                                                                                      |
| cache bin              | tcache 中针对某一个 size class 的缓存单元。内部以栈的形式保存可复用对象的指针，分配时弹出指针，释放时压入指针。small 对象和部分 large 对象都可以被缓存。                                                                                                                                                  |
| arena                  | 相对独立的内存分配和管理单元，可以被多个线程共享。负责管理 small 对象的 arena bin、large 对象的分配，以及底层的页分配器。一个进程中可以存在多个 arena，以减少线程之间的锁竞争。                                                                                                                           |
| arena bin              | arena 中负责某一个 small size class 的管理单元。通过管理多个 slab，为该 size class 的对象提供分配和回收能力。<br /><br />在同一个 arena 中，一个 small size class 可以对应多个相互独立的 bin，称为 bin shard。每个 shard 拥有自己的锁和 slab 集合，以减少多个线程同时分配同一种大小的对象时产生的锁竞争。 |
| extent                 | 由一个或多个连续的虚拟内存页组成的一段内存，物理地址不要求连续。它是 jemalloc 在页分配层管理内存的基本单位，既可以用于构建 slab，也可以用于单个 large 对象的分配。                                                                                                                                        |
| slab                   | 专门用于分配 small 对象的 extent，由 arena bin 管理。一个 slab 被划分为多个大小相同的 region，并通过 bitmap 记录各个 region 的使用状态。                                                                                                                                                                  |
| region                 | slab 内部的一个固定大小的内存单元，其大小由所属的 size class 决定。每个 region 可以容纳一个 small 对象。                                                                                                                                                                                                  |

### 内存分配流程

下图展示了这些概念之间的关系以及 small 和 large 对象的分配路径。

1. 假设当前线程启用了 tcache，且请求大小在缓存范围内，jemalloc 会先尝试从对应的 cache bin 中取出一个指针。命中时，分配到这里就结束了。
2. 如果这个 cache bin 为空，接下来的处理取决于对象所属的 size class。
    1. **small 对象**：arena 从对应 arena bin 管理的 slab 中批量分配空闲的 region，把这些 region 的指针填入当前线程的 cache bin。这个过程称为 **refill**。线程从中取出一个指针返回给用户，其余指针留在 cache bin 中，供后续同一 size class 的请求使用。
    2. **large 对象**：arena 按向上取整后的大小分配一个独立的 extent，直接返回对象指针。释放时，若该对象由 tcache 缓存，进入 cache bin 的只有对象指针，对应的 extent 仍保持分配状态，供后续同一 size class 的请求复用。

```mermaid
flowchart TD
    M["malloc / new"] --> T{"tcache 命中？"}
    T -->|命中| R["返回对象"]
    T -->|未命中或绕过| A["arena"]
    A -->|small| B["arena 中的<br/>bin shard"]
    B --> S["slab 中的<br/>空闲 region"]
    S -->|refill 或直接分配| R
    S -.需要新 slab.-> P["page allocator"]
    P -->|新 slab| S
    A -->|large：申请非 slab extent| P
    P -->|返回 large 对象| R
    P -.已有资源不足.-> O["OS / extent hooks"]

    style M fill:#f1f5f9,stroke:#94a3b8,color:#1e293b,stroke-width:1.5px
    style R fill:#f1f5f9,stroke:#94a3b8,color:#1e293b,stroke-width:1.5px
    style O fill:#f1f5f9,stroke:#94a3b8,color:#1e293b,stroke-width:1.5px
    style T fill:#dbeafe,stroke:#3b82f6,color:#1e293b,stroke-width:1.5px
    style A fill:#dcfce7,stroke:#22c55e,color:#1e293b,stroke-width:1.5px
    style B fill:#dcfce7,stroke:#22c55e,color:#1e293b,stroke-width:1.5px
    style S fill:#dcfce7,stroke:#22c55e,color:#1e293b,stroke-width:1.5px
    style P fill:#fce7f3,stroke:#ec4899,color:#1e293b,stroke-width:1.5px
```

### 逻辑层与物理层

本文把 tcache、arena 和 slab 相关的对象分配逻辑统称为逻辑层。逻辑层通过 arena 以 extent 为单位向 page allocator 申请和归还内存：

- 分配 small 对象时，如果现有的 slab 无法满足分配需求，arena 会向 page allocator 申请一个新的 extent，将其初始化为 slab，并划分为多个大小相同的 region。
- 分配 large 对象时，arena 会直接向 page allocator 申请一个独立的 extent。
- 当整个 slab 变空并被回收，或 large 对象真正释放回 arena 时，arena 会把对应的 extent 交还给 page allocator，供后续分配复用。

jemalloc 5.3.0 主要有以下两种 page allocator：

- PAC（page allocator classic）
- HPA（huge page allocator），针对大页（huge page）优化的页分配器。

在这一篇中，我们只看逻辑层，后续再详细分析 page allocator。

## 主路径

```cpp
operator new
  -> newImpl
    -> imalloc_fastpath
      -> cache_bin_alloc_easy / cache_bin_alloc // 快速路径成功，直接返回
      -> fallback_impl // 快速路径分配失败 后续调用malloc_default
        -> malloc_default
          -> imalloc
            -> imalloc_body
              -> imalloc_no_sample
                -> iallocztm
                  -> arena_malloc
                    -> tcache_alloc_small
                    -> tcache_alloc_large
                    -> arena_malloc_hard
```

我们先从 `new` 开始看这条调用路径。走到 `arena_malloc` 后，会根据条件调用 `tcache_alloc_small`、`tcache_alloc_large` 或 `arena_malloc_hard`。

```cpp
void *arena_malloc(tsdn_t *tsdn,
                   arena_t *arena,
                   size_t size,
                   szind_t ind,
                   bool zero,
                   tcache_t *tcache,
                   bool slow_path) {
    assert(!tsdn_null(tsdn) || tcache == NULL);

    if (likely(tcache != NULL)) {
        if (likely(size <= SC_SMALL_MAXCLASS)) {
            return tcache_alloc_small(
                    tsdn_tsd(tsdn), arena, tcache, size, ind, zero, slow_path);
        }
        if (likely(size <= tcache_maxclass)) {
            return tcache_alloc_large(
                    tsdn_tsd(tsdn), arena, tcache, size, ind, zero, slow_path);
        }
        /* (size > tcache_maxclass) case falls through. */
        assert(size > tcache_maxclass);
    }

    return arena_malloc_hard(tsdn, arena, size, ind, zero);
}
```

`arena_malloc` 主要根据以下两个参数选择分配路径。

- `SC_SMALL_MAXCLASS`：最大的 small size class，用于区分 small 和 large 对象。
- `tcache_maxclass`：tcache 支持缓存的最大 size class，用于判断 large 对象能否通过 tcache 分配。

以我的环境为例，`SC_SMALL_MAXCLASS` 为 14 KiB，`tcache_maxclass` 为 32 KiB。因此，部分 large 对象也可以通过 tcache 进行分配。

| 普通请求        | 对应的 size class | 启用默认 tcache 时，进入 `arena_malloc` 后的分支 |
| --------------- | ----------------- | ------------------------------------------------ |
| `malloc(10)`    | 16 字节，small    | `tcache_alloc_small`                             |
| `malloc(15000)` | 16384 字节，large | `tcache_alloc_large`                             |
| `malloc(65536)` | 65536 字节，large | `arena_malloc_hard`                              |

后两个请求都属于 large，只有前者在缓存范围内。如果传入的 `tcache` 为空，三种请求都会直接进入 `arena_malloc_hard`。

### size class & bin

我们已经知道了 jemalloc 如何根据用户申请的内存大小选择不同的分配路径。每个 size class 都有一个对应的索引，按照 size class 从小到大依次编号，这个索引就是 `arena_malloc` 中的参数 `ind`。

> jemalloc 5.3.0 中已经没有旧版本独立的 huge class，只有 small class 和 large class。

jemalloc 在 tcache 和 arena 中分别使用两种不同的数据结构，按照 size class 对内存进行管理：

- **cache bin（`cache_bin_t`）**：每个 tcache 内部维护一个 cache bin 数组，每个 cache bin 负责缓存同一个 size class 的对象指针，本质上是一个有容量上限的栈。
- **arena bin（`bin_t`）**：每个 arena 内部按照 small size class 组织 bin，每个 bin 负责管理同一个 size class 的若干个 slab，通过最小堆、链表等数据结构进行管理。同一个 size class 还可以有多个 bin shard，以减少多线程之间的锁竞争。

对于 small 对象，tcache 和 arena 可以通过相同的 size class 索引找到各自对应的 bin。分配时优先从 tcache 中对应的 cache bin 获取对象，如果 cache bin 为空，则从 arena 中对应的 bin 所管理的 slab 中批量分配对象，补充到 cache bin 中，这个过程称为 refill。

对于 large 对象，tcache 同样可以缓存一定大小范围内的对象，但 arena 中没有对应的 arena bin，因为每个 large 对象独占一个 extent，无需通过 slab 进行管理。

```mermaid
flowchart TD
    A["用户申请大小 size"] -->|sz_size2index| B["size class 索引 ind"]
    B --> C["cache bin<br/>cache_bin_t"]

    C -->|命中| D["返回对象"]
    C -->|未命中| E{"size class"}

    E -->|small| F["arena bin<br/>bin_t"]
    E -->|large| G["large_malloc"]

    F --> H["slab"]
    H -->|批量分配 region，refill| C

    G --> I["独立的 extent"]
    I --> D

    style A fill:#f1f5f9,stroke:#94a3b8,color:#1e293b,stroke-width:1.5px
    style D fill:#f1f5f9,stroke:#94a3b8,color:#1e293b,stroke-width:1.5px
    style C fill:#dbeafe,stroke:#3b82f6,color:#1e293b,stroke-width:1.5px
    style F fill:#dcfce7,stroke:#22c55e,color:#1e293b,stroke-width:1.5px
    style H fill:#dcfce7,stroke:#22c55e,color:#1e293b,stroke-width:1.5px
    style G fill:#fce7f3,stroke:#ec4899,color:#1e293b,stroke-width:1.5px
    style I fill:#fce7f3,stroke:#ec4899,color:#1e293b,stroke-width:1.5px
    style B fill:#fff3cd,stroke:#d6a700,color:#1e293b,stroke-width:1.5px
    style E fill:#fff3cd,stroke:#d6a700,color:#1e293b,stroke-width:1.5px
```

到这里，我们可以简单梳理一下 tcache、arena 和 slab 在分配过程中是如何配合的。

1. 根据用户申请的内存大小，计算对应的 size class 及其索引 `ind`。
2. tcache 根据 `ind` 找到对应的 cache bin，尝试从中分配对象。如果分配成功，则直接返回，否则回退到 arena 进行分配。
3. 根据对象所属的 size class，分为两种情况：
    - **small 对象**：arena 根据 `ind` 找到对应的 arena bin，从其管理的 slab 中批量分配 region，将对象指针补充到对应的 cache bin 中（refill），最终再从 cache bin 中取出一个对象返回。
    - **large 对象**：arena 为本次请求分配一个独立的 extent，直接返回对象指针，无需 refill。

接下来，我们结合代码详细看看不同 size class 的对象是如何分配的。

## tcache_alloc_small

对于 small 对象，`tcache_alloc_small` 的主要逻辑如下。

1. 在当前 tcache 的相应 cache bin 中调用 `cache_bin_alloc`，成功时直接取得对象。
2. 未命中时，通过 `arena_choose` 选择 arena；若调用方已经指定 arena，则沿用它，否则依据线程数据和 arena 选择策略决定。
3. 如果只是当前 small size class 对应的 cache bin 被禁用，回退到 `arena_malloc_hard`。整个 tcache 未启用时，`arena_malloc` 已经会走直接分配路径。
4. 否则处理暂存对象，再由 `tcache_alloc_small_hard` 从 arena 批量补充 cache bin，最后弹出一个对象。

```cpp
void *tcache_alloc_small(tsd_t *tsd,
                         arena_t *arena,
                         tcache_t *tcache,
                         size_t size,
                         szind_t binind,
                         bool zero,
                         bool slow_path) {
    void *ret;
    bool tcache_success;

    assert(binind < SC_NBINS);
    cache_bin_t *bin = &tcache->bins[binind];
    ret = cache_bin_alloc(bin, &tcache_success);
    assert(tcache_success == (ret != NULL));
    if (unlikely(!tcache_success)) {
        bool tcache_hard_success;
        arena = arena_choose(tsd, arena);
        if (unlikely(arena == NULL)) {
            return NULL;
        }
        if (unlikely(tcache_small_bin_disabled(binind, bin))) {
            /* stats and zero are handled directly by the arena. */
            return arena_malloc_hard(tsd_tsdn(tsd), arena, size, binind, zero);
        }
        tcache_bin_flush_stashed(tsd,
                                 tcache,
                                 bin,
                                 binind,
                                 /* is_small */ true);

        ret = tcache_alloc_small_hard(
                tsd_tsdn(tsd), arena, tcache, bin, binind, &tcache_hard_success);
        if (tcache_hard_success == false) {
            return NULL;
        }
    }

    assert(ret);
    if (unlikely(zero)) {
        size_t usize = sz_index2size(binind);
        assert(tcache_salloc(tsd_tsdn(tsd), ret) == usize);
        memset(ret, 0, usize);
    }
    if (config_stats) {
        bin->tstats.nrequests++;
    }
    return ret;
}
```

下面分别来看 tcache、arena 以及二者如何交互。

### tcache

我们先看尝试从 tcache 分配对象时的调用路径。

```cpp
tcache_alloc_small
  -> cache_bin_alloc
    -> cache_bin_alloc_impl
```

默认情况下，每个线程有自己的 tcache。每个 tcache 包含多个 cache bin，每个 bin 对应一个 size class。

```cpp
struct tcache_s {
    tcache_slow_t *tcache_slow;
    cache_bin_t bins[TCACHE_NBINS_MAX];
};
```

`cache_bin_t` 是 `struct cache_bin_s` 的类型别名。tcache 和 arena 通过这个数据结构交互。

> The cache_bins are the mechanism that the tcache and the arena use to communicate. The tcache fills from and flushes to the arena by passing a `cache_bin_t` to fill/flush.

```cpp
/*
 * Responsible for caching allocations associated with a single size.
 *
 * Several pointers are used to track the stack.  To save on metadata bytes,
 * only the stack_head is a full sized pointer (which is dereferenced on the
 * fastpath), while the others store only the low 16 bits -- this is correct
 * because a single stack never takes more space than 2^16 bytes, and at the
 * same time only equality checks are performed on the low bits.
 *
 * (low addr)                                                  (high addr)
 * |------stashed------|------available------|------cached-----|
 * ^                   ^                     ^                 ^
 * low_bound(derived)  low_bits_full         stack_head        low_bits_empty
 */

typedef struct cache_bin_s cache_bin_t;
struct cache_bin_s {
    void **stack_head;
    cache_bin_stats_t tstats;
    uint16_t low_bits_low_water;
    uint16_t low_bits_full;
    uint16_t low_bits_empty;
};
```

`cache_bin_s` 缓存同一 size class 的对象指针，本质上是有容量上限的指针栈。

| 区间                  | 含义                                                                  |
| --------------------- | --------------------------------------------------------------------- |
| `[low_bound, full)`   | stashed，暂存用于检测 use-after-free 的对象指针                       |
| `[full, stack_head)`  | available，空闲的指针槽位，可用于缓存后续调用 `free` 时传入的对象指针 |
| `[stack_head, empty)` | cached，已缓存的对象指针，可供 `malloc` 直接使用                      |

下面是 tcache 中分配和释放内存的代码。

```cpp
// alloc
void* cache_bin_alloc_impl(cache_bin_t *bin, bool *success, bool adjust_low_water) {
    /*
     * success (instead of ret) should be checked upon the return of this
     * function.  We avoid checking (ret == NULL) because there is never a
     * null stored on the avail stack (which is unknown to the compiler),
     * and eagerly checking ret would cause pipeline stall (waiting for the
     * cacheline).
     */

    /*
     * This may read from the empty position; however the loaded value won't
     * be used.  It's safe because the stack has one more slot reserved.
     */
    void *ret = *bin->stack_head;
    uint16_t low_bits = (uint16_t)(uintptr_t)bin->stack_head;
    void **new_head = bin->stack_head + 1;

    /*
     * Note that the low water mark is at most empty; if we pass this check,
     * we know we're non-empty.
     */
    if (likely(low_bits != bin->low_bits_low_water)) {
        bin->stack_head = new_head;
        *success = true;
        return ret;
    }
    if (!adjust_low_water) {
        *success = false;
        return NULL;
    }
    /*
     * In the fast-path case where we call alloc_easy and then alloc, the
     * previous checking and computation is optimized away -- we didn't
     * actually commit any of our operations.
     */
    if (likely(low_bits != bin->low_bits_empty)) {
        bin->stack_head = new_head;
        bin->low_bits_low_water = (uint16_t)(uintptr_t)new_head;
        *success = true;
        return ret;
    }
    *success = false;
    return NULL;
}

// dealloc
bool cache_bin_dalloc_easy(cache_bin_t* bin, void* ptr) {
    if (unlikely(cache_bin_full(bin))) {
        return false;
    }

    bin->stack_head--;
    *bin->stack_head = ptr;
    cache_bin_assert_earlier(bin, bin->low_bits_full, (uint16_t)(uintptr_t)bin->stack_head);

    return true;
}
```

### refill tcache

small cache bin 为空时，需要从 arena 补充这一 size class 的对象指针，随后继续从同一个 cache bin 分配：

```cpp
tcache_alloc_small
  -> tcache_alloc_small_hard
    -> arena_cache_bin_fill_small
    -> cache_bin_alloc
```

主要步骤如下：

1. 调用 `cache_bin_info_ncached_max` 获取该 bin 的最大缓存对象数，再计算本次需要补充的对象数 `nfill`。
2. 调用 `arena_cache_bin_fill_small`，从 arena bin 的 slab 中分配 region，补充现有 cache bin。资源不足时，实际填充数量可能小于 `nfill`。
3. 再次调用 `cache_bin_alloc` 弹出一个对象（第一次调用是在 `tcache_alloc_small` 中）。如果一个对象也没补充到，则分配失败。

```cpp
void *tcache_alloc_small_hard(tsdn_t *tsdn,
                              arena_t *arena,
                              tcache_t *tcache,
                              cache_bin_t *cache_bin,
                              szind_t binind,
                              bool *tcache_success) {
    tcache_slow_t *tcache_slow = tcache->tcache_slow;
    void *ret;

    assert(tcache_slow->arena != NULL);
    unsigned nfill = cache_bin_info_ncached_max(&tcache_bin_info[binind]) >>
                     tcache_slow->lg_fill_div[binind];
    arena_cache_bin_fill_small(tsdn, arena, cache_bin, &tcache_bin_info[binind], binind, nfill);
    tcache_slow->bin_refilled[binind] = true;

    ret = cache_bin_alloc(cache_bin, tcache_success);

    return ret;
}
```

各参数的含义如下。

1. `tsdn` 表示线程特定数据（thread-specific data）。
2. `arena` 指定从哪个 arena 补充对象。
3. `tcache` 指定要补充对象的 tcache。
4. `cache_bin` 指向该 tcache 中需要补充对象的 cache bin。
5. `binind` 是 bin 的索引，用于从 `tcache_bin_info` 中获取对应的缓存配置信息。
6. `tcache_success` 用于返回分配是否成功。

### arena_cache_bin_fill_small

small 对象分配过程中最复杂的一步就是从 arena 中 refill 对应的 cache bin。首先通过 `arena_bin_choose` 根据 size class 索引和 bin shard 选择对应的 arena bin，然后从其管理的 slab 中批量分配 region，将这些 region 的指针填入 cache bin 中。arena bin 的数据结构如下：

```cpp
typedef struct bin_s bin_t;
struct bin_s {
    malloc_mutex_t lock;
    bin_stats_t stats;
    /*
     * Current slab being used to service allocations of this bin's size
     * class.  slabcur is independent of slabs_{nonfull,full}; whenever
     * slabcur is reassigned, the previous slab must be deallocated or
     * inserted into slabs_{nonfull,full}.
     */
    edata_t *slabcur;
    edata_heap_t slabs_nonfull;
    edata_list_active_t slabs_full;
};
```

- `slabcur` 指向当前用于分配的 slab。它独立于下面两个容器，即使刚分配完最后一个 region，也可能暂时仍由 `slabcur` 指向。
- `slabs_nonfull` 是一个最小堆，保存其他仍有空闲 region 的 slab。当 `slabcur` 为空或已经用满时，jemalloc 会尝试取出堆顶的 slab 作为新的 `slabcur`。比较时先看 extent 的序号 `sn`，序号较小的优先。只有序号相同，才优先选择地址较低的 slab。
- `slabs_full` 是非自动 arena 用来跟踪已满且不再作为 `slabcur` 的 slab 的链表，便于执行 `arena_reset`。自动 arena 不支持这一操作，因此会跳过链表维护。

> `slabcur` 的类型是 `edata_t *`。这里的 `edata_t` 是什么？slab 是用来分配 small 对象的 extent。jemalloc 用 `edata_t` 记录一个 extent 的地址、大小、状态和用途。`slabcur` 指向当前 slab 的这份元数据。分配时，jemalloc 通过元数据找到 slab 的起始地址，再根据 bitmap 选出空闲 region，算出返回给用户的地址。

下图以非自动 arena 为例。图中的“地址最低”只适用于 `sn` 相同的情况。对象实际归还 arena 后，原本已满的 slab 可能进入 `slabs_nonfull`，也可能直接成为 `slabcur`。

![arena bin 中的 slab 如何切换](<{{'/archive/Jemalloc-1.png' | prepend: site.baseurl}}>)

refill 的目标是补充 `nfill` 个对象。若申请新 slab 失败，重新检查已有 slab 后仍无可用空间，循环会提前结束。具体流程如下。

1. 先调用 `arena_slab_reg_alloc_batch`，尝试从 `slabcur` 批量分配对象。
2. 如果 `slabcur` 空间不足，则调用 `arena_bin_refill_slabcur_no_fresh_slab`，尝试从 `slabs_nonfull` 中取出一个 slab，并将其设置为 `slabcur`。
3. 如果 `slabs_nonfull` 也为空，就需要使用新的 slab。这里分两种情况。
    1. 如果 `fresh_slab` 不为空，说明之前已经申请了新的 slab。调用 `arena_bin_refill_slabcur_with_fresh_slab` 将它设置为 `slabcur`，然后继续上述流程。
    2. 如果 `fresh_slab` 为空，则调用 `arena_slab_alloc` 申请一个新的 slab，保存到 `fresh_slab` 中，然后继续上述流程。

- 展开查看完整代码。理解这个函数后，就能基本掌握逻辑层的分配流程。

    ```cpp
    void arena_cache_bin_fill_small(tsdn_t *tsdn,
                                    arena_t *arena,
                                    cache_bin_t *cache_bin,
                                    cache_bin_info_t *cache_bin_info,
                                    szind_t binind,
                                    const unsigned nfill) {
        assert(cache_bin_ncached_get_local(cache_bin, cache_bin_info) == 0);

        const bin_info_t *bin_info = &bin_infos[binind];

        CACHE_BIN_PTR_ARRAY_DECLARE(ptrs, nfill);
        cache_bin_init_ptr_array_for_fill(cache_bin, cache_bin_info, &ptrs, nfill);
        /*
         * Bin-local resources are used first: 1) bin->slabcur, and 2) nonfull
         * slabs.  After both are exhausted, new slabs will be allocated through
         * arena_slab_alloc().
         *
         * Bin lock is only taken / released right before / after the while(...)
         * refill loop, with new slab allocation (which has its own locking)
         * kept outside of the loop.  This setup facilitates flat combining, at
         * the cost of the nested loop (through goto label_refill).
         *
         * To optimize for cases with contention and limited resources
         * (e.g. hugepage-backed or non-overcommit arenas), each fill-iteration
         * gets one chance of slab_alloc, and a retry of bin local resources
         * after the slab allocation (regardless if slab_alloc failed, because
         * the bin lock is dropped during the slab allocation).
         *
         * In other words, new slab allocation is allowed, as long as there was
         * progress since the previous slab_alloc.  This is tracked with
         * made_progress below, initialized to true to jump start the first
         * iteration.
         *
         * In other words (again), the loop will only terminate early (i.e. stop
         * with filled < nfill) after going through the three steps: a) bin
         * local exhausted, b) unlock and slab_alloc returns null, c) re-lock
         * and bin local fails again.
         */
        bool made_progress = true;
        edata_t *fresh_slab = NULL;
        bool alloc_and_retry = false;
        unsigned filled = 0;
        unsigned binshard;
        bin_t *bin = arena_bin_choose(tsdn, arena, binind, &binshard);

    label_refill:
        malloc_mutex_lock(tsdn, &bin->lock);

        while (filled < nfill) {
            /* Try batch-fill from slabcur first. */
            edata_t *slabcur = bin->slabcur;
            if (slabcur != NULL && edata_nfree_get(slabcur) > 0) {
                unsigned tofill = nfill - filled;
                unsigned nfree = edata_nfree_get(slabcur);
                unsigned cnt = tofill < nfree ? tofill : nfree;

                arena_slab_reg_alloc_batch(slabcur, bin_info, cnt, &ptrs.ptr[filled]);
                made_progress = true;
                filled += cnt;
                continue;
            }
            /* Next try refilling slabcur from nonfull slabs. */
            if (!arena_bin_refill_slabcur_no_fresh_slab(tsdn, arena, bin)) {
                assert(bin->slabcur != NULL);
                continue;
            }

            /* Then see if a new slab was reserved already. */
            if (fresh_slab != NULL) {
                arena_bin_refill_slabcur_with_fresh_slab(tsdn, arena, bin, binind, fresh_slab);
                assert(bin->slabcur != NULL);
                fresh_slab = NULL;
                continue;
            }

            /* Try slab_alloc if made progress (or never did slab_alloc). */
            if (made_progress) {
                assert(bin->slabcur == NULL);
                assert(fresh_slab == NULL);
                alloc_and_retry = true;
                /* Alloc a new slab then come back. */
                break;
            }

            /* OOM. */

            assert(fresh_slab == NULL);
            assert(!alloc_and_retry);
            break;
        } /* while (filled < nfill) loop. */

        if (config_stats && !alloc_and_retry) {
            bin->stats.nmalloc += filled;
            bin->stats.nrequests += cache_bin->tstats.nrequests;
            bin->stats.curregs += filled;
            bin->stats.nfills++;
            cache_bin->tstats.nrequests = 0;
        }

        malloc_mutex_unlock(tsdn, &bin->lock);

        if (alloc_and_retry) {
            assert(fresh_slab == NULL);
            assert(filled < nfill);
            assert(made_progress);

            fresh_slab = arena_slab_alloc(tsdn, arena, binind, binshard, bin_info);
            /* fresh_slab NULL case handled in the for loop. */

            alloc_and_retry = false;
            made_progress = false;
            goto label_refill;
        }
        assert(filled == nfill || (fresh_slab == NULL && !made_progress));

        /* Release if allocated but not used. */
        if (fresh_slab != NULL) {
            assert(edata_nfree_get(fresh_slab) == bin_info->nregs);
            arena_slab_dalloc(tsdn, arena, fresh_slab);
            fresh_slab = NULL;
        }

        cache_bin_finish_fill(cache_bin, cache_bin_info, &ptrs, filled);
        arena_decay_tick(tsdn, arena);
    }
    ```


- 下面的代码尝试从 `slabs_nonfull` 堆顶取出一个仍有空闲 region 的 slab，并将其设置为 `slabcur`。

  ```cpp
  static bool arena_bin_refill_slabcur_no_fresh_slab(tsdn_t *tsdn, arena_t *arena, bin_t *bin) {
      malloc_mutex_assert_owner(tsdn, &bin->lock);
      /* Only called after arena_slab_reg_alloc[_batch] failed. */
      assert(bin->slabcur == NULL || edata_nfree_get(bin->slabcur) == 0);

      if (bin->slabcur != NULL) {
          arena_bin_slabs_full_insert(arena, bin, bin->slabcur);
      }

      /* Look for a usable slab. */
      bin->slabcur = arena_bin_slabs_nonfull_tryget(bin);
      assert(bin->slabcur == NULL || edata_nfree_get(bin->slabcur) > 0);

      return (bin->slabcur == NULL);
  }

  static edata_t *arena_bin_slabs_nonfull_tryget(bin_t *bin) {
      edata_t *slab = edata_heap_remove_first(&bin->slabs_nonfull);
      if (slab == NULL) {
          return NULL;
      }
      if (config_stats) {
          bin->stats.reslabs++;
          bin->stats.nonfull_slabs--;
      }
      return slab;
  }
  ```

- 下面是分配新 slab 的代码，最终会调用 `pa_alloc`。PA 是 page allocator 的缩写，相关接口见 `pa.h`，这部分留到下一篇文章再展开。

  ```cpp
  static edata_t *arena_slab_alloc(tsdn_t *tsdn,
                                   arena_t *arena,
                                   szind_t binind,
                                   unsigned binshard,
                                   const bin_info_t *bin_info) {
      bool deferred_work_generated = false;
      witness_assert_depth_to_rank(tsdn_witness_tsdp_get(tsdn), WITNESS_RANK_CORE, 0);

      bool guarded = san_slab_extent_decide_guard(tsdn, arena_get_ehooks(arena));
      edata_t *slab = pa_alloc(tsdn,
                               &arena->pa_shard,
                               bin_info->slab_size,
                               /* alignment */ PAGE,
                               /* slab */ true,
                               /* szind */ binind,
                               /* zero */ false,
                               guarded,
                               &deferred_work_generated);

      if (deferred_work_generated) {
          arena_handle_deferred_work(tsdn, arena);
      }

      if (slab == NULL) {
          return NULL;
      }
      assert(edata_slab_get(slab));

      /* Initialize slab internals. */
      slab_data_t *slab_data = edata_slab_data_get(slab);
      edata_nfree_binshard_set(slab, bin_info->nregs, binshard);
      bitmap_init(slab_data->bitmap, &bin_info->bitmap_info, false);

      return slab;
  }
  ```

- 下面的代码将 `fresh_slab` 设置为 `slabcur`，供下一轮循环分配 region。

  ```cpp
  static void arena_bin_refill_slabcur_with_fresh_slab(
          tsdn_t *tsdn, arena_t *arena, bin_t *bin, szind_t binind, edata_t *fresh_slab) {
      malloc_mutex_assert_owner(tsdn, &bin->lock);
      /* Only called after slabcur and nonfull both failed. */
      assert(bin->slabcur == NULL);
      assert(edata_heap_first(&bin->slabs_nonfull) == NULL);
      assert(fresh_slab != NULL);

      /* A new slab from arena_slab_alloc() */
      assert(edata_nfree_get(fresh_slab) == bin_infos[binind].nregs);
      if (config_stats) {
          bin->stats.nslabs++;
          bin->stats.curslabs++;
      }
      bin->slabcur = fresh_slab;
  }
  ```

## tcache_alloc_large

large 对象的分配流程和 `tcache_alloc_small` 非常类似，主要区别在于 cache bin 未命中后的处理方式。

1. 首先调用 `cache_bin_alloc`，尝试从当前线程的 tcache 中对应的 cache bin 分配对象，如果成功则直接返回。
2. 如果 cache bin 为空，则回退到 arena 进行分配：
    1. 通过 `arena_choose` 选择对应的 arena。
    2. 调用 `large_malloc` 为本次请求分配一个独立的 extent，直接返回对象指针，无需 refill。

由于 large 对象的分配成本较高，为了避免批量分配后未被使用造成的内存浪费，jemalloc 每次只分配一个 large 对象。large 对象对应的 cache bin 主要通过释放时缓存对象指针来实现复用。

与 small 对象不同，large 对象在 cache bin 未命中时不会触发批量 refill。考虑到 large 对象占用的内存较多，预先分配多个对象可能造成较大的内存浪费，因此 jemalloc 每次只分配一个 large 对象。

那么，large 对象对应的 cache bin 是如何得到补充的？当用户释放一个符合缓存条件的 large 对象时，jemalloc 可以将其指针放入对应的 cache bin，供后续分配复用。

前面已经介绍过缓存命中的流程，这里只看 `large_malloc` 的逻辑。它通过 `large_palloc` 申请非 slab extent，无需使用 arena 的 small bin 或 slab bitmap。

```cpp
void *large_malloc(tsdn_t *tsdn, arena_t *arena, size_t usize, bool zero) {
    assert(usize == sz_s2u(usize));

    return large_palloc(tsdn, arena, usize, CACHELINE, zero);
}

void *large_palloc(tsdn_t *tsdn, arena_t *arena, size_t usize, size_t alignment, bool zero) {
    size_t ausize;
    edata_t *edata;
    UNUSED bool idump JEMALLOC_CC_SILENCE_INIT(false);

    assert(!tsdn_null(tsdn) || arena != NULL);

    ausize = sz_sa2u(usize, alignment);
    if (unlikely(ausize == 0 || ausize > SC_LARGE_MAXCLASS)) {
        return NULL;
    }

    if (likely(!tsdn_null(tsdn))) {
        arena = arena_choose_maybe_huge(tsdn_tsd(tsdn), arena, usize);
    }
    if (unlikely(arena == NULL) ||
        (edata = arena_extent_alloc_large(tsdn, arena, usize, alignment, zero)) == NULL) {
        return NULL;
    }

    /* See comments in arena_bin_slabs_full_insert(). */
    if (!arena_is_auto(arena)) {
        /* Insert edata into large. */
        malloc_mutex_lock(tsdn, &arena->large_mtx);
        edata_list_active_append(&arena->large, edata);
        malloc_mutex_unlock(tsdn, &arena->large_mtx);
    }

    arena_decay_tick(tsdn, arena);
    return edata_addr_get(edata);
}
```

1. 通过 `arena_choose_maybe_huge` 确定对应的 arena。如果已经指定了 arena，则直接沿用。
2. 调用 `arena_extent_alloc_large`，最终通过 `pa_alloc` 获取一个独立的 extent，并返回描述该 extent 的 `edata_t`。
3. 如果当前 arena 是非自动创建的 arena，则调用 `edata_list_active_append`，将该 `edata` 添加到 `arena->large` 链表中，以便后续执行 `arena_reset` 等操作。
4. 通过 `edata_addr_get` 获取对象的内存地址并返回给用户。

至此可以看到，small 和 large 对象在底层都是通过 `pa_alloc` 获取 extent 的。区别在于，small 对象将 extent 作为 slab 使用，由 arena bin 管理，并在其中划分出多个 region 用于分配；而 large 对象独占一个 extent，无需经过 arena bin 进行管理。

## arena_malloc_hard

前面分别看了 small 和 large 对象的 tcache 路径。最后来看绕过 tcache、直接由 arena 分配的 `arena_malloc_hard`。它既处理 small 对象，也处理 large 对象。未启用 tcache、显式绕过缓存或请求超过缓存上限时，都可能进入这条路径。当前 small 对象对应的 cache bin 被禁用时，也会回退到这里。

```cpp
void *arena_malloc_hard(tsdn_t *tsdn, arena_t *arena, size_t size, szind_t ind, bool zero) {
    assert(!tsdn_null(tsdn) || arena != NULL);

    if (likely(!tsdn_null(tsdn))) {
        arena = arena_choose_maybe_huge(tsdn_tsd(tsdn), arena, size);
    }
    if (unlikely(arena == NULL)) {
        return NULL;
    }

    if (likely(size <= SC_SMALL_MAXCLASS)) {
        return arena_malloc_small(tsdn, arena, ind, zero);
    }
    return large_malloc(tsdn, arena, sz_index2size(ind), zero);
}
```

1. 首先通过 `arena_choose_maybe_huge` 确定对应的 arena。
2. 如果 `size` 小于等于 `SC_SMALL_MAXCLASS`，则调用 `arena_malloc_small` 进行分配，具体流程如下：
    1. 通过 `arena_bin_choose` 选择对应的 arena bin。
    2. 调用 `arena_bin_malloc_no_fresh_slab`，优先尝试从 `slabcur` 或 `slabs_nonfull` 中已有的 slab 分配一个 region。
    3. 如果没有可用的 slab，先释放 bin 锁，再调用 `arena_slab_alloc` 申请一个新的 slab，保存到 `fresh_slab` 中。
    4. 重新获取 bin 锁后，再次调用 `arena_bin_malloc_no_fresh_slab` 尝试分配。由于释放锁期间其他线程可能归还了对象，此时已有的 slab 可能重新具备可用空间。
    5. 如果重试成功，则回收未使用的 `fresh_slab`。
    6. 如果重试仍然失败，且 `fresh_slab` 为空，则返回分配失败。若有可用的 `fresh_slab`，则调用 `arena_bin_malloc_with_fresh_slab` 将其设置为 `slabcur`，再从中分配一个 region。
3. 否则调用 `large_malloc` 进行分配，具体流程与上一节相同，不再赘述。

`arena_malloc_small` 的分配流程和前面介绍的 `arena_cache_bin_fill_small` 非常类似。二者都会优先使用 arena bin 中已有的 slab，只有在没有可用空间时才申请新的 slab。区别在于，前者只分配一个 region 并直接返回给用户，后者则批量分配 region 用于 refill 对应的 cache bin。

```cpp
static void *arena_malloc_small(tsdn_t *tsdn, arena_t *arena, szind_t binind, bool zero) {
    assert(binind < SC_NBINS);
    const bin_info_t *bin_info = &bin_infos[binind];
    size_t usize = sz_index2size(binind);
    unsigned binshard;
    bin_t *bin = arena_bin_choose(tsdn, arena, binind, &binshard);

    malloc_mutex_lock(tsdn, &bin->lock);
    edata_t *fresh_slab = NULL;
    void *ret = arena_bin_malloc_no_fresh_slab(tsdn, arena, bin, binind);
    if (ret == NULL) {
        malloc_mutex_unlock(tsdn, &bin->lock);
        /******************************/
        fresh_slab = arena_slab_alloc(tsdn, arena, binind, binshard, bin_info);
        /********************************/
        malloc_mutex_lock(tsdn, &bin->lock);
        /* Retry since the lock was dropped. */
        ret = arena_bin_malloc_no_fresh_slab(tsdn, arena, bin, binind);
        if (ret == NULL) {
            if (fresh_slab == NULL) {
                /* OOM */
                malloc_mutex_unlock(tsdn, &bin->lock);
                return NULL;
            }
            ret = arena_bin_malloc_with_fresh_slab(tsdn, arena, bin, binind, fresh_slab);
            fresh_slab = NULL;
        }
    }
    if (config_stats) {
        bin->stats.nmalloc++;
        bin->stats.nrequests++;
        bin->stats.curregs++;
    }
    malloc_mutex_unlock(tsdn, &bin->lock);

    if (fresh_slab != NULL) {
        arena_slab_dalloc(tsdn, arena, fresh_slab);
    }
    if (zero) {
        memset(ret, 0, usize);
    }
    arena_decay_tick(tsdn, arena);

    return ret;
}
```

回过头来看，jemalloc 逻辑层的内存分配主要围绕 size class、tcache 和 arena 展开。

size class 将用户不同大小的内存请求归类到有限的几个档位。tcache 通过缓存各个 size class 的对象指针，使大部分常见的分配和释放操作可以在线程内部完成，减少多线程之间的锁竞争。

当 tcache 无法满足分配需求时，则由 arena 负责分配。对于 small 对象，arena 通过 bin 管理多个 slab，并以 region 为单位进行分配。对于 large 对象，arena 则为每个对象分配一个独立的 extent。

虽然 small 和 large 对象采用了不同的管理方式，但当它们需要新的 extent 时，最终都会调用 `pa_alloc`。

那么，`pa_alloc` 是如何获取内存的？归还给 page allocator 的 extent 又是如何被管理和复用的？jemalloc 在什么情况下会向操作系统申请或归还内存？

下一篇将继续分析 jemalloc 的页分配层。

## Reference

[jemalloc 5.3.0 深山老宅的博客](https://blog.csdn.net/zhaiminlove/category_12714422.html)

[jemalloc 5.3.0 源码总结](https://blog.csdn.net/qq_37517281/article/details/132760960)
