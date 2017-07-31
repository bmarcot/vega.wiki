
# The system call API

The API is designed to preserve the scratch registers holding the
system calls arguments, and pass these registers unclobbered to the syscall
implementing function. Depending on the syscall function, it saves the storing and loading
to memory of up to 4 CPU registers.

Also, the syscall number of parameters is encoded into the SVcall instruction,
making the retrieval of arguments from the kernel faster.

The syscall number itself is stored in one of the free scratch register for syscalls
with up to 3 arguments. Syscalls with more than 3 arguments will store the
syscall number on the user stack, right after any remaining syscall arguments.


    +-----------+
    | Syscall NR
    +-----------+


    +------------+
    | Argument 0 |  r0
    +------------+
    | Syscall NR |  r1
    +------------+

    +------------+
    | Argument 0 |  r0
    +------------+
    | Argument 1 |  r1
    +------------+
    | Syscall NR |  r2
    +------------+

# The multithreading model
