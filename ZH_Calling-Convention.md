[< 返回](ZH_Home)
# 调用约定

本节定义 mcasm 函数的参数传递与返回值规则，以及栈的使用方式。

---

### 1. 参数传递

- 提供 **8 个参数寄存器**：`r0`、`r1` … `r7`。  
- 第 1 个参数放 `r0`，第 2 个放 `r1`，以此类推。  
- 如果实参超过 8 个，则从第 9 个开始**按右→左顺序**压入栈，由调用者在调用后清理。

示例：调用 `foo(a,b,c,d,e,f,g,h,i,j)` 时，  
```mcasm
// 前 8 个放寄存器
mov r0, a
mov r1, b
…
mov r7, h
// 剩余两个参数按右→左依次压栈
mov t0, i
push t0
mov t0, j
push t0
call foo
// 清理 2 个参数
pop
pop
````

---

### 2. 返回值

* **单值返回** 放在寄存器 `rax`（通用寄存器之一）。
* **大数据或结构体**：请改写为 `void foo(AnyStruct* out_ptr, …)`，由调用者分配内存并将指针传入 `r0`。

示例：

```mcasm
// 单值返回示例
addTwo:
    // a + b
    add r0, r1    // r0 = r0 + r1
    mov rax, r0   // 返回值
    ret

// 结构体返回改写示例
// 原签名：AnyStruct foo()
// 改为：void foo(AnyStruct* dest)
foo:
    // dest 指针在 r0，按需写入内存
    mov [r0 + 0], field1
    mov [r0 + 1], field2
    ret
```

---

### 3. 栈帧与清理

* 默认不创建复杂栈帧：

  * **不自动保存**返回地址，也不隐式保存 caller-saved 寄存器。
  * 如需保存，请在函数入口使用 `push`，在出口处 `pop`。

* **调用者清理**：

  * 所有通过 `push` 的参数或临时数据，由调用者负责在 `call` 后使用 `pop` 恢复。

示例：

```mcasm
with_stack:
    // 保护调用者寄存器
    push x0
    // 局部临时区
    sub rsp, 16

    // ……函数逻辑……

    // 恢复栈
    add rsp, 16
    pop x0
    ret
```