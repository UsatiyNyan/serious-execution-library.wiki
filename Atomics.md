# Atomics

Preface:
I will be describing only what is essential to understand per topic (otherwise I'll never finish this blog post).
All resources and further reading are going to be listed in the beggining of each section.
You are encouraged to read them.

## How CPU reorders operations

sources:
- [Hardware Memory Models by Russ Cox](https://research.swtch.com/hwmm)
- [cpumemory](https://people.freebsd.org/~lstewart/articles/cpumemory.pdf) - $3.2, $3.3.3, $3.3.4
- [Weak Ordering - A New Definition](https://dl.acm.org/doi/10.1145/325096.325100)

As it was mentioned by Russ Cox, it's easier to understand how CPU reorders operations if we eliminate compilers/languages out of the question, so for the following topic imagine that we write pure assembly.

### Single-processor

Even in single-processor environment it's important to understand that subsequent writes or reads are not performed immediately.
Writes are stored in Store Buffer, and consequently they mark Cache Lines "dirty" long before they appear in RAM.
This is an optimization tecnique, that most modern CPUs are utilizing (because CPU is fast but Memory is orders of magnitude slower).

For example these writes could happen in any order (without certain guarantees from CPU architecture). Before even appearing in Cache they would be put in Store Buffer:
```
a = 1
b = 2
```
So, again, without certain guarantees time between store to `a` and store to `b` could be "infinite".

And if we were to read what we just stored - it will almost always read from Store Buffer (not even from Cache or RAM).
```
a = 1
b = a
```

### Multi-processor

In multi-processor environment these "cached" writes present a problem of synchronization.
Quote from [cpumemory](https://people.freebsd.org/~lstewart/articles/cpumemory.pdf) paper:
> It is completely impractical to provide direct access from one processor to the cache of another processor. 
> The connection is simply not fast enough, for a start. The practical alternative is to transfer the cache content over to the other processor in case it is needed.

So the main problem is - How to provide "Coherent" Reads in one processor from Writes on another?
Or in other words - when do we need to transfer cache lines between processors?

The evolution of the solution over the years is MESI Cache Coherence protocol, MESI stands for different states in which Cache Line can be in, again quoting [cpumemory](https://people.freebsd.org/~lstewart/articles/cpumemory.pdf) paper:
- Modified: The local processor has modified the cache line. This also implies it is the only copy in any cache.
- Exclusive: The cache line is not modified but known to not be loaded into any other processor’s cache.
- Shared: The cache line is not modified and might exist in another processor’s cache.
- Invalid: The cache line is invalid, i.e., unused.

<img width="716" height="544" alt="Image" src="https://github.com/user-attachments/assets/1e6cbeb4-ce50-4f08-9f78-7df0e22a7af3" />

Note the following properties:
- protocol operates on Cache Lines and not on arbitrary-sized chunks of memory
- when 1st processor's Cache Line is Modified and 2nd processor wants to read from this Cache Line:
    - 1st processor has to send it's contents of the Cache Line to the 2nd
    - both can be marked as Shared
- when 1st processor's Cache Line is Modified and 2nd processor wants to write to this Cache Line:
    - 1st processor has to send it's contents of the Cache Line to the 2nd
    - 1st processor marks it's Cache Line as Invalid, and 2nd is marked as Modified 
    - (this is Request For Ownership)
- when one processor's Cache Line is Shared and it wants to write to this Cache Line:
    - this processor marks it's Cache Line as Modified
    - other processor's Cache Lines are required to be marked as Invalid
    - (this is also Request For Ownership)

This protocol guarantees observability of modified memory between multiple processors, and allows certain optimizations, when it will come to `atomics`.

NOTE: 
- since this protocol works with Cache Lines, atomic variables have to be aligned to cache size!!! otherwise we get a [False Sharing](https://en.wikipedia.org/wiki/False_sharing) problem.
- this protocol guarantees requirements for acquire-release semantics mentioned below, a question for the reader is why?

### x86 vs ARM

Most modern x86 chips follow Total Store Ordering which is characterized as follows:
- Store Order: Stores are not reordered with other stores, meaning they appear to execute in program order.
- Load Order: Loads are not reordered with other loads.
- Store-Load Reordering: The only significant reordering allowed is that a load may pass an earlier store to a different address.
- Store Buffers: Individual cores may see their own writes before they are visible to other cores via store-to-load forwarding.

While ARM implements a weakly ordered memory model, characterized by:
- Store Order: Stores may be reordered with other stores unless explicit ordering is enforced.
- Load Order: Loads may be reordered with other loads.
- Load–Store Reordering: Loads may be reordered with later stores.
- Store–Load Reordering: Stores may be reordered with later loads.
- Non-transitive visibility: Observing one write does not guarantee observation of earlier writes from other cores.

Which makes ARM (Aarch64) harder to work with, but have better potential for optimizations. 
And that also means, that incorrect programs on x86 tend to work correctly sometimes.

## How compilers reorder operations

sources: [Programming Language Memory Models by Russ Cox](https://research.swtch.com/hwmm)

This section would be just a copypaste from the blog by Russ Cox (highly recommend to read it), so I'm going to focus on what's important for understanding.
(But beware, he makes a very strong case for sequential consistency, which I don't agree with completely.)

Can this program see r1 = 1, r2 = 0?
```
// Thread 1           // Thread 2
x = 1                 r1 = y
y = 1                 r2 = x
```

On x86-TSO, written in assembly - no.
But since there are no "special" instructions to the compiler, order of these operations can be whatever, so, written in any modern language with simple variables, the answer is yes!
That is the reason why [Peterson's Mutex](https://en.wikipedia.org/wiki/Peterson%27s_algorithm) does not work on modern hardware and using modern languages.

To solve this problem we would need what is called ["sequential consistency"](https://research.swtch.com/hwmm#sc), 
in which any execution must behave as if the programs executed on the different processors were simply interleaved in some order onto a single processor.
But it comes at a cost for performance.
(Again, highly encourage to read the blog post by Russ Cox.)

So, if operations from the above mentioned example were "sequentially consistent", the program would never see r1 = 1, r2 = 0, there would be only 6 possible executions:

```
// Thread 1           // Thread 2
// #0 --------------------------
x = 1
y = 1
                      r1 = y (1)
                      r2 = x (1)

// #1 --------------------------
x = 1
                      r1 = y (0)
y = 1
                      r2 = x (1)

// #2 --------------------------
x = 1
                      r1 = y (0)
                      r2 = x (1)
y = 1

// #3 --------------------------
                      r1 = y (0)
x = 1
y = 1
                      r2 = x (1)

// #4 --------------------------
                      r1 = y (0)
x = 1
                      r2 = x (1)
y = 1

// #5 --------------------------
                      r1 = y (0)
                      r2 = x (0)
x = 1
y = 1
```

## How to add order - atomics

sources:
- [Weak Ordering - A New Definition](https://dl.acm.org/doi/10.1145/325096.325100)
- [Java MM](https://docs.oracle.com/javase/specs/jls/se7/html/jls-17.html#jls-17.4) - easier to understand and recommended to read
- [Foundations of C++ MM](https://www.semanticscholar.org/paper/Foundations-of-the-C%2B%2B-concurrency-memory-model-Boehm-Adve/29ead6d3bd248b6845a6d311a4d92f629c87fbd6)
- `C++11` memory model: - harder to understand
  - https://eel.is/c++draft/atomics.order
  - https://eel.is/c++draft/intro.races
- [memory_order cppreference](https://en.cppreference.com/w/cpp/atomic/memory_order.html)
- [atomic cppreference](https://en.cppreference.com/w/cpp/atomic/atomic.html)

In programming languages we usually have constructs named `atomic` or `volatile` to operate adhering to the language's memory model.
Most modern languages such as Rust, Zig, Swift and others follow `C++11` memory model.

In C++ by default all atomic operations are sequentially consistent (which is a good default, strangely enough).
And there are ways to weaken guarantees, with less strict memory orders.
The full list of relevant memory orders is:
- `seq_cst` - default
- `acquire` - applicable only to `read` operations
- `release` - applicable only to `write` operations
- `acq_rel` - applicable only to `read-modify-write` operations
- `relaxed` - does not give any guarantees, an escape hatch to work with a variable as if it's not synchronized

While seq_cst guarantees are the strongest, there are ways to optimize access to a single atomic variable and reduce Cache Line locking (especially applicable on ARM architecture) with acqure-release semantics.
Acquire-release semantics follow a weak ordering memory model, where guarantees are only applicable to a single atomic variable. But it's enough to implement most of synchronization primitives (such as mutex).

Let's look at the following scenario (Thread 1 releases lock, Thread 2 acquires lock):
```cpp
atomic<bool> locked{true};

// Thread 1                   | // Thread 2
// access critical section    |
locked.store(false, release); |
                              | if (!locked.load(acquire)) {
                              |     // access critical section
                              |     ...
                              | }
```

For the program to work correctly all Writes before `store(release)` have to be observable by Reads after `load(acquire)`.
Which is called a "Happens Before" relation (read more about it [here](https://dl.acm.org/doi/10.1145/325096.325100)).
You might have heard about it in a "Message Passing" context.

From the standpoint of the programmer the exact implementations inside of CPU only matter for performance optimization (and sometimes correctness if we are talking about x86 vs ARM).
But constantly thinking about them is not that useful when implementing algorithms using atomic variables, because semantics of the `memory_order` are almost always enough to express intent and solve correctness.

## Common pitfalls when working with atomics

- [False sharing](https://en.wikipedia.org/wiki/False_sharing) - this derives from MESI protocol, different atomic variables should not appear in the same Cache Line for performance reasons, otherwise multiple threads are going to be "locked" on the same Cache Line.
  - see [cppreference](https://en.cppreference.com/w/cpp/thread/hardware_destructive_interference_size.html)
- [ABA](https://en.wikipedia.org/wiki/ABA_problem) - can appear in certain locking algorithms (namely ticket lock), but we will revisit this pitfall in the future
- and many more :) , we will mention them when applicable

## Further reading

- [hardware-effects](https://github.com/Kobzol/hardware-effects) - collection of CPU side effects and benchmarks for them
- [compiler explorer](https://godbolt.org/):
    - select `x86-64 gcc 15.2` or `x86-64 clang 21.1.0` compiler
    - use these compiler options: `-O2 -std=c++20`
    - test what your atomic operations compile down to
    - choose an `armv7-a` compiler and see how the output differs
    - hint: hower over instructions such as `cmpxchg` or `ldrex/strex`

---

# P.S.

compiler explorer has this beautiful feature: LLVM IR
https://godbolt.org/z/x7z9T7bhh
```cpp
#include <atomic>
#include <thread>

std::atomic<int> i;

int load() {
    return i.load(std::memory_order::acquire);
}

void store(int i_v) {
    i.store(i_v, std::memory_order::release);
}

int main() {
    std::thread t{[]{ store(100); }};
    return load();
}
```

and the actual answer, they do compile to different llvm instructions:
```llvm
define dso_local noundef i32 @load()() local_unnamed_addr {
entry:
  %0 = load atomic i32, ptr @i acquire, align 4
  ret i32 %0
}

define dso_local void @store(int)(i32 noundef %i_v) local_unnamed_addr {
entry:
  store atomic i32 %i_v, ptr @i release, align 4
  ret void
}
```

on x86-64 because of TSO they are just `mov`-s:
```asm
load():
        mov     eax, dword ptr [rip + i]
        ret

store(int):
        mov     dword ptr [rip + i], edi
        ret
```

and on ARMv7 they are just`ldr` and `str` with `mcr     p15, #0, r1, c7, c10, #5` which is a `dmb` instruction that provides guarantee that writes above are going to happen before reads below (which I think is just sequential consistency):
```asm
load():
        ldr     r0, .LCPI0_0
        mov     r1, #0
.LPC0_0:
        add     r0, pc, r0
        ldr     r0, [r0]
        mcr     p15, #0, r1, c7, c10, #5
        bx      lr
.LCPI0_0:
        .long   i-(.LPC0_0+8)

store(int):
        ldr     r1, .LCPI1_0
        mov     r2, #0
        mcr     p15, #0, r2, c7, c10, #5
.LPC1_0:
        add     r1, pc, r1
        str     r0, [r1]
        bx      lr
.LCPI1_0:
        .long   i-(.LPC1_0+8)
```

on ARMv8 it's a bit more understandable, `ldar` and `stlr` are literally load-acquire register and store-release register:
```asm
load():
        adrp    x8, i
        add     x8, x8, :lo12:i
        ldar    w0, [x8]
        ret

store(int):
        adrp    x8, i
        add     x8, x8, :lo12:i
        stlr    w0, [x8]
        ret
```

sequential consistency case:
for x86-64 this was enough:
```cpp
int load() {
    return i.load(std::memory_order::seq_cst);
}

void store(int i_v) {
    i.store(i_v, std::memory_order::seq_cst);
}
```

it produces the following llvm ir:
```llvm
define dso_local noundef i32 @load()() local_unnamed_addr {
entry:
  %0 = load atomic i32, ptr @i seq_cst, align 4
  ret i32 %0
}

define dso_local void @store(int)(i32 noundef %i_v) local_unnamed_addr {
entry:
  store atomic i32 %i_v, ptr @i seq_cst, align 4
  ret void
}
```

and assembly (`xchg` which performs lock across Cache Lines):
```asm
load():
        mov     eax, dword ptr [rip + i]
        ret

store(int):
        xchg    dword ptr [rip + i], edi
        ret
```

for ARMv8 I had to modify the code, because previous case compiled to `ldar` and `stlr` again, because of optimization passes:
```cpp
int load() {
    int res = i.load(std::memory_order::seq_cst);
    std::atomic_thread_fence(std::memory_order::seq_cst);
    return res;
}

void store(int i_v) {
    std::atomic_thread_fence(std::memory_order::seq_cst);
    i.store(i_v, std::memory_order::seq_cst);
}
```
It's only valid for demonstration purposes, because in real world you wouldn't want to incur cost, where compiler decides that acquire-release is sufficient to provide sequential consistency.
But if we had other atomics and more complex code we would see those  `dmb ish` instructions:
```llvm
define dso_local noundef i32 @load()() local_unnamed_addr {
entry:
  %0 = load atomic i32, ptr @i seq_cst, align 4
  fence seq_cst
  ret i32 %0
}

define dso_local void @store(int)(i32 noundef %i_v) local_unnamed_addr {
entry:
  fence seq_cst
  store atomic i32 %i_v, ptr @i seq_cst, align 4
  ret void
}
```

```asm
load():
        adrp    x8, i
        add     x8, x8, :lo12:i
        ldar    w0, [x8]
        dmb     ish
        ret

store(int):
        adrp    x8, i
        add     x8, x8, :lo12:i
        dmb     ish
        stlr    w0, [x8]
        ret
```