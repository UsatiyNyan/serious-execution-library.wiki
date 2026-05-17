# Schedulers

sources:
- [Making the Tokio scheduler 10x faster](https://tokio.rs/blog/2019-10-scheduler)
- [Scalable Go Scheduler Design Doc](https://docs.google.com/document/d/1TTj4T2JO42uD5ID9e89oa0sLKhJYD0Y_kqxDv3I3XMw/edit?tab=t.0#heading=h.mmq8lm48qfcw)
- [C++ Execution control library](https://en.cppreference.com/w/cpp/experimental/execution.html)

[Per Wikipedia article](https://en.wikipedia.org/wiki/Scheduling_(computing)), Scheduling is an act of assigning Resources to perform Tasks. Resources are basically CPU time and tasks are a "Unit of Execution".
This definition of a Scheduler persists throughout languages and frameworks such as Go, C++ and Rust's Tokio.

For the following let's assume that tasks may have their "operation state" and may be executed only once! Tasks may also schedule more tasks during their execution. (see task in [`model`](https://github.com/UsatiyNyan/serious-execution-library/blob/main/include/sl/exec/model/task.hpp#L11C1-L15C3))

## Inline and Manual

Before trying to engineer a Scheduler that uses multiple threads, there are a couple of ways we could schedule (non-blocking) tasks on a single thread.

Inline Scheduling is literally performing the task immediately. It's a useful abstraction - similarly to how [`Just`](https://hackage-content.haskell.org/package/base-4.22.0.0/docs/Prelude.html#v:Just) works in Haskell. (see in [`sched`](https://github.com/UsatiyNyan/serious-execution-library/blob/main/include/sl/exec/algo/sched/inline.hpp#L16-L23))

Now, to construct a Manual Scheduler, there are several problems to solve:
- how to keep tasks in a queue?
- where do they live in the memory?

The naive solution is to use a vector/deque/list and allocate a buffer/chunk/per object memory. But there is a better way to create a queue of tasks whilst not deciding where the task itself should live in memory (which easily could be a program stack) - intrusive lists. A task in such a list would look like:
```cpp
struct intrusive_task {
    virtual ~intrusive_task() = default;
    virtual void execute() = 0;

public:
    intrusive_task* next;
};
```
That way task scheduling becomes trivial - addition to the end of the linked list, and no allocations are imposed from scheduler itself. Execution is pretty trivial too, since all that is left is to pop from the linked list and call `execute()`.

For a generalized solution see [`intrusive/forward_list`](https://github.com/UsatiyNyan/serious-meta-library/blob/main/include/sl/meta/intrusive/forward_list.hpp#L17-L23) and [`sched/manual`](https://github.com/UsatiyNyan/serious-execution-library/blob/main/include/sl/exec/algo/sched/manual.hpp#L18-L32).

Additionally there is a benefit for memory management of task's operation state, for example the task could live on the stack with 0 allocations in total:
```cpp
struct stack_task : intrusive_task {
    void execute() override {
        // do something
    }
};

int main() {
    manual_executor scheduler;
    stack_task task;
    scheduler.schedule(&task);
    scheduler.execute_batch();
    ...
}
```
or on the heap:
```cpp
struct heap_task : intrusive_task {
  void execute() override {
        // do something
        delete this;
    }
};

int main() {
    manual_executor scheduler;
    auto* task = new heap_task;
    scheduler.schedule(task);
    scheduler.execute_batch();
    ...
}
```

## Monolithic Thread Pool

Transformation from Manual Scheduler to Monolithic Thread Pool Scheduler involves the following steps:
- [create N threads](https://github.com/UsatiyNyan/serious-execution-library/blob/main/include/sl/exec/thread/pool/monolithic.hpp#L27-L33) that all [pop from the queue and execute the next task](https://github.com/UsatiyNyan/serious-execution-library/blob/main/include/sl/exec/thread/pool/monolithic.hpp#L59-L65)
- threads need to be able to wait when there is no work and be notified when there is work to avoid busy waiting

So the solution is a ["typical queue under mutex"](https://github.com/UsatiyNyan/serious-execution-library/blob/main/include/sl/exec/thread/detail/unbound_blocking_queue.hpp), that involves a mutex for synchronization and a condvar for waiting and notifications.

## Distributed Thread Pool

sources:
- [Golang: p struct declaration](https://github.com/golang/go/blob/master/src/runtime/runtime2.go#L773-L929)
- [Golang: schedule procedure definition](https://github.com/golang/go/blob/master/src/runtime/proc.go#L4139-L4235)

Whilst Monolithic approach get's the job done for the most part, when tasks become more granular or the amount of threads exceeds a certain threshold - the "typical queue under mutex" becomes a bottleneck for the shared resource.

What's important to notice however is that tasks, that are produced by the task which is being executed on the same thread, may not need to be tracked in the "global" queue, thus eliminating the need for synchronization (at least initially). But the following questions appear:
- should the thread_local queue be bound?
- when should a thread worker visit the global queue?
- how to spread load between threads if one of them produces more tasks than others?

These questions are mostly about load balancing, and for the Golang's scheduler implementation the following approach was chosen:
> [!NOTE]
> [Golang uses G M P model](https://deepwiki.com/golang/go/2.1-goroutine-scheduler), where:
> G is a Goroutine (Unit of Work)
> M is a Machine (OS Thread)
> P is a Processor (Execution Context)

Per processor queue is a [bound circular buffer](https://github.com/golang/go/blob/master/src/runtime/runtime2.go#L803-L806) - this is a first step towards limiting load on one Machine.

To keep the scheduling somewhat fair, once in a while [processor checks the global queue](https://github.com/golang/go/blob/master/src/runtime/proc.go#L3444-L3454), even if there is enough work on local queue (once in 61 ticks). Funny thing is, [Tokio's scheduler stole the magic number `61` without a good reason](https://github.com/tokio-rs/tokio/blob/master/tokio/src/runtime/builder.rs#L249-L251), other than that it's prime and that it works for Go... that's it.

And finally, when there is [no work in `local runq`](https://github.com/golang/go/blob/master/src/runtime/proc.go#L3472-L3475), and there is [no work in `global runq`](https://github.com/golang/go/blob/master/src/runtime/proc.go#L3477-L3488), to keep every machine busy a [work-stealing algorithm is used](https://github.com/golang/go/blob/master/src/runtime/proc.go#L3521-L3542):
- [`stealWork`](https://github.com/golang/go/blob/master/src/runtime/proc.go#L3521-L3542) - tries to steal timers (which are not important for current discussion), and then calls `runqsteal`
- [`runqsteal`](https://github.com/golang/go/blob/master/src/runtime/proc.go#L7731-L7751) - [grabs half of the work](https://github.com/golang/go/blob/master/src/runtime/proc.go#L7662-L7729) from a different processor's `runq`

> [!NOTE]
> Notice that schedule also tries to acquire at least [half of it's `local runq` capacity from `global runq`](https://github.com/golang/go/blob/master/src/runtime/proc.go#L3480)!

And that's pretty much it.

Important details of Go's implementation which will be discussed in the future are:
- GC
- timers
- `local runq` access control, since machines can peek into each other's processors

Article [detailing implementation of the "new" Tokio's scheduler](https://tokio.rs/blog/2019-10-scheduler) explores pretty much the same ideas, whilst suggesting several optimizations regarding memory usage (since there is no GC in Rust as opposed to Go), and cross-thread synchronization.

Important to note that Go’s per-processor `local runq` being implemented as a bounded circular buffer, avoids a major issue of alternatives like lock-free queues: memory reclamation. This problem will reappear in the future when we will talk about channels. For now it's useful to know about the following techniques:
- [epoch based memory reclamation](https://aturon.github.io/blog/2015/08/27/epoch/#epoch-based-reclamation)
- [hazard pointers](https://www.cs.otago.ac.nz/cosc440/readings/hazard-pointers.pdf)

Both essentially introduce garbage collection into otherwise GC-less languages such as Rust or C++, with it's own background thread or injection into a global scheduler and the need to allocate nodes on a heap. So being able to avoid employing these solutions is beneficial for code simplicity and performance.

## Bonus: Mutually Exclusive Scheduling

Since in the described execution model tasks are simply handed off to a scheduler and not tracked anywhere else - the scheduler can control how and when the tasks are executed. Apart from being able to build unfair-but-optimized schedulers such as the distributed one - the scheduler can also serve as a guard for critical sections, allowing only one task to execute at the time. Which is basically a "reinvention" of mutual exclusivity. Such a mutex also avoids [thundering herd problem](https://en.wikipedia.org/wiki/Thundering_herd_problem) since all other awaiting tasks are scheduled and do not require to be "notified" as opposed to classic spin lock implementations. 
(see [serial_executor](https://github.com/UsatiyNyan/serious-execution-library/blob/main/include/sl/exec/algo/sync/serial.hpp#L17-L83) and [mutex](https://github.com/UsatiyNyan/serious-execution-library/blob/main/include/sl/exec/algo/sync/mutex.hpp#L17-L47))

# Allocators

Allocators are almost isomorphic to Schedulers, considering that:
- they both manage Resources (computer memory)
- to perform Tasks (preserving allocated memory's lifetime, scheduling free memory to be allocated in the future)

## Monolithic Allocators

One could engineer such an allocator similarly to how a Monolithic Thread Pool is built:
- mmap an arena and protect it under mutex
- the rest of the owl...

> [!NOTE]
> None of the sensible implementations of malloc do that.

## Distributed Allocators

Most allocators these days (even default ones, like [libc malloc](https://github.com/lattera/glibc/blob/master/malloc/malloc.c#L1)) are built to avoid contention in multithreaded environment.

There are multiple notable allocators that behave similarly, at least in concept:
- [tbbmalloc](https://github.com/uxlfoundation/oneTBB/blob/master/include/oneapi/tbb/scalable_allocator.h)
- [mimalloc](https://github.com/microsoft/mimalloc)
- [jemalloc](https://jemalloc.net) which recently [died btw](https://jasone.github.io/2025/06/12/jemalloc-postmortem/)
- [tcmalloc](https://github.com/google/tcmalloc)
- and others

The unifying idea is the following:
- batch requests to global arena
- assign per-thread arenas for lock-free allocation
- use [free-list](https://en.wikipedia.org/wiki/Free_list) in per-thread arenas for small and cheap allocations (which is isomorphic to circular buffer of the `local runq`)

Though they also include stuff like size-based grouping of memory, but I would argue that it is also isomorphic to certain optimizations in schedulers (e.g. small size LIFO stack to support light-weight tasks and improve cache locality).