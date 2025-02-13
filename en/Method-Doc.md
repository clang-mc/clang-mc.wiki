[< Back](./Home.md)
# Standard Library API

`clang-mc` provides a set of standard library functions covering **stack operations, heap management, string handling**, and more.  
All functions adhere to the `clang-mc` calling convention and are defined under the `std` namespace.

---

## **Stack Operations (std:stack/)**

### **std:stack/load**
**Description**  
Retrieves the value of the element at `index` positions below the stack top (`index = 0` refers to the top element).

**Prototype**  
```c
int load(int index)
```

**Parameters**  
- `index`: The index relative to the stack top (`0` refers to the top element).

**Return Value**  
- Returns the value at the specified `index` in the stack.

---

### **std:stack/store**
**Description**  
Stores `value` at the position `index` below the stack top (`index = 0` refers to the top element).

**Prototype**  
```c
void store(int index, int value)
```

**Parameters**  
- `index`: The index relative to the stack top (`0` refers to the top element).  
- `value`: The value to store.

**Return Value**  
- None.

---

### **std:stack/push_XXX**
**Description**  
Pushes the value of register `XXX` onto the stack.

**Prototype**  
```c
void push_XXX()
```

**Parameters**  
- `XXX`: Register name (e.g., `r0`, `r1`, etc.).

**Return Value**  
- None.

---

### **std:stack/pop_XXX**
**Description**  
Pops the top value from the stack and stores it in register `XXX`.

**Prototype**  
```c
void pop_XXX()
```

**Parameters**  
- `XXX`: Register name (e.g., `r0`, `r1`, etc.).

**Return Value**  
- None.

---

### **std:stack/peek_XXX**
**Description**  
Reads the top value from the stack without removing it and stores it in register `XXX`.

**Prototype**  
```c
void peek_XXX()
```

**Parameters**  
- `XXX`: Register name (e.g., `r0`, `r1`, etc.).

**Return Value**  
- None.

---

### **std:stack/push_zero**
**Description**  
Pushes `0` onto the stack.

**Prototype**  
```c
void push_zero()
```

**Parameters**  
- None.

**Return Value**  
- None.

---

### **std:stack/pop_ignore**
**Description**  
Pops the top value from the stack and discards it.

**Prototype**  
```c
void pop_ignore()
```

**Parameters**  
- None.

**Return Value**  
- None.

---

## **Heap Management (std:heap/)**

### **std:heap/load**
**Description**  
Retrieves the value stored at heap address `ptr`.

**Prototype**  
```c
int load(int ptr)
```

**Parameters**  
- `ptr`: Address in the heap.

**Return Value**  
- Returns the value stored at `ptr`.

---

### **std:heap/store**
**Description**  
Stores `value` at the heap address `ptr`.

**Prototype**  
```c
void store(int ptr, int value)
```

**Parameters**  
- `ptr`: Address in the heap.  
- `value`: Value to store.

**Return Value**  
- None.

---

### **std:heap/expand**
**Description**  
Expands the heap size by `size` elements.

**Prototype**  
```c
void expand(int size)
```

**Parameters**  
- `size`: Number of elements to expand (each element is typically 4 bytes).

**Return Value**  
- None.

---

### **std:heap/shrink**
**Description**  
Shrinks the heap size by `size` elements.

**Prototype**  
```c
void shrink(int size)
```

**Parameters**  
- `size`: Number of elements to shrink (each element is typically 4 bytes).

**Return Value**  
- None.

---

## **String Handling (std:string/)**

### **std:string/alloc_str**
**Description**  
Allocates a string from the **constant string pool** and returns its reference.

**Prototype**  
```c
String alloc_str()
```

**Parameters**  
- **Minecraft Datapack Call Format**:
  ```mcfunction
  function std:string/alloc_str {string: "Hello, world!", length: 13}
  ```
  `string` is the allocated string, and `length` is its length.

**Return Value**  
- Returns a reference to the allocated string.

---

### **std:string/char_at**
**Description**  
Retrieves the character at `index` in `string`.

**Prototype**  
```c
char char_at(String string, int index)
```

**Parameters**  
- `string`: Target string.  
- `index`: Index of the character (bounds are not checked).

**Return Value**  
- Returns the character at `index`.

---

### **std:string/find**
**Description**  
Finds the character `target` in `string` and returns its index.

**Prototype**  
```c
int find(String string, char target)
```

**Parameters**  
- `string`: Target string.  
- `target`: Character to find.

**Return Value**  
- Returns the index of `target` in `string`, or `-1` if not found.

---

### **std:string/free_str**
**Description**  
Releases the memory occupied by `string` in the **constant string pool**.

**Prototype**  
```c
void free_str(String string)
```

**Parameters**  
- `string`: String to free.

**Return Value**  
- None.

---

### **std:string/get_length**
**Description**  
Retrieves the length of `string`.

**Prototype**  
```c
int get_length(String string)
```

**Parameters**  
- `string`: Target string.

**Return Value**  
- Returns the length of `string`.

---

### **std:string/merge_string**
**Description**  
Concatenates `left` and `right` strings and returns the result.

**Prototype**  
```c
String merge_string(String left, String right)
```

**Parameters**  
- `left`: Left string.  
- `right`: Right string.

**Return Value**  
- Returns the concatenated string.

---

### **std:string/print**
**Description**  
Prints `string` to all players.

**Prototype**  
```c
void print(String string)
```

**Parameters**  
- `string`: String to print.

**Return Value**  
- None.

---

### **std:string/substring**
**Description**  
Retrieves a substring from `string`.

**Prototype**  
```c
String substring(String string, int start, int end)
```

**Parameters**  
- `string`: Target string.  
- `start`: Start index (inclusive).  
- `end`: End index (exclusive).

**Return Value**  
- Returns the substring.

---

### **std:string/to_char**
**Description**  
Converts a single-character string to a `char` type.

**Prototype**  
```c
char to_char(String string)
```

**Parameters**  
- `string`: Target string (must be a single character).

**Return Value**  
- Returns the `char` value.

---

## **Other APIs**

### **std:get_item_translation_key**
**Description**  
Retrieves the translation key of the item `itemName`.

**Prototype**  
```c
String get_item_translation_key(String itemName)
```

**Return Value**  
- Returns the translation key of the item.

---

### **std:exec**
**Description**  
Executes arbitrary code.

**Prototype**  
```c
void exec(String code)
```

**Parameters**  
- `code`: Code to execute.

**Return Value**  
- None.
