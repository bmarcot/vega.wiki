### Smaller ELF binary

ELF loader: reduce binary file size with `-z max-page-size=256`, changes the segment alignment to 256 bytes.

### TLS resources

https://stackoverflow.com/questions/29818269
https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/Documentation/arm/kernel_user_helpers.txt#n75

### ARM assembly macros with conditional code (badr, mov32...)

See patch http://lists.infradead.org/pipermail/linux-arm-kernel/2015-May/341848.html

### Thumb2 kernel + v7m head

https://wiki.linaro.org/WorkingGroups/KernelArchived/Thumb2Guide
http://elixir.free-electrons.com/linux/latest/source/arch/arm/mm/proc-v7m.S

### Linux buddy allocator

The one we implemented for allocating physical memory. https://events.linuxfoundation.org/images/stories/pdf/lceu2012_nazarwicz.pdf

### Qemu Documentation/Platforms/ARM

https://wiki.qemu.org/Documentation/Platforms/ARM