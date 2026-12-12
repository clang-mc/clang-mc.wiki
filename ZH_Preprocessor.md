[中文目录](ZH_Home) · [指令集](ZH_Instruction-Set) · [工具链概述](ZH_Overview)

# Mcasm 预处理与头文件

这一页适用于交给 `clang-mc` 的 `.mcasm` 和 `.mch`。C 文件由配套 Clang 预处理，使用 C 自己的语法和选项。

## 一个可以直接汇编的例子

将下列内容保存为 `macros.mcasm`。正常装载后 `rax` 为 42。

```mcasm
#define INITIAL 40
#define BUMP(reg,amount) add reg, amount

_start:
    mov rax, INITIAL
#ifdef INITIAL
    BUMP(rax, 2)
#endif
    ret
```

对象宏的值只能是单个不含空白的词。带参数的宏可以产生一条完整指令，调用时把宏调用单独放在一行。函数式宏展开后还会处理对象宏。`#undef INITIAL` 取消定义。

## 引入头文件

- `#include "math"` 和 `#include <math>` 都先在当前文件所在目录查找，再检查内置目录、可执行文件目录和用 `-I` 添加的路径。省略扩展名时会尝试补上 `.mch`。
- 在头文件中单独写一行 `#once`，可防止同一个顶层输入中重复输出该文件的内容。循环引入会报错。
- 每个顶层输入有独立的宏定义。希望多个输入共享常量时，在每个输入中引入相同的头文件。多个输入仍会一起参与[静态数据布局](ZH_Memory-Management)。
- `clang-mc -I headers` 增加汇编头文件目录。`clang-mc -D path` 指定要合并的数据包资源目录。给 C 预定义宏时，在 Clang 阶段传 `-DNAME=value`。

## 条件编译与排错

`#ifdef NAME` 和 `#ifndef NAME` 检查对象宏是否已定义，用 `#endif` 结束。值为 `0` 的对象宏也算已定义。当前实现没有 `#if` 表达式、`#elif` 或 `#else` 的分支处理，未知指令可能被忽略。需要二选一时，使用两个独立的 `#ifdef` 和 `#ifndef` 块。避免嵌套条件，内层条件可能重新启用外层跳过的行。

对象宏会匹配标识符边界，带引号的命令文本也可能被替换。避免让宏名称与聊天文本、资源名或寄存器重名。行尾反斜杠可以把多行放入同一个宏定义，展开结果保留换行。

在[快速开始](ZH_Quick-Start)设置好 `$asm` 后，先用以下命令检查中间表示，再生成数据包。

```powershell
& $asm -N demo -O0 -E macros.mcasm
& $asm -N demo -O2 --mc-version 1.21.4 -B macros-pack -o macros macros.mcasm
```

`-E` 的 `.mci` 已经过汇编语法解析。宏展开造成的语法错误会先触发诊断。检查 `mov rax, 40` 和 `add rax, 2` 是否存在时，使用 `-O0` 避免常量传播改变指令形态。
