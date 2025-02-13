[< 返回](./Home.md)
# 标准库 API

`clang-mc` 提供了一组标准库函数，涵盖 **栈操作、堆管理、字符串处理** 等功能。所有函数均遵循 `clang-mc` 的调用约定，并在 `std` 命名空间下定义。

---

## **栈操作（std:stack/）**

### **std:stack/load**
**描述**  
获取栈顶下第 `index` 个元素的值（栈顶元素 `index = 0`）。

**原型**  
```c
int load(int index)
```

**参数**  
- `index`：要获取的元素相对于栈顶的索引（`0` 表示栈顶）。

**返回值**  
- 返回栈中对应 `index` 位置的值。

---

### **std:stack/store**
**描述**  
将 `value` 存入栈顶下第 `index` 个元素的位置（栈顶元素 `index = 0`）。

**原型**  
```c
void store(int index, int value)
```

**参数**  
- `index`：要存储的元素相对于栈顶的索引（`0` 表示栈顶）。  
- `value`：要存入的值。

**返回值**  
- 无。

---

### **std:stack/push_XXX**
**描述**  
将寄存器 `XXX` 的值推入栈顶。

**原型**  
```c
void push_XXX()
```

**参数**  
- `XXX`：寄存器名称（例如 `r0`、`r1` 等）。

**返回值**  
- 无。

---

### **std:stack/pop_XXX**
**描述**  
弹出栈顶的值，并存入寄存器 `XXX`。

**原型**  
```c
void pop_XXX()
```

**参数**  
- `XXX`：寄存器名称（例如 `r0`、`r1` 等）。

**返回值**  
- 无。

---

### **std:stack/peek_XXX**
**描述**  
读取但不移除栈顶的值，并存入寄存器 `XXX`。

**原型**  
```c
void peek_XXX()
```

**参数**  
- `XXX`：寄存器名称（例如 `r0`、`r1` 等）。

**返回值**  
- 无。

---

### **std:stack/push_zero**
**描述**  
将 `0` 推入栈顶。

**原型**  
```c
void push_zero()
```

**参数**  
- 无。

**返回值**  
- 无。

---

### **std:stack/pop_ignore**
**描述**  
弹出栈顶的值，并丢弃它。

**原型**  
```c
void pop_ignore()
```

**参数**  
- 无。

**返回值**  
- 无。

---

## **堆管理（std:heap/）**

### **std:heap/load**
**描述**  
获取堆中 `ptr` 地址处的值。

**原型**  
```c
int load(int ptr)
```

**参数**  
- `ptr`：堆中的地址。

**返回值**  
- 返回 `ptr` 位置的值。

---

### **std:heap/store**
**描述**  
将 `value` 存入 `ptr` 指定的堆地址。

**原型**  
```c
void store(int ptr, int value)
```

**参数**  
- `ptr`：堆中的地址。  
- `value`：要存储的值。

**返回值**  
- 无。

---

### **std:heap/expand**
**描述**  
扩展堆的大小，增加 `size` 个元素的存储空间。

**原型**  
```c
void expand(int size)
```

**参数**  
- `size`：要扩展的元素数量（每个元素通常为 4 字节）。

**返回值**  
- 无。

---

### **std:heap/shrink**
**描述**  
减少堆的大小，缩小 `size` 个元素的存储空间。

**原型**  
```c
void shrink(int size)
```

**参数**  
- `size`：要缩小的元素数量（每个元素通常为 4 字节）。

**返回值**  
- 无。

---

## **字符串处理（std:string/）**

### **std:string/alloc_str**
**描述**  
从 **常量字符串池** 分配一个字符串，并返回其引用。

**原型**  
```c
String alloc_str()
```

**参数**  
- **Minecraft 数据包调用格式**：
  ```mcfunction
  function std:string/alloc_str {string: "Hello, world!", length: 13}
  ```
  `string` 为要分配的字符串，`length` 为字符串长度。

**返回值**  
- 返回分配的字符串引用。

---

### **std:string/char_at**
**描述**  
获取字符串 `string` 在 `index` 处的字符。

**原型**  
```c
char char_at(String string, int index)
```

**参数**  
- `string`：目标字符串。  
- `index`：要获取的字符索引（不会检查是否越界）。

**返回值**  
- 返回 `index` 处的字符。

---

### **std:string/find**
**描述**  
在 `string` 中查找 `target` 字符，返回其索引。

**原型**  
```c
int find(String string, char target)
```

**参数**  
- `string`：目标字符串。  
- `target`：要查找的字符。

**返回值**  
- 返回 `target` 在 `string` 中的索引，未找到返回 `-1`。

---

### **std:string/free_str**
**描述**  
释放 `string` 在 **常量字符串池** 中的存储空间。

**原型**  
```c
void free_str(String string)
```

**参数**  
- `string`：要释放的字符串。

**返回值**  
- 无。

---

### **std:string/get_length**
**描述**  
获取 `string` 的长度。

**原型**  
```c
int get_length(String string)
```

**参数**  
- `string`：目标字符串。

**返回值**  
- 返回字符串的长度。

---

### **std:string/merge_string**
**描述**  
拼接 `left` 和 `right` 两个字符串，并返回新字符串。

**原型**  
```c
String merge_string(String left, String right)
```

**参数**  
- `left`：左侧字符串。  
- `right`：右侧字符串。

**返回值**  
- 返回拼接后的字符串。

---

### **std:string/print**
**描述**  
打印 `string`，显示给所有玩家。

**原型**  
```c
void print(String string)
```

**参数**  
- `string`：要打印的字符串。

**返回值**  
- 无。

---

### **std:string/substring**
**描述**  
获取 `string` 的子字符串。

**原型**  
```c
String substring(String string, int start, int end)
```

**参数**  
- `string`：目标字符串。  
- `start`：起始索引（包含）。  
- `end`：结束索引（不包含）。

**返回值**  
- 返回子字符串。

---

### **std:string/to_char**
**描述**  
将单字符字符串转换为 `char` 类型。

**原型**  
```c
char to_char(String string)
```

**参数**  
- `string`：目标字符串（必须为单字符）。

**返回值**  
- 返回 `char` 值。

---

## **其他 API**

### **std:get_item_translation_key**
**描述**  
获取物品 `itemName` 的翻译键。

**原型**  
```c
String get_item_translation_key(String itemName)
```

**返回值**  
- 返回物品的翻译键。

---

### **std:exec**
**描述**  
执行任意代码。

**原型**  
```c
void exec(String code)
```

**参数**  
- `code`：要执行的代码。

**返回值**  
- 无。
