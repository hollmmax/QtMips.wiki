# Status by 2020-03-11

The primary focus so far has been on the memory model.

The main task as assigned by P. Pisa:
* Datatype for address
* Datatype for register value
* Redesign of memory access API to better support wider accesses.

## Address datatype
It represents an address used by the simulated program. A newtype of uint64_t with implemented operations that are reasonable for an address. All conversions are explicit. The type has been propagated to the whole codebase. To make the propagation possible, all Qt connects have been upgraded from Qt4 macros (which issue runtime warning on a type mismatch) to Qt5 function that uses method references and performs type checking at compile time.
https://github.com/hollmmax/QtMips/blob/dupakjak/qtmips_machine/memory/address.h
Classes that are used for memory accesses were split into 2 groups: **Frontend** - possibly accessible by the simulated program, addressed by the new type and **backend** which represents a physical device and is addressed by offset within the given device. For backend addressing size_t is used and for clarity typedef `Offset` has been used.

More details can be also found here https://github.com/cvut/QtMips/issues/9.

Given changes have been review by Max Hollmann via PR and merged to develop the master branch (hollmmax/QtMips/master).

## Register value type
A type that holds a register value.  Semantics is well explained in the source. TLDR downcasting to `RegisterValue` form an integral value is implicit as it loses type information. Upcast have to be explicit.
https://github.com/hollmmax/QtMips/blob/dupakjak/qtmips_machine/register_value.h

Changes are finished in dupakjak branch.

## Memory access API
It was decided on a meeting that API will mimic that of POSIX read/write (e.g. destination source and size).
The new API was designed and implemented for cache and frontend->backend transition. It was decided, that peripheries will be internaly only uint32_t accessible but wrapper emulating function was implemented. Only the LCD display is now remaining to switch.
These changes required a lot of refactoring and a lot of new functionality was edited and simple addition would be unmaintainable. For example, cache implementation was simplified and the cache policy was separated into an independent class.
I also applied a significant amount of renaming, especially when the current name took me more than 2 minutes to understand (mostly unnecessary abbreviations were expanded).

Most of the changes are finished, now I will finish the LCD display, check and debug the code to pass all tests (and maybe add a few more for new classes). Also, some endianness issues need to be finished.

Once this package of changes is finished and reviewed, it will be merged into Qt edition and we will move onto MIPS incompatible changes.

Currently, my text editor measures 88h of work in code. This does not include studies of specification, Qt documentation, SO visits, and meetings.
Also, in Advanced Computer Achitectures (PAP) I have decided to implement HW to make simple CPU in Verilog in RISC-V to deepen my understanding.