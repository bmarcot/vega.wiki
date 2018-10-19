# The `printk` function and the `pr_xxx` macros

The kernel manages log messages into a circular-buffer. The kernel can push messages to the buffer and pop messages from the buffer, like in a FIFO. Reading a message from the buffer removes that message from the storage. The oldest messages in the buffer would be removed in case new messages are written but no storage is available at that time. The messages written to the buffer can be printed synchronously to the console.

A message has a timestamp and a priority. The highest priority level is 0. It is possible to store messages in the buffer that has a priority higher than a given threshold. It is also possible to print messages to the console in the same way. The two defines that gate the printing are _**CONFIG_MESSAGE_LOGLEVEL_DEFAULT**_ and _**CONFIG_CONSOLE_LOGLEVEL_DEFAULT**_. Note that it is only possible to print messages to the console that are also stored in the buffer; as such defines shall be set accordingly (i.e. _**CONFIG_MESSAGE_LOGLEVEL_DEFAULT**_ must be greater-equal than _**CONFIG_CONSOLE_LOGLEVEL_DEFAULT**_).

Calling the `pr_xxx` macros when the default level of logging is higher (numerically lower) than the macro's level will produce no code in the binary. This enables a fine-grained level of printing and can reduce the size of binaries.

# The `pr_devel` function to debug

The `pr_devel` function is intended for debug and development purpose, and it shall use a different channel to output strings. Currently, `pr_devel` uses the ARM semi-hosting library. Note that messages printed with `pr_devel` are synchronous, won't be stored in the buffer, and cannot be retrieved later.

# Example

```
#define CONFIG_MESSAGE_LOGLEVEL_DEFAULT LOGLEVEL_INFO
#define CONFIG_CONSOLE_LOGLEVEL_DEFAULT LOGLEVEL_ERR

int foo(void)
{
        /* Message is always stored in buffer and outputs to the console */
        printk("Lorem ipsum\n");

        /* Message is stored in buffer but does not output to console */
        pr_warn("This is a warning!\n");

        /* This line does not produce any code in binary */
        pr_notice("Ignore this line\n");

        return 0;
}
```

# Reading log messages from the userspace