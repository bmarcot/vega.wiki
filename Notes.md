### Smaller ELF binary

ELF loader: reduce binary file size with `-z max-page-size=256`, changes the segment alignment to 256 bytes.

### TLS resources

https://stackoverflow.com/questions/29818269
https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/Documentation/arm/kernel_user_helpers.txt#n75

### ARM assembly macros with conditional code (badr, mov32...)

See patch http://lists.infradead.org/pipermail/linux-arm-kernel/2015-May/341848.html