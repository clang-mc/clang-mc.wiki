[中文目录](ZH_Home) · [内存模型](ZH_Memory-Management)

# Mcasm C ABI v2

## 迁移已有项目

1. 同步配套的 LLVM 和 clang-mc。执行[重建步骤](ZH_Build-and-Test)，包括 compiler-rt、libc、libmc、CRT 和 LTO 位码。
2. 重新生成每个 C 翻译单元的 `.ll`、`.bc` 和 `.mcasm`，重新打包。旧 C 汇编没有可靠的识别标记，手工补一行 `cabi 2` 不能改变旧代码的地址运算。
3. 检查手写边界。凡是从 C 收到的**数据指针**，按字节处理。传给原始 `[reg]` 前要换算成槽号。原始汇编数组、`rsp`、`shp` 和 `push`/`pop` 沿用槽单位。
4. 若代码持久化了指针、旧槽号或回调编号，清空或重新生成这些派生数据。用[差分与服务器测试](ZH_Build-and-Test)检查运行结果。

## 类型与布局

小端 ILP32。下表的大小和对齐都以字节计。全局对象可以有更高的放置对齐。

| 类型 | 大小 | ABI 对齐 |
| --- | ---: | ---: |
| `char`、`_Bool` | 1 | 1 |
| `short` | 2 | 2 |
| `int`、`long`、`float`、指针 | 4 | 4 |
| `long long`、`double`、`long double` | 8 | 4 |

`float` 参数、返回值和内存中的 `float` 对象使用 IEEE 754 单精度位模式。26.3 的 `compute` 可以在一次求值内部直接计算浮点数。跨函数传递 `float` 时，调用约定保持不变。有关数值转换和位模式的区别，见[浮点参数和返回值](ZH_Compute#float-参数和返回值)。

`struct { char a; short b; int c; }` 的字段偏移依次为 0、2、4，总大小 8。`packed` 字段可以跨槽。数组元素按 C 的 `sizeof` 步进，`int *p` 的 `p + 1` 使字节地址加 4。函数指针是动态调用 ID，见[调用约定](ZH_Calling-Convention)。

Clang 定义 `__MCASM_ABI_VERSION__ == 2`，位码记录 `mcasm-c-abi` 模块标记，后端发射 `cabi 2`。配套 DataLayout 如下。

```text
e-p:32:32-i8:8:8-i16:16:16-i32:32:32-i64:32-f32:32-f64:32-a:0:32-n32
```

## 从字节地址到槽

有效数据指针 `p` 对应 `slot = p / 4`、`lane = p % 4`。一个槽的最低 8 位是第 0 字节。`unsigned char s[4] = {65,66,67,68}` 占用一个槽 `0x44434241`。通过字符指针把 `s[2]` 改成 `0xfe` 后，槽值为 `0x44fe4241`。`memcpy` 和不同宽度的读写必须看到同一串字节。

| 操作 | 后端行为 |
| --- | --- |
| 4 字节对齐的 32 位读写 | 一次槽读写 |
| 窄读取 | 定位低位字节，提取后按需要符号扩展或零扩展 |
| 窄写入 | 读出旧槽，替换目标字节，保留相邻字节 |
| 非对齐或跨槽 | 按已知对齐拆开并按小端顺序组合，保持访存次序 |
| 64 位整数或双精度 | 低 32 位在较低地址 |

`volatile` 约束访存的可观察次序。跨槽访问和读改写不提供原子性。C 源码要遵守对象对齐与别名规则，读任意字节串可以用 `memcpy` 复制到正确对齐的对象。

## 在内联汇编边界换算地址

引入 `<mcasm_memory.h>`。对有效数据指针，`mcasm_slot_of(p)` 给出物理槽号，`mcasm_lane_of(p)` 给出 0 到 3 的字节位置，`mcasm_slot_base(slot)` 返回该槽首字节的 C 指针。它们只进行地址换算，不修改存储。以下代码用一个对齐的数组验证这三个操作。

```c
#include <mcasm_memory.h>

int main(void) {
    _Alignas(4) unsigned char a[] = {65, 66, 67, 68};
    unsigned char *p = a + 2;
    uintptr_t slot = mcasm_slot_of(p);
    unsigned lane = mcasm_lane_of(p);
    return lane == 2 && mcasm_slot_base(slot)[lane] == 67 ? 0 : 1;
}
```

写入一个槽会改变它的全部四个字节。仅需修改其中一个字节时优先在 C 中通过 `unsigned char *` 写入。不要对函数 ID、字符串池或 NBT 池的编号做这种换算。涉及固定寄存器时请参照[内联汇编边界](ZH_Register-Convention)。

## 静态指针和多文件

`static` 定义物理槽，`cinit` 保存需要在装载时计算的指针。先放置所有输入的静态数据，再执行各段修正。数据地址按 `符号槽号 × 4 + 字节偏移` 计算。函数指针通过 `movd` 取得。含指针的库即使没有 `main` 也可以有初始化段。

非 LTO 跨文件调用请用 `-fdeclspec`，调用侧声明 `__declspec(dllimport)`，定义侧声明 `__declspec(dllexport)`。使用普通 C 声明跨文件链接时可以选完整 `-flto`，详见[多文件与 LTO](ZH_Build-and-Test#多文件与-lto)。
