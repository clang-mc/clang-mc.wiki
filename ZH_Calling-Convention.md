[< 返回](ZH_Home)
# 调用约定

本节定义 mcasm 函数的参数传递与返回值规则，以及栈的使用方式。

---

### 1. 参数传递

按 32 位字分配参数，前八个字放 `r0` 到 `r7`。更多参数由调用方分配栈空间，额外的第一个字在被调函数入口处的 `[rsp]`。返回后调用方回收这部分空间。宽参数、隐藏的结构体返回地址等都会影响后续参数的位置。

`demo:stack_arguments` 只演示第九和第十个字的位置，不读取前八个参数。直接调用它后 `rax` 为 19。

```mcasm
api demo:stack_arguments:
    sub rsp, 2
    mov [rsp], 9
    mov [rsp+1], 10
    call add_stack_words
    add rsp, 2
    ret

add_stack_words:
    mov rax, [rsp]
    add rax, [rsp+1]
    ret
```

---

### 2. 返回值

32 位结果放在 `rax`。64 位标量的低字在 `rax`，高字在 `t0`。结构体或特殊类型应检查配套 Clang 产生的 LLVM IR 中的 `sret`、`byval` 和最终汇编。手写接口可显式传输出指针，按[数据指针规则](ZH_C-ABI-v2)换算地址。

若 LLVM IR 标有 `byval`，调用方先在自己的栈帧内复制实参，再传副本的字节地址。即使另一个参数指向原始对象，被调方写副本也不会改变原始对象。大块复制可能调用 `memcpy`，这类调用不走尾调用优化。`sret` 参数则指向接收结果的缓冲区，写入结果对调用方可见。

```mcasm
addTwo:
    mov rax, r0
    add rax, r1
    ret
```

---

### 3. 栈帧与清理

调用方若要在返回后继续使用参数寄存器或临时寄存器的旧值，应显式保存。被调方使用 `x0` 到 `x15` 时需恢复它们。`ret` 结束当前过程。Minecraft 的函数命令返回值与 C 的 `rax` 应分开检查。

调用者回收为额外参数分配的栈空间。被调函数在返回前撤销自己的局部空间，按相反顺序恢复已保存的寄存器。分配单位与示例见[栈约定](ZH_Stack-Convention)，寄存器清单见[寄存器约定](ZH_Register-Convention)。

---

### 4. 可变参数

遵守 C 的默认参数提升。可变参数函数会把尚未用于固定形参的参数寄存器保存到连续区域，紧邻来访的栈参数。`va_list` 使用字节地址。每个 32 位字前进 4 字节，64 位占两个字。使用 `va_start`、`va_arg`、`va_copy` 和 `va_end`，避免依赖某次编译中的栈偏移。

---

### 5. 调用与回调

`call label` 使用静态目标。`movd r1, label` 得到当前 VM 的函数 ID，`calld r1` 动态调用它。C 模式下编号 0 保留给空函数指针。编号只在当前 VM 初始化周期内有效，不能按数据指针解引用。

```mcasm
api demo:callback:
    movd r1, increment
    mov r0, 8
    calld r1
    ret

increment:
    mov rax, r0
    add rax, 1
    ret
```

---

### 6. 函数别名与函数指针

同一翻译单元中，直接指向函数的别名与原函数共享回调编号。静态初始化、取地址和间接调用都遵守这一规则。数据对象的别名仍得到字节地址。后端直接解析同一模块内的符号引用，因此名为 `add` 的别名不会改写加法指令。间接调用使用 `calld`，即使后面紧接 `return` 也要保留返回路径。当前无法通过间接跳转实现 `musttail`，后端会给出诊断。涉及跨文件导出时，优先使用[明确的导入和导出声明](ZH_Build-and-Test#多文件与-lto)。

```c
typedef int (*callback)(int);
static int increment(int n) { return n + 1; }
static int alias_inc(int) __attribute__((alias("increment")));
static callback volatile saved = alias_inc;

int main(void) {
    if (!saved || saved != increment) return 1;
    return saved(41) == 42 ? 0 : 2;
}
```

可用 `-O0 -S` 查看汇编。`cinit` 中的 `movd` 取得函数编号。加载后 `saved` 与 `increment` 一致，间接调用得到 42，`main` 返回 0。
