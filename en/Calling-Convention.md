[< Back](./Home.md)
# Calling Convention

## Parameter Passing

### **Register Passing**
- The first **4** parameters are passed using the following registers:
    - 1st parameter → `r0`
    - 2nd parameter → `r1`
    - 3rd parameter → `r2`
    - 4th parameter → `r3`
- Any additional parameters are passed via the stack.

### **Stack Passing**
- Parameters exceeding the register limit are pushed onto the stack **from right to left**.

Example: Calling `foo:foo(1, 2, 3, 4, 5, 6)`
```mcfunction
# Pass parameters via registers
scoreboard players set r0 vm_regs 1
scoreboard players set r1 vm_regs 2
scoreboard players set r2 vm_regs 3
scoreboard players set r3 vm_regs 4
# Pass additional parameters via stack
scoreboard players set t0 vm_regs 6
function std:stack/push_t0
scoreboard players set t0 vm_regs 5
function std:stack/push_t0

function foo:foo
```

## Return Value
- **Return values** are stored in `rax`.

## Caller / Callee Conventions

### **Caller**
- Responsible for saving **caller-saved registers** (`rax, r0, r1, r2, r3, t0, t1, t2, t3`).
- Passes arguments according to the calling convention.

### **Callee**
- `clang-mc` does **not** have **callee-saved registers**.
- Handles return values.
- Ensures stack balance.

## Stack Layout

During a function call, the stack is structured as follows (high address → low address):

```
+---------------------+  <- Stack Top (Higher Address)
|  Callee-Saved Registers |
+---------------------+
|   Stack-Passed Arguments   |
+---------------------+
|  Caller-Saved Registers  |
+---------------------+  <- Stack Bottom (Lower Address)
```

The callee must ensure **stack balance** on all function exit paths.

Specifically:
```mcfunction
...
# Before function call, rsp = 4
function foo:foo
# After function call, rsp = 4
...
```

Unlike register-passed parameters, **stack-passed parameters must not be modified or popped by the callee**.

Specifically:
```mcfunction
...
# Before function call, stack = [1, 2, 3, 4, 5, 6]
function foo:foo
# After function call, stack = [1, 2, 3, 4, 5, 6]
...
```

To maintain stack balance, the callee should clean up resources before exiting.

Example:
```mcfunction
...
# Clean up resources
execute if score rax vm_regs matches -1 run function std:stack/pop_ignore
execute if score rax vm_regs matches -1 run return 0
...
```

## Example

```mcfunction
# Example: Calling `void foo:foo(int a, int b)`
scoreboard players set r0 vm_regs 123
scoreboard players set r1 vm_regs 456
function foo:foo
```

## Notes
- Before calling a function, ensure that all **caller-saved registers** are backed up; otherwise, their values may be overwritten.
- Ensure that the stack is restored to its original state before returning from a function to avoid stack imbalance errors.
- If a function has multiple return paths, all paths must properly clean up the stack.
