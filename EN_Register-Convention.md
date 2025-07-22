[< Back](EN_Home)
# Register Convention

This section lists all registers available in mcasm and their usage conventions.

---

### 1. General Registers

| Type         | Registers                     | Description                                              |
| ------------ | ----------------------------- | -------------------------------------------------------- |
| Caller-saved | `r0` `r1` … `r7`, `t0` … `t7` | Parameter & temporary registers, preserved by the caller |
| Callee-saved | `x0` `x1` … `x15`             | Registers that the callee must save and restore          |

Example:

```mcasm
idkWhatImDoing:
    // x0 and x1 are callee-saved; protect them manually
    push x0
    push x1

    mov x0, r0
    mov x1, r1
    mov r0, x1
    mov r1, x0

    pop x1
    pop x0
    ret
```

---

### 2. Special Registers

| Register | Meaning               | Description                                        |
| -------- | --------------------- | -------------------------------------------------- |
| `rsp`    | Stack Pointer         | Memory is in 4-byte units; the stack has 256 slots |
| `shp`    | Heap Capacity Pointer | Indicates current heap size, initially 3 KB        |
| `sbp`    | Static Data Base      | Base address for accessing `static`-declared data  |

---

### 3. Compiler-Reserved Registers

| Registers        | Description                                    |
| ---------------- | ---------------------------------------------- |
| `s0` `s1` … `s4` | Used internally by the compiler; do not modify |

> **Note**: Neither compiler-reserved nor special registers support `push`/`pop` operations.