https://elixir.bootlin.com/barebox/latest/source/README
https://elixir.bootlin.com/linux/latest/source/Documentation/admin-guide/README.rst

Vega
----

Vega is a lightweight operating system for embedded systems and memory-constrained machines. It aims to reconcile embedded development with POSIX and UNIX compliancy.

Vega is not a clone of the uCLinux project! uCLinux is fully integrated into Linux mainline. Vega is written from scratch, while adopting modern design ideas from the Linux kernel.

Features
--------

- Multitasking

- Performant and sclabale memory management
  Most allocations in the kernels are done in O(1).

- System call API enabling POSIX librarires

- ELF loader, ELF relocation

- Distinct init process

- A POSIX-based file API
  Inside barebox the usual open/close/read/write/lseek functions are used.
    This makes it familiar to everyone who has programmed under UNIX systems.

- Usual shell commands like ls/cd/mkdir/echo/cat,...

- The environment is not a variable store anymore, but a file store. It has
  currently some limitations, of course. The environment is not a real
    read/write filesystem, it is more like a tar archive, or even more like
      an ar archive, because it cannot handle directories. The saveenv command
        saves the files under a certain directory (by default /env) in persistent
          storage (by default /dev/env0). There is a counterpart called loadenv, too.
