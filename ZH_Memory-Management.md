[< 返回](ZH_Home)
# 内存模型

本节描述 mcasm 的内存布局、堆分配策略与寻址方式。

---

### 1. 地址空间

- mcasm 不区分 `.text`、`.data`、`.bss`，所有内存都在同一线性空间。  
- **静态数据**由编译器统一放置，运行时可通过标签访问：

```mcasm
static arr [1,2,3,4,5]
static str "Hello"

staticAccess:
    mov r0, str       // r0 = 静态字符串地址
    call print
    ret
````

---

### 2. 堆分配（malloc/free）

* **初始堆大小**：3 KB，默认与 1 KB 栈共用 4 KB 内存。
* **策略**：First‑Fit
* **扩展**：不够时翻倍扩展（4 KB → 8 KB → 16 KB …）
* **释放**：标记空闲，不合并相邻块

示例：

```mcasm
useHeap:
    // 在堆上分配 16 字节
    mov r0, 16
    call malloc     // rax = 分配地址

    // 使用
    mov [rax], 42

    // 释放
    mov r0, rax
    call free
    ret
```

---

### 3. 寻址方式

支持完整 x86 风格寻址：

* 寄存器间接：`mov r0, [r1]`
* 基址 + 偏移：`mov r0, [r1 + 8]`
* 寄存器 + 寄存器：`mov r0, [r1 + r2]`
* 立即数偏移：最大 `±2 147 483 647`

示例：

```mcasm
accessAddr:
    mov r1, base
    mov r2, index
    mov r0, [r1 + r2]   // 通过变量下标访问数组
    ret
```

---

### 4. 数据类型与对齐

* **基础类型**：仅支持 `int32`（4 字节）。
* **对齐**：无特殊对齐要求。
* **拓展类型**：`int64`、`float`、`double` 等由标准库提供。

---

### 5. 静态数据初始化

* **声明方式**：

  * 数组：`static data [1,2,3]`
  * 字符串：`static str "Hello"`（自动以 `0` 结尾）

示例：

```mcasm
static nums [10,20,30]
static msg "Hi!"
```