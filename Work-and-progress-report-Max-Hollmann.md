# Status by 5. 11. 2020
## MMAP
Emulate `mmap` syscall by forwarding call to host OS and, wrap result in **backend** memory and map into emulated memory.
### QFile system IO
In order to support `mmap` across all target platforms, all filesystem interactions had to be rewritten to use QFile instead of raw file descriptors, as the `mmap` syscall is unstable across host targets.

This work is mostly done.

However, I am considering dropping the syscall module entirely and rewriting it for the jump from MIPS to RISC-V.


I've played around with C bitfields in preparation for decoding RISC-V instructions, and they are a promising and readable way of decoding RISC-V's hardware-first instruction design.