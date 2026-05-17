# Threads

These are prerequisites for discussions about [Context Switching](https://en.wikipedia.org/wiki/Context_switch) (and in future [Fibers](https://en.wikipedia.org/wiki/Fiber_(computer_science))) and [Coroutines](https://en.wikipedia.org/wiki/Coroutine).

## Process Address Space

sources:
- [Demystifying Process Address Space: Heap, Stack, and Beyond - Piotr Wierciński - NDC TechTown 2024](https://youtu.be/pI-HRRh7-dU?si=6vLYa5wWlKjoFvZN)
- https://maskray.me/blog/2021-02-14-all-about-thread-local-storage
- https://chao-tic.github.io/blog/2018/12/25/tls


Paraphrasing the graph from the video (without ASLR and ignoring Kernel Space), the Process Address Space (User Space) looks like:

| Virtual Address Order | Region / Segment                          | Notes |
|----------------------|--------------------------------------------|-------|
| High addresses       | `vsyscall`                                 | Legacy syscall entry (fixed address) |
|                      | `vdso`                                     | Kernel-provided user-space helpers |
|                      | `vvar`                                     | Kernel-provided read-only data |
|                      | `stack`                                    | Process stack (grows downward) |
|                      | _Memory Mapping Segment_                  | `mmap()` allocations, shared libraries, thread stacks |
|                      | `[heap]` (not really)                       | brk-based heap (often unused with mmap) |
|                      | `.got .plt .data .bss`                      | Globals and zero-initialized data |
|                      | `.init_array .fini_array .dynamic .got`     | Constructors, destructors, dynamic linking |
|                      | `.rodata .eh_frame*`                        | Read-only data, unwind info |
|                      | `.init .plt .plt.got .text .fini`           | Program code |
| Low addresses        | `.interp .note.* .gnu.* .dyn* .rela*`       | ELF metadata, dynamic linker info |

And per-thread stack looks like:

| Virtual Address Order | Region / Component        | Notes |
|----------------------|---------------------------|-------|
| High addresses       | Stack (call frames)       | Grows downward; local variables, return addresses |
|                      | Red zone (x86-64 ABI)     | 128-byte area below RSP (no signal/interrupt use) |
|                      | Stack base (initial RSP)  | Randomized per thread |
|                      | Thread Control Block (TCB) | Thread metadata; `%fs` base points here |
|                      | TLS data (`.tdata/.tbss`) | Per-thread variables; fixed offsets from TCB |
| Low addresses        | Guard page                | Unmapped; triggers fault on stack overflow |

## What Execution Context consists of

In the context of a single Process, Execution Context of the Process or Thread usually consists of:
- Registers (including special ones such as Program Counter, Stack Pointer...)
- Stack of the Process or Thread

Everything else is shared.

## How to perform Context Switch

> [!NOTE]
> Apart from switching between Thread Contexts which happens in the Kernel Space - we could manipulate our own Context and perform the Switch in User Space!

sources:
- https://stackoverflow.com/questions/18024672/what-registers-are-preserved-through-a-linux-x86-64-function-call
- https://uclibc.org/docs/psABI-x86_64.pdf
- https://gitlab.com/Lipovsky/sure

> Following section assumes x86-64 ABI, differences with ARM will be further. 

Let's at first assume that we have already _somehow_ set up the Context. Let's also point out that a Stack could be used to store Registers simply by pushing them. So our _descriptor_ of the Context could be the current Stack or more precisely - the current Stack Pointer (`rsp` in x86-64).

So the signature of our context switch would be:

```c
void context_switch(void** from, void** to);
```

where `from` and `to` are pointers to `rsp`-s of `from` and `to` Execution Contexts.

And it's definition in assembly:
```S
.global context_switch

context_switch:
```

Important to note that the function will be called not just form inline assembly, but via a `call` instruction which pushes callee address to the current Stack.

Consider the [x86-64 ABI (Figure 3.4)](https://uclibc.org/docs/psABI-x86_64.pdf), Registers that would need to be switched are marked as "preserved across function calls".

<img width="609" height="834" alt="Image" src="https://github.com/user-attachments/assets/7a3a5e16-9f9b-45ee-bc64-82d75a1ba5f2" />

So to save current Register state we would need to push them on current Stack:

```S
    pushq %r15
    pushq %r14
    pushq %r13
    pushq %r12

    pushq %rbx
    pushq %rbp
```

Current Stack Pointer `%rsp` is saved (`%rdi` contains 1st argument - `from`):
```S
    movq %rsp, (%rdi)
```

Stack Pointer is switched to the target Stack (`%rsi` contains 2nd argument - `to`):
```S
    movq (%rsi), %rsp
```

Registers are restored from the target Stack:
```S
    popq %rbp
    popq %rbx

    popq %r12
    popq %r13
    popq %r14
    popq %r15
```

And since the protocol for context switching involves a `call` instruction from the beginning, we can expect that the target Stack currently has a return address of the previous context switch (or something similar after the stack was set up):
```S
    retq
``` 

## How to setup a new Context

sources:
- https://eli.thegreenplace.net/2011/02/04/where-the-top-of-the-stack-is-on-x86/
- https://eli.thegreenplace.net/2011/09/06/stack-frame-layout-on-x86-64

First of all we need a new Stack, and usually the "User-Space" Stack takes up 8MiB (output of ulimit is in KiB):
```sh
ulimit -s
8192
```

Libraries like [sure-stack](https://gitlab.com/Lipovsky/sure-stack) allocate a private Memory Mapped region which allows for better optimization and safety through page guards. But for simplicity purposes, we could also allocate this memory via `malloc` (since it itself creates a Memory Mapped region under the hood, but if stack is mistreated or overflown it would be harder to notice).

Other then that, for the _first_ launch of our co-program we would need to set up some kind of entry-point that would be called when `retq` is executed after Context Switch. And for that we would abuse the Stack, again. Per [explanation by Eli Berdensky](https://eli.thegreenplace.net/2011/09/06/stack-frame-layout-on-x86-64) some arguments are passed in the registers, and when registers are exhausted - leftover arguments are placed on the stack above the return address:
```c
long myfunc(long a, long b, long c, long d,
            long e, long f, long g, long h)
{
    long xx = a * b * c * d * e * f * g * h;
    long yy = a + b + c + d + e + f + g + h;
    long zz = utilfunc(xx, yy, xx % yy);
    return zz + 20;
}
```

<img width="442" height="337" alt="Image" src="https://github.com/user-attachments/assets/05590b67-372e-4958-835e-eb15bda244ef" />

And we can abuse this behaviour to access a variable which itself is on the stack (right above the return address) via the following signature:

```c
void context_trampoline(void* a, void* b, void* c, void* d, void* e, void* f, void* g) {
    (void)a; (void)b; (void)c; (void)d; (void)e; (void)f; // ignore first 6 arguments passed in registers
    user_t* user = (user_t*)g; // use g somehow
}
```

For the _user_ entry-point, lets assume the following dynamic-dispatch structure:
```c
typedef struct {
    void(*impl)(void*);
} user_t;
```
which is equivalent to C++ code:
```cpp
struct user_t {
    virtual ~user_t() = default;
    virtual void operator()() = 0;
};
```

So the final implementation of the Trampoline is as follows:
```
void context_trampoline(void*, void*, void*, void*, void*, void*, void* g) {
    user_t* user = (user_t*)g; // get pointer from stack
    user->impl(user); // dynamically dispatch
}
```

All that is left is to implement the Context Setup in assembly. First, declaration:

```c
// `stack` is a contiguous memory which we allocated
// `trampoline` is always a pointer to `context_trampoline` procedure
// `user` is of type user_t - pointer to a user-defined functor
// return value is the new Stack Pointer
void* context_setup(void* stack, void* trampoline, void* user);
```


And in assembly we would need to:
1. switch to the new Stack
2. adhere to x86-64 ABI:
    1. make space for "red zone"
    2. align the Stack Pointer to 16B 
3. setup the 7th argument `user` above the return address
4. setup return address to point to `context_trampoline`
5. setup Registers
6. save new Stack Pointer as return value (to perform the `context_switch` in the future)
7. switch back to previous Stack and return the Control Flow to the caller

Arguments:
- `%rdi` is `stack`
- `%rsi` is `trampoline`
- `%rdx` is `user`

```S
.global context_setup

context_setup:
    movq %rsp, %r11 # 1. save current Stack
    movq %rdi, %rsp # 1. switch to new Stack

    subq $64, %rsp # 2.1. make space for "red zone"

    andq $-16, %rsp # 2.2. align Stack Pointer to 16B, as per ABI
    addq $8, %rsp # 4. misalign by 8B for the push of Return Address

    movq %rdx, 8(%rsp) # 3. store `user` in `%rsp + 8` - above the Return Address 

    pushq %rsi # 2.2. and 4. push Return Address, now Stack Pointer is aligned to 16B 

    # 5. setup Registers
    pushq $0 # r15
    pushq $0 # r14
    pushq $0 # r13
    pushq $0 # r12
    pushq $0 # rbx
    pushq $0 # rbp

    movq %rsp, %rax # 6. save new Stack Pointer as return value

    movq %r11, %rsp # 7. restore callstack

    retq
```

## Differences on ARM

To support similar Context Switch on ARM, we would need to consult it's ABI for the following:
- callee-preserved registers for the `context_switch`:
    - [General-purpose](https://developer.arm.com/documentation/den0024/a/The-ABI-for-ARM-64-bit-Architecture/Register-use-in-the-AArch64-Procedure-Call-Standard/Parameters-in-general-purpose-registers)
    - [SIMD and Floating-point](https://developer.arm.com/documentation/den0024/a/The-ABI-for-ARM-64-bit-Architecture/Register-use-in-the-AArch64-Procedure-Call-Standard/Parameters-in-general-purpose-registers)
- amount of arguments passed in registers and on stack for the `context_setup`:
    - [Parameter passing](https://github.com/ARM-software/abi-aa/blob/main/aapcs64/aapcs64.rst#68parameter-passing)

## ucontext

Have to mention that in POSIX there is a "standard" way to switch stacks, but it is less efficient, since it stores every register, signal mask  and so on and so forth. Most importantly it introduces system-calls (see [setcontext](https://en.wikipedia.org/wiki/Setcontext)).

## What is a Coroutine and how to create a Stackful Coroutine

Now that we have a Stack and an Execution Context connected to it, we are prepared for our own [Stackful Coroutine](https://deepwiki.com/ceph/spawn/2.1-stackful-coroutines)!

Let's try to implement a Coroutine in C. Consider the following structure:
```c
typedef
struct coroutine_t
coroutine_t;

struct coroutine_t {
    user_t base; // for polymorphism, see `user_t` above
    void (*fn)(coroutine_t*); // user-defined function
    void* stack;
    void* caller_context; // stack pointer of the owner of the coroutine
    void* callee_context; // stack pointer of the coroutine
};
```

Assuming that we have setup `callee_context`, `coroutine_resume` and `coroutine_suspend` would be pretty simple:
```c
void coroutine_resume(coroutine_t* coroutine) {
    // give control flow from owner to coroutine
    context_switch(&coroutine->caller_context, &coroutine->callee_context);
}

void coroutine_suspend(coroutine_t* coroutine) {
    // return control flow from coroutine to the owner
    context_switch(&coroutine->callee_context, &coroutine->caller_context);
}
```

To setup the coroutine we would need to define it's Trampoline (similar trick as above):
```c
void coroutine_trampoline(void* user) {
    coroutine_t* coroutine = (coroutine_t*)user;
    coroutine->fn(coroutine); // call user-defined function
    coroutine_suspend(coroutine); // exit to caller context
    unreachable(); // coroutine is done
}
```

And to initialize the whole structure:
```c
coroutine_t* coroutine_init(size_t stack_size, void (*fn)(coroutine_t*)) {
    if (!fn) { return NULL; }
    
    coroutine_t* coroutine = (coroutine_t*)malloc(sizeof(coroutine_t));
    if (!coroutine) { return NULL; }

    coroutine->base.impl = coroutine_trampoline;
    coroutine->fn = fn;
    coroutine->stack = malloc(stack_size);
    coroutine->caller_context = NULL; // will be filled out when we perform our first context switch
    if (!coroutine->stack) {
        free(coroutine);
        return NULL; 
    }

    // stack needs to be pointing to the bottom
    coroutine->callee_context = context_setup(coroutine->stack + stack_size, context_trampoline, (user_t*)coroutine);
    
    return coroutine;
}
```

And that's it, example usage:
```c
void my_coro(coroutine_t* coroutine) {
    printf("hello after first resume");
    coroutine_suspend(coroutine);
    printf("hello after second resume");
}

int main() {
    coroutine_t* coroutine = coroutine_init(8 * 1024 * 1024, my_coro);
    printf("hello before resume");
    coroutine_resume(coroutine);
    printf("hello after suspend");
    coroutine_resume(coroutine);
    coroutine_deinit(coroutine);
    return 0;
}
```

> [!NOTE]
> This kind of Coroutine is called Stackful, because it has it's own Stack it switches to. Since allocated Stack Space could easily run out -  we need to carefully consider stack-allocated variables and stack size! And on the other hand - the allocated Stack Space might be too much and we end up just wasting memory!
> This is why the usage of such Stackful Coroutines is pretty limited, though it will find it's use in the future article!
> But important to understand, that most modern languages such as Rust and even C++ use Stackless Coroutines (or sometimes referred to as Coroutines with a Perfect Size Stack).

# PRACTICAL ADDITIONS

Adding to what was done in the [Demystifying Process Address Space: Heap, Stack, and Beyond - Piotr Wierciński - NDC TechTown 2024](https://youtu.be/pI-HRRh7-dU?si=6vLYa5wWlKjoFvZN), I tried to find where does Thread-Local Storage reside, so given the C code:
```c
#include <pthread.h>
#include <stddef.h>
#include <stdio.h>
#include <unistd.h>

__thread int i = 0;

void *thread_task(void *_in) {
  i++;
  sleep(10);
  return NULL;
}

#define N 4

int main() {
  pthread_t handles[N] = {0};

  for (size_t i = 0; i < N; ++i) {
    pthread_create(&handles[i], NULL, thread_task, NULL);
  }

  for (size_t i = 0; i < N; ++i) {
    pthread_join(handles[i], NULL);
  }

  getchar();
  return 0;
}
```

running `readelf -l` on executable we don't get much info about thread stacks and/or `.tdata`, `.tbss`:

```
Elf file type is DYN (Position-Independent Executable file)
Entry point 0x1090
There are 13 program headers, starting at offset 64

Program Headers:
  Type           Offset             VirtAddr           PhysAddr
                 FileSiz            MemSiz              Flags  Align
  PHDR           0x0000000000000040 0x0000000000000040 0x0000000000000040
                 0x00000000000002d8 0x00000000000002d8  R      0x8
  INTERP         0x0000000000000318 0x0000000000000318 0x0000000000000318
                 0x0000000000000053 0x0000000000000053  R      0x1
      [Requesting program interpreter: /nix/store/i3ibgfskl99qd8rslafbpaa1dmxdzh1z-glibc-2.40-66/lib/ld-linux-x86-64.so.2]
  LOAD           0x0000000000000000 0x0000000000000000 0x0000000000000000
                 0x0000000000000840 0x0000000000000840  R      0x1000
  LOAD           0x0000000000001000 0x0000000000001000 0x0000000000001000
                 0x0000000000000279 0x0000000000000279  R E    0x1000
  LOAD           0x0000000000002000 0x0000000000002000 0x0000000000002000
                 0x0000000000000130 0x0000000000000130  R      0x1000
  LOAD           0x0000000000002d80 0x0000000000003d80 0x0000000000003d80
                 0x0000000000000290 0x0000000000000298  RW     0x1000
  DYNAMIC        0x0000000000002d90 0x0000000000003d90 0x0000000000003d90
                 0x0000000000000200 0x0000000000000200  RW     0x8
  NOTE           0x00000000000020f0 0x00000000000020f0 0x00000000000020f0
                 0x0000000000000020 0x0000000000000020  R      0x8
  NOTE           0x0000000000002110 0x0000000000002110 0x0000000000002110
                 0x0000000000000020 0x0000000000000020  R      0x4
  GNU_PROPERTY   0x00000000000020f0 0x00000000000020f0 0x00000000000020f0
                 0x0000000000000020 0x0000000000000020  R      0x8
  GNU_EH_FRAME   0x0000000000002004 0x0000000000002004 0x0000000000002004
                 0x0000000000000034 0x0000000000000034  R      0x4
  GNU_STACK      0x0000000000000000 0x0000000000000000 0x0000000000000000
                 0x0000000000000000 0x0000000000000000  RW     0x10
  GNU_RELRO      0x0000000000002d80 0x0000000000003d80 0x0000000000003d80
                 0x0000000000000280 0x0000000000000280  R      0x1

 Section to Segment mapping:
  Segment Sections...
   00     
   01     .interp 
   02     .interp .gnu.hash .dynsym .dynstr .gnu.version .gnu.version_r .rela.dyn .rela.plt 
   03     .init .plt .plt.got .text .fini 
   04     .rodata .eh_frame_hdr .eh_frame .note.gnu.property .note.ABI-tag 
   05     .init_array .fini_array .dynamic .got .data .bss 
   06     .dynamic 
   07     .note.gnu.property 
   08     .note.ABI-tag 
   09     .note.gnu.property 
   10     .eh_frame_hdr 
   11     
   12     .init_array .fini_array .dynamic .got 
```

But running pmap we get a clear view of 4 stacks of `8192K` and 4 page guards of `4K`, but no separate space for `.tdata` or `.tbss`, so as it seems it just resides at an offset in the same area of the stack, which is pretty logical:
```
64386:   ./threads.out
0000555555554000      4K r---- threads.out
0000555555555000      4K r-x-- threads.out
0000555555556000      4K r---- threads.out
0000555555557000      4K r---- threads.out
0000555555558000      4K rw--- threads.out
0000555555559000    132K rw---   [ anon ]
00007ffff5bfc000      4K -----   [ anon ]
00007ffff5bfd000   8192K rw---   [ anon ]
00007ffff63fd000      4K -----   [ anon ]
00007ffff63fe000   8192K rw---   [ anon ]
00007ffff6bfe000      4K -----   [ anon ]
00007ffff6bff000   8192K rw---   [ anon ]
00007ffff73ff000      4K -----   [ anon ]
00007ffff7400000   8192K rw---   [ anon ]
00007ffff7c00000    160K r---- libc.so.6
00007ffff7c28000   1496K r-x-- libc.so.6
00007ffff7d9e000    344K r---- libc.so.6
00007ffff7df4000     16K r---- libc.so.6
00007ffff7df8000      8K rw--- libc.so.6
00007ffff7dfa000     52K rw---   [ anon ]
00007ffff7fba000     20K rw---   [ anon ]
00007ffff7fbf000     16K r----   [ anon ]
00007ffff7fc3000      8K r-x--   [ anon ]
00007ffff7fc5000      4K r---- ld-linux-x86-64.so.2
00007ffff7fc6000    168K r-x-- ld-linux-x86-64.so.2
00007ffff7ff0000     44K r---- ld-linux-x86-64.so.2
00007ffff7ffb000      8K r---- ld-linux-x86-64.so.2
00007ffff7ffd000      8K rw--- ld-linux-x86-64.so.2
00007ffffffd7000    160K rw---   [ stack ]
ffffffffff600000      4K --x--   [ anon ]
 total            35452K
```

x86 assembly output is:
```asmthread_task(void*):
        push    rbp
        mov     rbp, rsp
        sub     rsp, 16
        mov     qword ptr [rbp - 8], rdi
        mov     rax, qword ptr fs:[0]
        lea     rax, [rax + i@TPOFF]
        mov     ecx, dword ptr [rax]
        add     ecx, 1
        mov     dword ptr [rax], ecx
        mov     edi, 10
        call    sleep@PLT
        xor     eax, eax
        add     rsp, 16
        pop     rbp
        ret

main:
        push    rbp
        mov     rbp, rsp
        sub     rsp, 64
        mov     dword ptr [rbp - 4], 0
        lea     rdi, [rbp - 48]
        xor     esi, esi
        mov     edx, 32
        call    memset@PLT
        mov     qword ptr [rbp - 56], 0
.LBB1_1:
        cmp     qword ptr [rbp - 56], 4
        jae     .LBB1_4
        mov     rax, qword ptr [rbp - 56]
        lea     rdi, [rbp - 48]
        shl     rax, 3
        add     rdi, rax
        xor     eax, eax
        mov     ecx, eax
        lea     rdx, [rip + thread_task(void*)]
        mov     rsi, rcx
        call    pthread_create@PLT
        mov     rax, qword ptr [rbp - 56]
        add     rax, 1
        mov     qword ptr [rbp - 56], rax
        jmp     .LBB1_1
.LBB1_4:
        mov     qword ptr [rbp - 64], 0
.LBB1_5:
        cmp     qword ptr [rbp - 64], 4
        jae     .LBB1_8
        mov     rax, qword ptr [rbp - 64]
        mov     rdi, qword ptr [rbp + 8*rax - 48]
        xor     eax, eax
        mov     esi, eax
        call    pthread_join@PLT
        mov     rax, qword ptr [rbp - 64]
        add     rax, 1
        mov     qword ptr [rbp - 64], rax
        jmp     .LBB1_5
.LBB1_8:
        call    getchar@PLT
        xor     eax, eax
        add     rsp, 64
        pop     rbp
        ret

i:
        .long   0
```

where the most important parts are:
```
        lea     rax, [rax + i@TPOFF]
```

and 

```
i:
        .long   0
```

which also seems pretty logical 😃 .
