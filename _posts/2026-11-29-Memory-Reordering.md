---
layout: single
title: Memory reordering
date: 2026-11-30 00:00:00 +0800
categories: 学习 实践
tags: C++ Linux
---

前几天看了 Herb Sutter 在 C++ and Beyond 2012 的演讲《Atomic Weapons》，里面有提到内存操作的重排序，导致算法失效的问题。后来就结合之前看过的一些资料，整理了一下为什么会出现内存操作重排序，什么时候可以重排序，以及如何实际观察到重排序。

## Reordering Optimizations

写下一段程序时，我们很容易默认 CPU 会逐行执行它。但编译器的工作并不是把每一行代码原封不动地翻译成指令，CPU 也不是拿到一条指令、完整执行结束后才开始下一条。

![figure](<{{'/archive/MemoryReordering-0.png' | prepend: site.baseurl}}>)

编译器、CPU和 cache 都可能认为，执行另一个版本的程序会更快。这里的“另一个版本”不是说它们可以任意改变结果，而是指执行方式可以改变，只要最终仍满足程序应有的可观察语义。

比如下面这个单线程函数，假设 `A`、`B` 是两个普通整数：

```cpp
int A, B;

void foo() {
    A = B + 1;
    B = 0;
}
```

编译器可以先保存 `B` 的旧值，然后提前执行 `B = 0`，最后才写入 `A`：

```cpp
void foo() {
    int oldB = B;
    B = 0;
    A = oldB + 1;
}
```

对没有其他观察者的这段代码而言，结果没有改变，但两次写入的顺序已经不同。编译器还可能进行公共子表达式消除、寄存器分配，或者直接删除没有可观察效果的访问。

优化也不仅发生在编译时，即使生成的指令顺序和源代码完全相同，CPU 仍可能通过乱序执行、推测执行、预取等机制重叠处理指令；store buffer 和多级 cache 则会影响写入什么时候能被其他 CPU 观察到。所有这些层次的优化，都满足一条基本规则：不修改单线程程序的行为。

> From [Memory Ordering at Compile Time](https://preshing.com/20120625/memory-ordering-at-compile-time/):
The cardinal rule of memory reordering, which is universally followed by compiler developers and CPU vendors, could be phrased as follows: *Thou shalt not modify the behavior of a single-threaded program.*
>

![figure](<{{'/archive/MemoryReordering-1.png' | prepend: site.baseurl}}>)

可以把这条路径简单理解为：

```
Source code
    ↓ 编译器：重排、消除、合并访问等
Machine code
    ↓ CPU：乱序、推测、预取等
Memory subsystem
    ↓ store buffer、cache、缓存一致性协议等
Observable results
```

需要注意，这几个层面的边界不是严格分开的，比如 Store Buffer 通常就是 CPU 的一部分。

对单线程而言，许多优化都无法被程序自身分辨出来。但在多线程中，一个线程可能正在观察另一个线程写入的数据，原本隐藏的访问顺序就成了正确性的一部分。下面先介绍最符合我们按源码顺序理解程序的直觉的一种模型：Sequential Consistency。

## Sequential Consistency

![figure](<{{'/archive/MemoryReordering-2.png' | prepend: site.baseurl}}>)

Sequential Consistency，简称 SC，通常译为顺序一致性。Lamport 在 1979 年给出的定义，可以理解为：

> 一次执行的结果，应当等价于所有线程的操作按某个全局顺序交错执行，并且每个线程的操作在这个顺序中，仍然保持该线程的程序顺序。每次读取取得这个全局顺序中，该对象最近一次写入的值。
>

假设两个线程分别执行如下操作：

```
线程 A：A1 → A2
线程 B：B1 → B2
```

SC 不要求 A 一定先运行，也不要求两个线程轮流执行。下面的操作顺序都是可能的：

```
A1 → A2 → B1 → B2
A1 → B1 → A2 → B2
B1 → A1 → B2 → A2
```

但不能出现 `A2` 排在 `A1` 之前，或者 `B2` 排在 `B1` 之前。这里强调的是“执行结果等价于某个这样的交错”，而不是要求所有 CPU 在物理上串行执行。内部仍然可以有流水线、推测和乱序，只要不能让程序观察到违反这种模型的结果。

![figure](<{{'/archive/MemoryReordering-3.png' | prepend: site.baseurl}}>)

我们结合一个例子来理解一下 Sequential Consistency，下图是 Dekker-Peterson 算法的一个片段，本质上就是简化版的互斥锁。`flag1` 和 `flag2` 初始为 `0`，上锁的流程是每个线程先设置自己的 flag，再检查对方的 flag。如果读到 `0`，也就意味着当前线程进入 critical section，否则出现了冲突。

![figure](<{{'/archive/MemoryReordering-4.png' | prepend: site.baseurl}}>)

由于每次检查对方 flag 之前，自己的 flag 已经被设置为 `1`，因此在 SC 下，不可能两个线程都读到 `0`。这个断言成立的条件是：“先写自己的 flag，再读对方 flag”。而从编译器的视角看来，这两个 flag 的读写都是原子的，也没有提供任何排序约束，可以进行指令重排。即“先读对方 flag，再写自己的 flag“，导致算法失效。

> “写自己，读对方”这个形式会贯穿整篇文章。由于 `flag1` 和 `flag2` 是不同地址，Store Buffer 中写入的 `flag1` 不会自动影响对 `flag2` 的读取。而如果 A 再次读取自己刚写入的 `flag1`，硬件必须处理这个同地址依赖，从待提交的写入中取得值。
>

如果再退一步，假设编译器完全不重排指令，所有指令也都按代码顺序执行，转而引入另一种优化：每个 CPU 都有自己的 Store Buffer，其作用是暂存写入，CPU 不必等到写入全局可见，就可以继续执行后续操作。此时 Dekker-Peterson 算法还能保证成立吗？

> 写入全局可见不等于写入主内存。写入可以仍然保存在某个 CPU 的 cache 中，由缓存一致性机制提供给其他 CPU。
>

![figure](<{{'/archive/MemoryReordering-5.png' | prepend: site.baseurl}}>)

答案是否定的，参照下面的流程：

| 步骤 | Processor 1 | Processor 2 |
| --- | --- | --- |
| 1 | `flag1 = 1` 进入 A 的 store buffer，尚未全局可见 |  |
| 2 |  | `flag2 = 1` 进入 B 的 store buffer，尚未全局可见 |
| 3 | 读取 `flag2`，得到旧值 `0` |  |
| 4 |  | 读取 `flag1`，得到旧值 `0` |
| 5 | 进入 critical section | 进入 critical section |

仅引入 Store Buffer 这一种优化，仍然导致了算法失效。虽然指令仍按先写自身 flag，后读对方 flag 的顺序执行，但写入尚未全局可见时，读取已经完成。其可观察效果，就像源码中的两次访问交换了顺序：

```cpp
先读取 flag2
再写入 flag1 = 1
随后根据刚才读取的值决定是否进入临界区
```

换而言之，虽然 Store Buffer 并没有改变指令顺序，但它延迟了写入的可见性，使两个线程都读到了对方 flag 的旧值。也可以理解为源码中“先写自己的 flag，再读对方 flag”的顺序***仿佛***被颠倒了。

到这我们总结一下，编译器、CPU、Cache 的各类优化，都是在不改变单线程可观测行为的前提下，尽可能提升执行效率。但在多线程环境中，这些优化可能改变其他线程观察到的内存读写顺序，而无论重排序来自哪个层面，都可以理解为源码中的读写顺序***仿佛***发生了变化。

![figure](<{{'/archive/MemoryReordering-6.png' | prepend: site.baseurl}}>)

## Acquire and Release Semantics

前面的例子说明，仅保证每次读写是原子的，还不足以保证互斥成立，读写之间的顺序同样重要。我们需要告诉编译器和 CPU，哪些内存访问顺序必须保留。C++ 可以通过 mutex 或原子操作的 `memory_order` 表达这些要求。下面会先从熟悉的 mutex 入手，介绍它在加锁和解锁时分别提供的 Acquire 和 Release 语义，再看这些语义如何应用到原子操作上。

mutex 保护的代码段称为 critical section。加锁具有 Acquire 语义，解锁具有 Release 语义：

```cpp
mut.lock();    // acquire
x = 42;        // critical section
mut.unlock();  // release
```

这两个边界约束了访问的移动方向：不能把受保护的访问移到加锁之前或解锁之后。

![figure](<{{'/archive/MemoryReordering-7.png' | prepend: site.baseurl}}>)

反过来，在数据依赖和其他程序语义允许时，锁外的普通内存访问可以移进临界区。

![figure](<{{'/archive/MemoryReordering-8.png' | prepend: site.baseurl}}>)

> `z` 不能移出的原因很简单，原始代码中隐含了如果观察到了 `y` 为 `universe`，那么此时 `x` 一定为 `life` ，而把 `z` 移出 critical section 之后，显然不再满足。
>

这种“不能移出、可以移入”的方向性，正是 Acquire / Release 单向约束的直观体现。[Acquire and Release Semantics](https://preshing.com/20120913/acquire-and-release-semantics/) 是这么定义 Acquire 和 Release 的语义的：

- ***Acquire semantics** is a property that can only apply to operations that **read** from shared memory, whether they are read-modify-write operations or plain loads. The operation is then considered a **read-acquire**. Acquire semantics prevent memory reordering of the read-acquire with any read or write operation that **follows** it in program order.*
- ***Release semantics** is a property that can only apply to operations that **write** to shared memory, whether they are read-modify-write operations or plain stores. The operation is then considered a **write-release**. Release semantics prevent memory reordering of the write-release with any read or write operation that **precedes** it in program order.*

![figure](<{{'/archive/MemoryReordering-9.png' | prepend: site.baseurl}}>)

因此，Acquire 和 Release 是 **one-way barriers**：

- 普通内存访问可以从 Acquire 之前移到 Acquire 之后，反之不行。
- 普通内存访问可以从 Release 之后移到 Release 之前，反之不行。

### memory_order_acquire & memory_order_release

前面介绍了 mutex 的对应语义。而对于原子变量，C++ 则通过不同的 `memory_order` 指定操作的排序约束和同步语义，不同的 `memory_order` 提供了不同强弱的约定。而编译器、CPU 和 cache 的任何优化都会遵守这份约定，以保证程序实际执行的可观测效果和 `memory_order` 要求一致。

具体来说，指定 `memory_order_release` 的 store 具有 Release 语义，指定 `memory_order_acquire` 的 load 具有 Acquire 语义。

注意前面提到的单向约束不禁止不同对象上的 release store → acquire load 重排序（后面简称为 store-load 重排序）。这种重排序可能导致不满足 Sequential consistency 的结果。举例如下，`x` 和 `y` 都是原子变量，初始值都是 0：

```cpp
std::atomic<int> x{0}, y{0};

// 线程 A
x.store(1, std::memory_order_release);  // A1
r1 = y.load(std::memory_order_acquire); // A2

// 线程 B
y.store(1, std::memory_order_release);  // B1
r2 = x.load(std::memory_order_acquire); // B2
```

每个线程都先写一个变量，再读另一个变量。如果允许这两个语句重排序，此时就可能观察到 `r1 == 0 && r2 == 0`，文章的实验部分中，可以使用代码实际去观察这一现象。

```cpp
A 读取 y，得到 0
B 读取 x，得到 0
A 写入 x = 1
B 写入 y = 1
```

Again，这里不一定需要真的发生代码上的重排序，就像前面 Store Buffer 的例子一样，任何层面的重排序优化，都可以理解为源码中的读写顺序***仿佛***发生了变化。

> `memory_order_acquire` 并不保证读到对方最新的 `memory_order_release` 写入。只有 acquire 读取到同一原子对象上相应 release 发布的值时，才建立对应的跨线程同步关系。具体原理这里不展开，可以参考 [The Synchronizes-With Relation](https://preshing.com/20130823/the-synchronizes-with-relation/)。
>

### memory_order_seq_cst

上面例子中，如果全部换成 `memory_order_seq_cst`，此时原子变量的操作能保证满足 Sequential consistency，也就是要求这四个操作能排成一个全局顺序，且全局顺序满足每个线程中的代码顺序。

> 可以理解为 `memory_order_seq_cst` 是 C++ 提供，让原子变量操作满足 Sequential consistency 的机制。
>

```cpp
// 线程 A
x.store(1, std::memory_order_seq_cst);  // A1
r1 = y.load(std::memory_order_seq_cst); // A2

// 线程 B
y.store(1, std::memory_order_seq_cst);  // B1
r2 = x.load(std::memory_order_seq_cst); // B2
```

在 Sequential consistency 下，不可能出现 `r1 == 0 && r2 == 0`。具体证明如下，`<` 代表 “在全序中先于”。如果 `r1 == 0 && r2 == 0`，则需要：

```cpp
A2 < B1   // A读到 y=0，因此A2必须在B1之前
B2 < A1   // B读到 x=0，因此B2必须在A1之前
```

而 Sequential consistency 下，单个线程之内操作满足代码顺序，即：

```cpp
A1 < A2
B1 < B2
```

拼出来的序列会得到 `A1 < A2 < B1 < B2 < A1`，形成了一个环，无法构成全序。即 `r1 == 0 && r2 == 0` 对应的内存操作顺序不满足 Sequential consistency。

因此，在 Sequential consistency 下，Acquire/Release barrier 的 reorder 规则为：

- 可以把普通内存访问从 acquire barrier 之前挪到 acquire barrier 之后，反之不行
- 可以把普通内存访问从 release barrier 之后挪到 release barrier 之前，反之不行
- 如果会破坏 Sequential consistency，则不能把 release barrier 挪到 acquire barrier 之后

当使用 `memory_order_seq_cst` 时，在代码编译以及执行的任意层面，必须确保最终的可观察结果满足 Sequential consistency。对于每个线程中先 store、后 load 的两个原子变量操作，它们在 Sequential consistency 的全序中的顺序必须与代码顺序一致。

具体来说，编译器和硬件必须共同提供保足够的 store-load 排序约束，使全序结果满足 Sequential consistency。我们以下面的代码为例，编译器常用的约束方法有：

```cpp
x.store(1, std::memory_order_seq_cst);
r1 = y.load(std::memory_order_seq_cst);
```

1. 在 x86 上，可以通过 `MFENCE`，避免 release-acquire reorder。这里的 `MFENCE` 保证 fence 之前的内存读写操作，比 fence 之后的内存读写，更早达到全局可见。即不能让前面的 `x = 1` 还滞留在 store buffer 中时，后续的读 `y` 已经完成。

    ```nasm
    mov  dword ptr [x], 1
    mfence
    mov  eax, dword ptr [y]
    ```

2. 内存操作数形式的 `xchg` 实现 SC store

    ```nasm
    mov  eax, 1
    xchg dword ptr [x], eax
    mov  eax, dword ptr [y]
    ```


## Experiment

我们可以用一段可运行的代码来观察原子变量的内存操作的重排序，以及如何防止重排序。代码源于 [Memory Reordering Caught in the Act](https://preshing.com/20120515/memory-reordering-caught-in-the-act/) 这篇博客，由于博客发表时间比较早，因此做了一些改动。主要改动是使用 C++ 原子变量，并增加几种内存序和屏障模式，支持 Linux 和 Macos，完整代码附在文章最后。

下面介绍一下核心逻辑，被测代码始终围绕下面两组“写自己，读对方”操作展开：

```cpp
// 线程 A                        // 线程 B
X.store(1, /* order */);        Y.store(1, /* order */);
r1 = Y.load(/* order */);       r2 = X.load(/* order */);
```

每一轮只做四件事：

1. 主线程把 `X/Y` 两个 `std::atomic<int>` 重置为 `0`。
2. 两个工作线程分别执行“写自己、读对方”。
3. 主线程等待两个工作线程完成这一轮。
4. 检查 `r1/r2`，如果 `r1 == 0 && r2 == 0` 则打印相应日志，证明观察到了 store-load 重排序 ，然后进入下一轮。

由于只有出现了 store-load 重排序时，才可能观察到 `r1 == 0 && r2 == 0`，所以上述操作需要重复多轮，完整代码中会由信号量负责协调每轮开始和结束，以及两个线程在执行对应操作前会有随机延迟。

```cpp
    // Repeat the experiment ad infinitum
    int detected = 0;
    for (int iterations = 1; iterations < MAX_ITER; iterations++) {
        // Reset X and Y
        X.store(0, std::memory_order_relaxed);
        Y.store(0, std::memory_order_relaxed);
        // Signal both threads
        sem_post(&beginSema1);
        sem_post(&beginSema2);
        // Wait for both threads
        sem_wait(&endSema);
        sem_wait(&endSema);
        // Check if there was a simultaneous reorder
        if (r1 == 0 && r2 == 0) {
            detected++;
            printf("%d reorders detected after %d iterations\n", detected, iterations);
        }
    }
```

示例代码提供了几种模式，我们看一下不同 `memory_order` 到底会不会观察到 `r1 == 0 && r2 == 0`。

| 模式 | 实现方式 | 能否观察到 `r1 == 0 && r2 == 0` |
| --- | --- | --- |
| `acq-rel` | store 使用 release，load 使用 acquire | 能 |
| `seq-cst` | store/load 全部使用 seq_cst | 不能 |
| `acq-rel-cpu-affinity` | 使用 release/acquire，将两个线程绑定到同一个逻辑 CPU | Linux/x86 上通常不再观察到，但不是 C++ 的可移植排序保证 |
| `acq-rel-thread-fence` | 两个线程都在 store/load 之间加入 `atomic_thread_fence(seq_cst)` | 不能 |
| `acq-rel-memory-fence` | 两个线程都在 store/load 之间加入 `asm volatile("mfence" ::: "memory")` | 不能 |
| `acq-rel-compiler-barrier` | 两个线程都在 store/load 之间加入 `asm volatile("" ::: "memory")` | 能 |
1. 使用 `memory_order_acquire` + `memory_order_release`

    ```cpp
    // 线程 A
    X.store(1, std::memory_order_release);
    r1 = Y.load(std::memory_order_acquire);

    // 线程 B
    Y.store(1, std::memory_order_release);
    r2 = X.load(std::memory_order_acquire);
    ```

    这就是之前分析过的例子，在我的 Mac 上实际也能观察到 store-load 重排序，导致 `r1 == 0 && r2 == 0`：

    ```
    ./a.out acq-rel
    1 reorders detected after 132979 iterations
    2 reorders detected after 516765 iterations
    3 reorders detected after 1139731 iterations
    4 reorders detected after 1380693 iterations
    5 reorders detected after 2256481 iterations
    6 reorders detected after 2440504 iterations
    7 reorders detected after 2440536 iterations
    ```

2. 使用 `memory_order_seq_cst`，如之前的分析，此时由于禁止了 store-load 重排序，不会观察到 `r1 == 0 && r2 == 0`。

    ```cpp
    // 线程 A
    X.store(1, std::memory_order_seq_cst);
    r1 = Y.load(std::memory_order_seq_cst);

    // 线程 B
    Y.store(1, std::memory_order_seq_cst);
    r2 = X.load(std::memory_order_seq_cst);
    ```

3. 使用 `memory_order_acquire` + `memory_order_release`，但把两个线程绑定到同一个 CPU 执行。（这个模式只能在 Linux 上运行）

    ```cpp
    CPU_ZERO(&cpus);
    CPU_SET(cpu, &cpus);
    pthread_setaffinity_np(thread1, sizeof(cpus), &cpus);
    pthread_setaffinity_np(thread2, sizeof(cpus), &cpus);
    ```

    由于两个线程轮流在同一个 CPU 上运行，Store Buffer 中缓存的写入不再能被忽略。比如 A 已经写 `X=1`，随后切换到 B，B 读取 `X` 时必须正确处理这个 CPU 此前的写入，不能仅因为写入还在 Store Buffer 中就当作不存在。

4. 使用 `atomic_thread_fence`

    ```cpp
    // 线程 A
    X.store(1, std::memory_order_release);
    std::atomic_thread_fence(std::memory_order_seq_cst);
    r1 = Y.load(std::memory_order_acquire);

    // 线程 B
    Y.store(1, std::memory_order_release);
    std::atomic_thread_fence(std::memory_order_seq_cst);
    r2 = X.load(std::memory_order_acquire);
    ```

    这里 store/load 仍使用 release/acquire，但两个线程都在中间加入 SC fence。在 x86 上，`atomic_thread_fence(seq_cst)` 可以通过 `mfence` 或具有足够排序约束的其他指令实现，保证不会出现 store-load 重排序。

5. memory barrier

    ```cpp
    // 线程 A
    X.store(1, std::memory_order_release);
    asm volatile("mfence" ::: "memory");
    r1 = Y.load(std::memory_order_acquire);

    // 线程 B
    Y.store(1, std::memory_order_release);
    asm volatile("mfence" ::: "memory");
    r2 = X.load(std::memory_order_acquire);
    ```

    `mfence` 提供包含 store-load 在内的硬件排序保证，`"memory"` 则告知编译器这里可能访问内存，限制跨越该位置的内存访问优化。两者结合，才能同时表达编译器和硬件两层要求。

6. compiler barrier

    ```cpp
    // 线程 A
    X.store(1, std::memory_order_release);
    asm volatile("" ::: "memory");
    r1 = Y.load(std::memory_order_acquire);

    // 线程 B
    Y.store(1, std::memory_order_release);
    asm volatile("" ::: "memory");
    r2 = X.load(std::memory_order_acquire);
    ```

    如果不提供 mfence，只提供编译器屏障，此时就和前文只引入 Store Buffer 的示例一样，也可能会观察到 `r1 == 0 && r2 == 0`。

    ```
    ./a.out acq-rel-compiler-barrier
    1 reorders detected after 1150 iterations
    2 reorders detected after 1441 iterations
    3 reorders detected after 1896 iterations
    4 reorders detected after 2235 iterations
    5 reorders detected after 2269 iterations
    6 reorders detected after 2714 iterations
    7 reorders detected after 2891 iterations
    8 reorders detected after 3061 iterations
    9 reorders detected after 3114 iterations
    10 reorders detected after 3374 iterations
    ...
    ```


## Reference

- [Herb Sutter — C++ and Beyond 2012: atomic Weapons, Part 1](https://www.youtube.com/watch?v=A8eCGOqgvH4)
- [Preshing — Memory Reordering Caught in the Act](https://preshing.com/20120515/memory-reordering-caught-in-the-act/)
- [Preshing — Memory Ordering at Compile Time](https://preshing.com/20120625/memory-ordering-at-compile-time/)
- [Preshing — Memory Barriers Are Like Source Control Operations](https://preshing.com/20120710/memory-barriers-are-like-source-control-operations/)
- [Preshing — Acquire and Release Semantics](https://preshing.com/20120913/acquire-and-release-semantics/)

## Appendix

完整代码如下

```cpp
/* This file comes from http://preshing.com, a personal blog of Preshing.
 * It is modified to support MacOS
 */

#if defined(__linux__) && !defined(_GNU_SOURCE)
#define _GNU_SOURCE
#endif

#include <atomic>
#include <pthread.h>
#include <stdio.h>
#include <string.h>

#if defined(__APPLE__)
#include <dispatch/dispatch.h>
#elif defined(__linux__)
#include <semaphore.h>
#endif

// Usage: ./memory_reordering_atomic MODE
// MODE: acq-rel | seq-cst | acq-rel-cpu-affinity |
//       acq-rel-thread-fence | acq-rel-memory-fence | acq-rel-compiler-barrier
// acq-rel-memory-fence uses x86/x86-64 mfence.

#define MAX_ITER 3000000

#if defined(__linux__)
#include <sched.h>
#endif

#if defined(__linux__)
#define sem_t sem_t
#define sem_init(x, y, z) sem_init(x, y, z)
#define sem_wait(x) sem_wait(x)
#define sem_post(x) sem_post(x)
#elif defined(__APPLE__)
#define sem_t dispatch_semaphore_t
#define sem_init(x, y, z)                    \
    do {                                     \
        *(x) = dispatch_semaphore_create(z); \
    } while (0);
#define sem_wait(x) dispatch_semaphore_wait(*(x), DISPATCH_TIME_FOREVER);
#define sem_post(x) dispatch_semaphore_signal(*(x))
#define sem_destroy(x) dispatch_release(x)
#endif

//-------------------------------------
//  MersenneTwister
//  A thread-safe random number generator with good randomness
//  in a small number of instructions. We'll use it to introduce
//  random timing delays.
//-------------------------------------
#define MT_IA 397
#define MT_LEN 624

class MersenneTwister {
    unsigned int m_buffer[MT_LEN];
    int m_index;

public:
    MersenneTwister(unsigned int seed);
    // Preserve the original noinline random-delay function:
    unsigned int integer() __attribute__((noinline));
};

MersenneTwister::MersenneTwister(unsigned int seed) {
    // Initialize by filling with the seed, then iterating
    // the algorithm a bunch of times to shuffle things up.
    for (int i = 0; i < MT_LEN; i++) m_buffer[i] = seed;
    m_index = 0;
    for (int i = 0; i < MT_LEN * 100; i++) integer();
}

unsigned int MersenneTwister::integer() {
    // Indices
    int i = m_index;
    int i2 = m_index + 1;
    if (i2 >= MT_LEN) i2 = 0;  // wrap-around
    int j = m_index + MT_IA;
    if (j >= MT_LEN) j -= MT_LEN;  // wrap-around

    // Twist
    unsigned int s = (m_buffer[i] & 0x80000000) | (m_buffer[i2] & 0x7fffffff);
    unsigned int r = m_buffer[j] ^ (s >> 1) ^ ((s & 1) * 0x9908B0DF);
    m_buffer[m_index] = r;
    m_index = i2;

    // Swizzle
    r ^= (r >> 11);
    r ^= (r << 7) & 0x9d2c5680UL;
    r ^= (r << 15) & 0xefc60000UL;
    r ^= (r >> 18);
    return r;
}

//-------------------------------------
//  Main program, as decribed in the post
//-------------------------------------

sem_t beginSema1;
sem_t beginSema2;
sem_t endSema;

std::atomic<int> X{0}, Y{0};
int r1, r2;
enum class Mode { AcqRel, SeqCst, CpuAffinity, ThreadFence, MemoryFence, CompilerBarrier };
Mode mode = Mode::AcqRel;  // Set before starting threads; never modified afterward.

void* thread1Func(void*) {
    MersenneTwister random(1);
    for (;;) {
        sem_wait(&beginSema1);
        while (random.integer() % 8 != 0) {
        }  // Random delay

        // ----- THE TRANSACTION! -----
        switch (mode) {
        case Mode::AcqRel:
            X.store(1, std::memory_order_release);
            r1 = Y.load(std::memory_order_acquire);
            break;
        case Mode::SeqCst:
            X.store(1, std::memory_order_seq_cst);
            r1 = Y.load(std::memory_order_seq_cst);
            break;
        case Mode::CpuAffinity:
            X.store(1, std::memory_order_release);
            r1 = Y.load(std::memory_order_acquire);
            break;
        case Mode::ThreadFence:
            X.store(1, std::memory_order_release);
            std::atomic_thread_fence(std::memory_order_seq_cst);
            r1 = Y.load(std::memory_order_acquire);
            break;
        case Mode::MemoryFence:
            X.store(1, std::memory_order_release);
#if defined(__x86_64__) || defined(__i386__)
            asm volatile("mfence" ::: "memory");
#endif
            r1 = Y.load(std::memory_order_acquire);
            break;
        case Mode::CompilerBarrier:
            X.store(1, std::memory_order_release);
            // Compiler barrier only: no CPU fence; both-zero remains allowed.
            asm volatile("" ::: "memory");
            r1 = Y.load(std::memory_order_acquire);
            break;
        }

        sem_post(&endSema);
    }
    return NULL;  // Never returns
};

void* thread2Func(void*) {
    MersenneTwister random(2);
    for (;;) {
        sem_wait(&beginSema2);
        while (random.integer() % 8 != 0) {
        }  // Random delay

        // ----- THE TRANSACTION! -----
        switch (mode) {
        case Mode::AcqRel:
            Y.store(1, std::memory_order_release);
            r2 = X.load(std::memory_order_acquire);
            break;
        case Mode::SeqCst:
            Y.store(1, std::memory_order_seq_cst);
            r2 = X.load(std::memory_order_seq_cst);
            break;
        case Mode::CpuAffinity:
            Y.store(1, std::memory_order_release);
            r2 = X.load(std::memory_order_acquire);
            break;
        case Mode::ThreadFence:
            Y.store(1, std::memory_order_release);
            std::atomic_thread_fence(std::memory_order_seq_cst);
            r2 = X.load(std::memory_order_acquire);
            break;
        case Mode::MemoryFence:
            Y.store(1, std::memory_order_release);
#if defined(__x86_64__) || defined(__i386__)
            asm volatile("mfence" ::: "memory");
#endif
            r2 = X.load(std::memory_order_acquire);
            break;
        case Mode::CompilerBarrier:
            Y.store(1, std::memory_order_release);
            // Compiler barrier only: no CPU fence; both-zero remains allowed.
            asm volatile("" ::: "memory");
            r2 = X.load(std::memory_order_acquire);
            break;
        }

        sem_post(&endSema);
    }
    return NULL;  // Never returns
};

int main(int argc, char** argv) {
    const char* modes[] = {
        "acq-rel", "seq-cst", "acq-rel-cpu-affinity",
        "acq-rel-thread-fence", "acq-rel-memory-fence", "acq-rel-compiler-barrier"
    };
    int selected = -1;
    if (argc == 2) {
        for (int i = 0; i < static_cast<int>(sizeof(modes) / sizeof(modes[0])); ++i)
            if (strcmp(argv[1], modes[i]) == 0) selected = i;
    }
    if (selected < 0) {
        fprintf(stderr, "Usage: %s MODE\n"
                        "MODE: acq-rel | seq-cst | acq-rel-cpu-affinity | "
                        "acq-rel-thread-fence | acq-rel-memory-fence | "
                        "acq-rel-compiler-barrier\n"
                        "acq-rel-memory-fence uses x86/x86-64 mfence.\n", argv[0]);
        return 1;
    }
    mode = static_cast<Mode>(selected);
#if !defined(__linux__)
    if (mode == Mode::CpuAffinity) {
        fprintf(stderr, "acq-rel-cpu-affinity requires Linux.\n");
        return 1;
    }
#endif
#if !defined(__x86_64__) && !defined(__i386__)
    if (mode == Mode::MemoryFence) {
        fprintf(stderr, "acq-rel-memory-fence uses mfence and requires x86/x86-64.\n");
        return 1;
    }
#endif

    // Initialize the semaphores
    sem_init(&beginSema1, 0, 0);
    sem_init(&beginSema2, 0, 0);
    sem_init(&endSema, 0, 0);

    // Spawn the threads
    pthread_t thread1, thread2;
    int error = pthread_create(&thread1, NULL, thread1Func, NULL);
    if (error != 0) {
        fprintf(stderr, "pthread_create: %s\n", strerror(error));
        return 1;
    }
    error = pthread_create(&thread2, NULL, thread2Func, NULL);
    if (error != 0) {
        fprintf(stderr, "pthread_create: %s\n", strerror(error));
        return 1;
    }

#if defined(__linux__)
    if (mode == Mode::CpuAffinity) {
        // Pick one allowed logical CPU, including inside restricted cpusets.
        cpu_set_t allowed, cpus;
        if (sched_getaffinity(0, sizeof(allowed), &allowed) != 0) {
            perror("sched_getaffinity");
            return 1;
        }
        int cpu = -1;
        for (int i = 0; i < CPU_SETSIZE; ++i) {
            if (CPU_ISSET(i, &allowed)) {
                cpu = i;
                break;
            }
        }
        if (cpu < 0) {
            fprintf(stderr, "No available logical CPU.\n");
            return 1;
        }
        CPU_ZERO(&cpus);
        CPU_SET(cpu, &cpus);
        // Both workers are waiting; no transaction starts before binding.
        error = pthread_setaffinity_np(thread1, sizeof(cpus), &cpus);
        if (error == 0)
            error = pthread_setaffinity_np(thread2, sizeof(cpus), &cpus);
        if (error != 0) {
            fprintf(stderr, "pthread_setaffinity_np: %s\n", strerror(error));
            return 1;
        }
    }
#endif

    // Repeat the experiment ad infinitum
    int detected = 0;
    for (int iterations = 1; iterations < MAX_ITER; iterations++) {
        // Reset X and Y
        X.store(0, std::memory_order_relaxed);
        Y.store(0, std::memory_order_relaxed);
        // Signal both threads
        sem_post(&beginSema1);
        sem_post(&beginSema2);
        // Wait for both threads
        sem_wait(&endSema);
        sem_wait(&endSema);
        // Check if there was a simultaneous reorder
        if (r1 == 0 && r2 == 0) {
            detected++;
            printf("%d reorders detected after %d iterations\n", detected, iterations);
        }
    }

    // Workers still wait on these semaphores. Do not destroy them here;
    // process exit reclaims resources (dispatch_release could trap on macOS).
    return 0;
}
```