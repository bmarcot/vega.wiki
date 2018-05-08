Introduction

Majix is a microkernel that implement POSIX services on microcontrollers. Its design is inspired from Linux, and many parts of its source code are merely copied from the Linux source code; and refactored to run on memory contrained devices. Many structures in Majix have their counterpart in Linux; and those structures have been rewritten to be leaner and fit in small memory.

Majix is not a uCLinux clone project! uCLinux is integrated into Linux's tree, and Majix is written from scratch (although it is strongly inspired by Linux).

Target architecture

Majix runs on recent families of ARM Cortex-M processors, supporting the ARMv7-M architecture:

- Cortex-M3
- Cortex-M4
- Cortex-M33

The kernel itself is designed to be portable to other architectures.

Supported API

Many POSIX systemcalls are already supported; and 

Majix as a complete Operating-System

Majix comes with a simple but powerful libpthread implementation. Creating new threads on microcontrollers has never been so cheap and powerful!

Trying Majix

The kernel development has a Continuous Integration flow with Travis-CI and a Cortex-M3 platform emulated in Qemu. This enable doing unit testing without the need of specific hardware. Likewise, it is very convenient to try Majix.

There are a few external dependencies to install in order to build the kernel. Alternatively, one could use the provided Docker container with all dependencies already installed.

git clone bema/majix
make
make run