# The multithreading model

The kernel has support for running concurrent threads of execution. Vega uses a mix of kernel-level threads and user-level threads (coming in a third-party library like Pthread). Each thread in the system has two stacks. One is the __Process Stack__, allocated before thread's creation and supplied to the kernel as a parameter to the `clone` system call. The other stack is the __Kernel Stack__, which is the stack used when the thread gets interrupted by a system call or an interrupt.

    Process Stack                    Kernel Stack
    
    +------------+                   +------------+  <--  MSP (stack
    | Pthread    |                   |            |  grows downward)
    | Control    |                   |            |
    | Block      |                   |            |
    | (optional) |                   |            |
    +------------+  <--  PSP (stack  +------------+
    |            |  grows downward)  | thread_info|
    |            |                   | struct     |
    +------------+                   +------------+  <--  PAGE_SIZE aligned

## The Process Stack

User stack is the process stack. The application can be linked with a userspace thread library like Pthread. In such case, some space in that stack may be used by a library _Thread Control Block_.

## The Kernel Stack

On interrupt (or exception), the system will switch from current thread's user stack to current thread's kernel stack. This stack, apart from being used by kernel functions, also contain the kernel's _Thread Control Block_ (the abstract `struct task_struct`, and the machine-level `struct thread_info`). Creating new threads is actually cheap, because there is no extra memory allocation apart from the page allocated for kernel stack purpose. Allocating and freeing pages have a constant complexity, and as such have a low overhead compared to `kmalloc`.

# The ARM system call API

Note: See the [AAPCS](http://infocenter.arm.com/help/topic/com.arm.doc.ihi0042f/IHI0042F_aapcs.pdf) about passing arguments to functions for the ARM architecture.

The system call API is designed to preserve the scratch registers holding the
system call arguments, and pass these registers unclobbered to the system call
implementing function. Depending on the function, it saves the storing and loading
to memory of up to four 32-bits registers.

The system call number of parameters is encoded into the SVcall instruction,
making the retrieval of arguments from the kernel faster.

Finally, the system call number itself is stored in one of the free scratch registers for system calls
with up to three parameters. System calls with more than three parameters store the
system call number on the user stack, immediately after any remaining system call arguments.

## System call with zero parameters

    Scratch Registers
    
    +------------+
    | Syscall NR |  r0
    +------------+

Calling instruction: `svc #0`

## System call with one parameter

    Scratch Registers
    
    +------------+
    | Argument 0 |  r0
    +------------+
    | Syscall NR |  r1
    +------------+

Instruction: `svc #1`

## System call with two parameters

    Scratch Registers
    
    +------------+
    | Argument 0 |  r0
    +------------+
    | Argument 1 |  r1
    +------------+
    | Syscall NR |  r2
    +------------+

Instruction: `svc #2`

## System call with three parameters

    Scratch Registers
    
    +------------+
    | Argument 0 |  r0
    +------------+
    | Argument 1 |  r1
    +------------+
    | Argument 2 |  r2
    +------------+
    | Syscall NR |  r3
    +------------+

Instruction: `svc #3`

## System call with four parameters

    Scratch Registers          Memory
    
    +------------+             +------------+
    | Argument 0 |  r0         | Syscall NR |
    +------------+             +------------+  <--  Thread Stack Pointer
    | Argument 1 |  r1
    +------------+
    | Argument 2 |  r2
    +------------+
    | Argument 3 |  r3
    +------------+

Instruction: `svc #4`

## System call with five parameters

    Scratch Registers          Memory
    
    +------------+             +------------+
    | Argument 0 |  r0         | Argument 4 |
    +------------+             +------------+
    | Argument 1 |  r1         | Syscall NR |
    +------------+             +------------+  <--  Thread Stack Pointer
    | Argument 2 |  r2
    +------------+
    | Argument 3 |  r3
    +------------+

Instruction: `svc #5`

## System call with six parameters

    Scratch Registers          Memory
    
    +------------+             +------------+
    | Argument 0 |  r0         | Argument 4 |
    +------------+             +------------+
    | Argument 1 |  r1         | Argument 5 |
    +------------+             +------------+
    | Argument 2 |  r2         | Syscall NR |
    +------------+             +------------+  <--  Thread Stack Pointer
    | Argument 3 |  r3
    +------------+

Instruction: `svc #6`

# Signals

Vega supports basic sending and receiving of signals into user applications. User must make sure that the stack used by 

# The Virtual File System

# Physical Memory Allocation

Even though ARMv7-M has no support for an actual MMU, we introduced "virtual" pages in order to speed up physical memory allocations. The RAM is split in pages of variable sizes: 256 bytes, 512 bytes, 1 kB, 2kB. We use bitmaps with hardware _find first set bit_ instructions, such that allocating a page is done in constant time. The variable page sizes are handled in a _buddy-allocator_ way, splitting pages on allocation and merging them back on freeing.

    1 2kB-page == 2 1kB-pages == 4 512B-pages == 8 256B-pages