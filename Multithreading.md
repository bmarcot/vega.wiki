MULTITHREADING
===============

Logically, the CPU is running either thread code or kernel code. This document describes how exceptions and IRQs can interrupt a thread, and how Vega enables multithreading on ARM's M-class architectures.

The execution context state is defined by three sets of registers:

- The scratch registers, usually for argument passing.
- The non-scratch registers, usually to store automatic variables.
- The special registers: stack pointer (_SP_), link register (_LR_), and program counter (_PC_).

Contexts in Vega
-------

By design, Vega is different from most other RTOS when it comes to context-switching. Most kernels have one single kernel context and many thread context [needs citation, FreeRTOS?], let's call it a _1-to-Many_ design. Switching context between threads happens just before returning from an ISR, and there is only one rescheduling point taking place in the kernel.

Vega has a _1-to-1_ mapping of contexts; one kernel context per thread.  The kernel can reschedule the execution flow from **inside** the kernel context, at any time and place in the code, and not just at the boundary of an ISR. This design choice enables building more complex kernel services, like taking a mutex lock on a resource, then releasing the CPU to another kernel context (i.e. another thread) because a device is not available.

The thread context state
-------------------------

The struct `thread_context_regs` maps registers that are pushed on the current stack on exception-entry, these are the scratch and special registers. The AAPCS [1] specifies these registers must be saved by the caller during a nested procedure call. They would be clobbered by an interrupt subroutine, but it is fine because the CPU saves them on exception-entry, and respectively restores them on exception-return. The remaining registers (i.e. the non-scratch registers) are implicitly saved during the prologue of the ISR functions. Respectively, they are restored during the epilogue of the ISR functions.

The kernel context state
----------------------------

From a kernel standpoint, the ABI specification, combined with the CPU, implicitly save and restore the full thread context during an interrupt, such that no kernel code is explicitly required for that stage. However, in order to switch thread-context, the non-scratch registers of the thread context that have not been saved by the ISR functions, and the non-scratch registers currently used by ISR functions, must be saved. Likewise, the next kernel context must be restored. Because there is no easy way to know how many of the non-scratch registers have been used so far by the subroutine, it just easier to save and restore all the non-scratch registers. The struct `kernel_context_regs` maps these registers, plus the link register (_LR_) which enables context switching to happen all across the kernel code.

The kernel does not need to save any of the scratch registers during a context-switch. That's because a context-switch is a declared as a function and the scratch registers would be saved and restored by the caller initiating the context-switch, should the caller use these registers after the function call to the `switch_to` function.
