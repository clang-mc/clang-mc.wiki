[< Back](./Home.md)
# Stack Conventions

## **Stack Layout**
`clang-mc` uses an **upward-growing** stack structure (unlike Windows amd64), meaning **newer data is stored at higher addresses**. When calling a function, additional parameters and local variables are stored on the stack.

The basic structure of the call stack is as follows:

```
High Address
 ┌──────────────────┐
 │  Extra Stack Space  │
 ├──────────────────┤
 │  Callee's Local Variables  │
 ├──────────────────┤
 │  Additional Parameters  │
 ├──────────────────┤
 │  Caller's Local Variables  │
 └──────────────────┘
Low Address
```

## **Parameter Passing**
- **The first 4 parameters** are passed via `r0`, `r1`, `r2`, and `r3`.
- **The 5th and subsequent parameters** are **pushed onto the stack from right to left** and must be **cleaned up by the caller after the function call**.

Example: Calling `my_function(1, 2, 3, 4, 5, 6);`
```mcfunction
# Pass the first 4 parameters
scoreboard players set r0 vm_regs 1
scoreboard players set r1 vm_regs 2
scoreboard players set r2 vm_regs 3
scoreboard players set r3 vm_regs 4

# Push additional parameters onto the stack
scoreboard players set t0 vm_regs 6
function std:stack/push_t0
scoreboard players set t0 vm_regs 5
function std:stack/push_t0

# Call the function
function my_function

# Caller cleans up the stack
function std:stack/pop_ignore
function std:stack/pop_ignore
```

## **Stack Cleanup**
- **The caller is responsible for cleaning up stack-passed parameters** (i.e., restoring `rsp` after the function call).
- **The callee must not modify stack-passed parameters**, but it may read them.

## **Stack Frame Management**
If a function needs to use local variables, it can **allocate stack space** upon entry and restore the stack before returning.

Example: Using 2 local variables inside `my_function`
```mcfunction
# Allocate two local variables
function std:stack/push_zero
function std:stack/push_zero

# Store 123 in local variable 0
scoreboard players set r0 vm_regs 0
scoreboard players set r1 vm_regs 123
function std:stack/store

# Load local variable 0 and store it in local variable 1
scoreboard players set r0 vm_regs 0
function std:stack/load
scoreboard players set r0 vm_regs 1
scoreboard players operation r1 vm_regs = rax vm_regs
function std:stack/store

# Restore the stack
function std:stack/pop_ignore
function std:stack/pop_ignore
```
