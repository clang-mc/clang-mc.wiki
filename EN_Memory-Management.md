[< Back](EN_Home)
# Memory Model

This section describes mcasm's memory layout, heap allocation strategy, and addressing modes.

---

### 1. Address Space

* mcasm does **not** differentiate between `.text`, `.data`, or `.bss` segments; all memory resides in a single linear space.
* **Static data** is placed by the compiler and can be accessed at runtime via labels:

```mcasm
static arr [1,2,3,4,5]
static str "Hello"

staticAccess:
    mov r0, str       // r0 = address of static string
    call print
    ret
```

---

### 2. Heap Allocation (`malloc`/`free`)

* **Initial heap size**: 3 KB, sharing 4 KB total with the 1 KB stack.
* **Strategy**: First‑Fit allocation
* **Growth**: When insufficient, double the heap size (4 KB → 8 KB → 16 KB …)
* **Free**: Marks blocks as free but does not coalesce adjacent blocks

Example:

```mcasm
useHeap:
    // Allocate 16 bytes on the heap
    mov r0, 16
    call malloc     // rax = allocated address

    // Use the memory
    mov [rax], 42

    // Free the block
    mov r0, rax
    call free
    ret
```

---

### 3. Addressing Modes

Supports full x86-style addressing:

* Register indirect: `mov r0, [r1]`
* Base + offset: `mov r0, [r1 + 8]`
* Register + register: `mov r0, [r1 + r2]`
* Immediate offset: up to `±2 147 483 647`

Example:

```mcasm
accessAddr:
    mov r1, base
    mov r2, index
    mov r0, [r1 + r2]   // Access array element by variable index
    ret
```

---

### 4. Data Types & Alignment

* **Primitive type**: only `int32` (4 bytes).
* **Alignment**: no special alignment requirements.
* **Extended types** (`int64`, `float`, `double`, etc.) are provided by the standard library.

---

### 5. Static Data Initialization

* **Declaration forms**:

  * Array: `static data [1,2,3]`
  * String: `static str "Hello"` (automatically null-terminated)

Example:

```mcasm
static nums [10,20,30]
static msg "Hi!"
```
