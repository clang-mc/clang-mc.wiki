[< Back](./Home.md)
# Overview

## Runtime Model
`clang-mc` runs within Minecraft's `function` execution environment, where all code is ultimately converted into `mcfunction` files.

- **Instruction Execution**: `clang-mc` code is translated into `scoreboard` operations, `function` calls, and more, functioning similarly to a virtual machine.
- **Single-Threaded Model**: Minecraft's `function` mechanism is **single-threaded**, meaning `clang-mc` code executes **sequentially**, without multithreading support.

## POD Types
The only supported POD type in `clang-mc` is a **signed 32-bit integer (int32)**, which is natively provided by Minecraft.

All registers, stacks, and heaps store `int32` values. This is because `int32` is the only data type in Minecraft that supports arithmetic operations.

### Exception: Strings
`clang-mc` improves string performance by using a separate string heap and provides interaction capabilities with the Minecraft game.

Typically, a new string can be created using the `std:string/alloc_str` function, which returns a pointer to the allocated string. Strings must be explicitly freed using `std:string/free_str`.

Strings are immutable, meaning that the data referenced by a string pointer remains unchanged until it is freed.

Example: Creating and freeing a string  
```mcfunction
# Create a string
function std:string/alloc_str {string: "Hello, World!", length: 13}

# Free the string
scoreboard players operation r0 vm_regs = rax vm_regs
function std:string/free_str
```
