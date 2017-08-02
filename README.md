
# The ARM system call API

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

# The multithreading model

The kernel has support for running concurrent threads. Each threads in the system has two stacks. One is the user stack, supplied to the kernel with the `clone` system call on thread creation. The other is the kernel stack, which is the stack used when the thread gets interrupted by a system call or an interrupt. This stack also contains a _thread control block_. Creating new threads is cheap, because there is no extra memory allocation apart from the page allocated for the kernel stack. Allocating pages has constant complexity.

    User Stack                       Kernel Stack
    --------------                   --------------
    
    +------------+                   +------------+  <--  MSP (stack
    |  Pthread   |                   |            |  grows downward)
    |  Control   |                   |            |
    |  Block     |                   |            |
    +------------+  <--  PSP (stack  +------------+
    |            |  grows downward)  | thread_info|
    |            |                   | struct     |
    +------------+                   +------------+  <--  PAGE_SIZE aligned

# Signals

Vega supports basic sending and receiving of signals into user applications. User must make sure that the stack used by 

# The Virtual File System