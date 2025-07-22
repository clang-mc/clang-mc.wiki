[< Back](EN_Home)
# Stack Convention

This section outlines the stack behavior, stack frame structure, and performance considerations in mcasm.

---

### 1. Stack Direction & Size

* **Growth Direction**: Grows downward (toward lower addresses).
* **Initial Size**: 1 KB (256 slots of 4 bytes each).

---

### 2. Stack Frames

Stack operations are comparatively slow versus registers. To optimize performance, **avoid stack frames** in typical functions whenever possible.

---

### 3. Performance Considerations

* **Minimize Stack Usage**: Stack operations are slower than register operations.

---

### Example

```mcasm
afoo:
    // Allocate space for 4 ints on the stack
    sub rsp, 4
    
    mov [rsp + 0], 1
    mov [rsp + 1], 2
    mov [rsp + 2], 3
    mov [rsp + 3], 4

    // Function end: restore the stack
    add rsp, 4
    ret
```
