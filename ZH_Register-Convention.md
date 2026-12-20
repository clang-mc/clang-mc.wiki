[< 返回](ZH_Home)
# 寄存器约定

本节列出所有 mcasm 可用寄存器及其使用规范。

---

### 1. 通用寄存器

| 类型           | 寄存器列表                              | 说明                                 |
|--------------|-----------------------------------------|------------------------------------|
| Caller-saved | `r0` `r1` … `r7`, `t0` … `t7`           | 参数寄存器 & 临时寄存器，由调用者保存 |
| Callee-saved | `x0` `x1` … `x15`                       | 被调用者需保存后恢复                   |

示例：
```mcasm
idkWhatImDoing:
    // x0 和 x1 为 callee-saved，需要手动保护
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

### 2. 特殊用途通用寄存器

| 寄存器   | 含义      |
| ----- | ------- |
| `rsp` | 栈顶的物理槽号，初始值 16384 |
| `rax` | 标量返回值或宽返回值的低 32 位。高 32 位用 `t0` |
| `shp` | 静态区下一个空槽，详见[内存模型](ZH_Memory-Management) |

`rax` 可以用于 `push`、`pop` 和 `peek`。`rsp` 和 `shp` 不能用作这三条指令的操作数。

---

### 3. 编译器保留寄存器

| 寄存器            | 说明           |
| -------------- | ------------ |
| `s0` `s1`…`s4` | 编译器内部使用，不可修改 |

这些名字只供编译器生成的命令使用，汇编解析器不将它们识别为用户寄存器。

---

### 4. LLVM 保留 storage

| storage | 说明 |
| ------- | ---- |
| `storage std:vm ls0` | LLVM 专用临时 storage，永久保留 |

`std:vm ls0` 中的 `ls` 表示 *llvm-saved storage*。该 storage 只允许 LLVM 后端在生成代码时使用；用户代码、内联汇编、运行时支持代码和标准库实现都不应读写、清空或复用它，也不应依赖其中保存的任何内容。

## 内联汇编边界

C 内联汇编发出的每条 `inline` 命令都必须遵守[指令集的顺序执行约定](ZH_Instruction-Set#inline--内联目标代码)。`volatile` 和寄存器破坏列表不能声明提前返回。需要根据命令结果决定是否返回时，先用输出约束把结果交给 C，再在 C 中判断并返回。

`"r"(x)` 是输入值。若模板需要把它写入 storage，应把占位符用在值位置，例如 `data modify storage demo:state n set value %0`。把输入值拼到 `scoreboard players get %0 vm_regs` 会把数值误当成计分项名称。需要写入编译器分配的输出寄存器时使用输出约束 `"=r"`。

模板中的 `function` 还可能改写固定寄存器。Clang 只看约束，无法从命令文本推断被调用函数的副作用。下面的 `std:input/length` 将长度写入 `rax`，因此除了声明接收长度的输出，还要把 `rax` 列入破坏列表。这个示例在没有输入时返回 0。

```c
int main(void) {
    int len;
    __asm__ volatile (
        "inline function std:input/length\n"
        "inline scoreboard players operation %0 vm_regs = rax vm_regs"
        : "=r"(len)
        :
        : "rax"
    );
    return len;
}
```

例如在 `malloc` 之后调用 `std:_internal/nbt_alloc`，指针和新槽号都可能通过 `rax` 返回。漏写破坏列表会让编译器以为指针仍然可用。新分配的第一个槽号通常为 0，这时调用者可能把有效对象误判为空指针。可用 `libmc_nbt_heap_probe_o0` 和 `libmc_say_trace_o0` 复测。

不要把 `s0` 到 `s4`、`ls0` 或未经声明的临时寄存器当作跨调用存储。`x14` 和 `x15` 在需要局部重新对齐或变长栈的函数中可能被用作帧基址。另见[调用约定](ZH_Calling-Convention)。
