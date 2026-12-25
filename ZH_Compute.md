[中文目录](ZH_Home) · [指令集](ZH_Instruction-Set) · [版本选择](ZH_Compatibility) · [构建与测试](ZH_Build-and-Test)

# 在 C 中使用 compute

Minecraft 26.3 的 `compute` 可以在一条命令里嵌套整数和浮点运算。Mcasm 后端会在 LLVM 把浮点运算拆成软件辅助函数之前，尝试将一段计算合并为一个 [`compute` 块](ZH_Instruction-Set#compute--单次求值)。块内可以有单精度浮点值，写回计分板的结果仍为一个 32 位整数。

本页需要同时支持块语法的 clang-mc 和支持 `-mcasm-compute-blocks` 的 Mcasm Clang。若只有旧版的 26.3 数学库支持，请先[同步两套工具](ZH_Build-and-Test)。

## 从同一段乘法看三种结果

把下面的代码存为 `quarter.c`。三个函数都乘以 `0.25f`，区别在于参数和返回值的类型。

```c
__declspec(dllexport) int quarter(int x) {
    return (int)((float)x * 0.25f);
}

__declspec(dllexport) int from_arg(float x) {
    return (int)(x * 0.25f);
}

__declspec(dllexport) float as_float(int x) {
    return (float)x * 0.25f;
}
```

使用[配套的工具链](ZH_Build-and-Test)生成汇编，再按同一版本打包。

```powershell
clang -target mcasm -O2 -Xclang-mc --mc-version -Xclang-mc 26.3 -S quarter.c -o quarter.mcasm
clang-mc -N demo -O2 --mc-version 26.3 -B pack -o demo quarter.mcasm
```

`quarter.mcasm` 中的第一个函数会生成以下代码。

```mcasm
api _ll_shared:quarter:
    compute rax {
        from_int %0, r0
        mul %1, %0, 0.25f
        from_float %2, %1
        yield %2
    }
    ret
```

查看 `pack/data/_ll_shared/function/quarter.mcfunction`。第一条命令以 `execute store result score rax vm_regs run compute default integer` 开头，第二条是 `return 1`。第一条命令的整数表达式中嵌套了浮点表达式。以 `x = -7` 为例，求值顺序如下。

| 位置 | 类型 | 值 |
| --- | --- | --- |
| `r0` | 计分板整数 | `-7` |
| `%0` | `from_int` 把整数转换为单精度数值 | `-7.0f` |
| `%1` | 浮点乘法 | `-1.75f` |
| `%2` | `from_float` 向零截断为整数 | `-1` |
| `rax` | 计分板整数 | `-1` |

在生成的命令里，最外层的 `minecraft:from_float` 接收一个 `float_provider`。它的输入是浮点乘法，乘法再通过 `minecraft:from_int` 读取计分板数值。局部值只描述依赖关系，不需要为每一步分配寄存器或写入 NBT。

两处转换都影响结果。直接用 `execute store result score` 接收 `compute default float` 的命令结果会向下取整，例中的 `-1.75f` 会变成 `-2`。显式的 `from_float` 保留了 C 向零截断的行为。另一方面，`x = 16777219` 转为单精度时先舍入到 `16777220`，乘以 `0.25f` 得到 `4194305`，直接用整数除以 4 则得到 `4194304`。

## float 参数和返回值

[C ABI v2](ZH_C-ABI-v2) 用 32 位容器保存 `float` 的 IEEE 754 位模式。例如 `1.0f` 的位模式是 `0x3f800000`。作为参数传入 `r0` 时，计分板显示的是 `1065353216`。对这个寄存器执行 `from_int` 会得到数值 `1065353216.0f`，无法还原 `1.0f`。

| 函数 | 此例中生成的调用 | 原因 |
| --- | --- | --- |
| `quarter(int)` | 一个 `compute` 块 | 整数输入，浮点中间值，整数输出 |
| `from_arg(float)` | `__mulsf3`、`__fixsfsi` | 入参已经是浮点位模式，当前块无法直接将它当作浮点值读取 |
| `as_float(int)` | `__floatsisf`、`__mulsf3` | 调用方需要在 `rax` 收到浮点位模式，块的 `yield` 只支持整数结果 |

后两个函数仍走软件浮点路径。若函数被内联，且后续代码又把结果转为整数，LLVM 可能在更大的表达式里找到可合并的部分。

## 什么时候会合并

在 Clang 一侧显式选择 26.3，并使用 `-O2` 或 `-O3`。只在最后调用 `clang-mc` 时指定版本，无法让 LLVM 重新选择指令。省略版本或指定旧版时，LLVM 保留兼容路径。手写块有独立的版本规则，见[兼容数据包](ZH_Compatibility)。

- 可合并的例子包括有符号除法后限幅、位域提取、整数转浮点后加减乘除再转回整数，以及一个 32 位整数中四个无符号字节的饱和加减、逐字节最小值或最大值、扩宽点积。
- 后端检查整数范围和有符号溢出约束。需要回绕的运算可以先在计分板上执行，后面的块读取该结果。浮点运算需要有限的范围，除法需要能排除零除数。转回 `unsigned` 时还要能证明结果非负且在有符号 32 位范围内。
- 共享子表达式可能被重复求值。后端会考虑展开成本、其他用途和寄存器需求。简单运算可能继续使用计分板。当前块不处理 `double`。

使用[完整 LTO](ZH_Build-and-Test#多文件与-lto) 时，在最终链接命令上指定目标版本。下面两条命令分别用于打包和检查驱动将运行的步骤。

```powershell
clang -target mcasm -O2 -flto -Xclang-mc --mc-version -Xclang-mc 26.3 quarter.c -o quarter.zip
clang -target mcasm -O2 -flto -Xclang-mc --mc-version -Xclang-mc 26.3 quarter.c -o quarter.zip -###
```

最后一次处理 `-x ir` 的 `-cc1` 命令中应当有 `-mcasm-compute-blocks`。若输出中另有 `mcasm-compute-math`，它负责在内联前为部分数学库函数选择 26.3 运行库实现。

## 运行库中的浮点槽

需要让一个原生浮点结果跨命令保留时，`<mcfpu.h>` 提供 `std:vm` 中的 NBT 浮点槽，例如 `fpu_a`、`fpu_b` 和 `fpu_r`。这些槽由运行库共享。下例在槽中连续完成乘法和取绝对值，最后一次性将有限结果打包为 C 的 `float`。

```c
#include <mcfpu.h>

__declspec(dllexport) float magnitude(float x) {
    mc_fpu_load_a(x);
    mc_fpu_load_b_int(2);
    mc_fpu_mul();
    mc_fpu_mov_r_to_a();
    mc_fpu_abs();
    return mc_fpu_read_r_f32();
}
```

`mc_fpu_load_a` 解包浮点位模式，`mc_fpu_load_b_int` 按整数数值转换。乘法和取绝对值各有一条原生求值命令，装载、搬移和打包另有开销。请在其他可能覆盖这些槽的调用前读出结果。

原生槽适用于有限值，不能依赖它保存 NaN 或无穷。部分 `<math.h>` 单精度函数另有特殊值处理。例如 `sqrtf` 先检查零、无穷和非法输入，在有限正数路径上才解包、求平方根、再打包。
