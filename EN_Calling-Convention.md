[< Back](EN_Home)
# Calling Convention

This section defines the rules for parameter passing and return values in mcasm functions, as well as stack usage.

---

### 1. Parameter Passing

* There are **8 parameter registers**: `r0`, `r1`, …, `r7`.
* The 1st argument goes in `r0`, the 2nd in `r1`, and so on.
* If there are more than 8 arguments, the 9th and beyond are **pushed onto the stack in right-to-left order**, and the caller must clean up the stack after the call.

Example: calling `foo(a, b, c, d, e, f, g, h, i, j)`:

```mcasm
// First 8 arguments in registers
mov r0, a
mov r1, b
…
mov r7, h
// Push remaining arguments right-to-left
mov t0, i
push t0
mov t0, j
push t0
call foo
// Clean up 2 pushed arguments
pop
pop
```

---

### 2. Return Values

* **Single return value** is placed in the `rax` register (one of the general-purpose registers).
* **Large data or structs**: rewrite the function signature from `AnyStruct foo()` to `void foo(AnyStruct* out_ptr, ...)`, where the caller allocates memory and passes its pointer in `r0`.

Example:

```mcasm
// Single return value example
two:add:
    // compute a + b
    add r0, r1    // r0 = r0 + r1
    mov rax, r0   // return value in rax
    ret

// Struct return rewrite example
// Original signature: AnyStruct foo()
// Rewrite to: void foo(AnyStruct* dest)
foo:
    // dest pointer in r0, write fields as needed
    mov [r0 + 0], field1
    mov [r0 + 1], field2
    ret
```

---

### 3. Stack Frame & Cleanup

* By default, mcasm does **not** create a complex stack frame:

  * It **does not** automatically save the return address or caller-saved registers.
  * If you need to save registers, use `push` at the entry and `pop` before `ret`.

* **Caller Cleanup**:

  * Any arguments or temporaries pushed by the caller must be cleaned up by the caller with `pop` or `add rsp, N` after the `call`.

Example:

```mcasm
with_stack:
    // Preserve a callee-saved register
    push x0
    // Allocate 16 bytes of local space
    sub rsp, 16

    // ... function logic ...

    // Restore stack and registers
    add rsp, 16
    pop x0
    ret
```
