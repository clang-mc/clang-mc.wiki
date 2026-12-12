[中文目录](ZH_Home)

# 工具链概述

`clang -target mcasm` 使用项目的 LLVM 后端，负责 C 类型、优化、调用约定和指令选择。`clang-mc` 读取 Mcasm，负责[预处理](ZH_Preprocessor)、验证、生成函数、链接运行时及输出数据包。

| 阶段 | 输入与输出 | 排查位置 |
| --- | --- | --- |
| Clang | C → LLVM IR | 用 `-S -emit-llvm` 检查 DataLayout、字段偏移和模块标记 |
| LLVM Mcasm | LLVM IR → `.mcasm` | 查看 `cabi 2`、`static`、`cinit`、`movd` 和访存 |
| 汇编与优化 | `.mcasm` → IR → `.mcfunction` | `clang-mc -E` 输出 `.mci`。用 `-g` 保留可读内部函数名 |
| 加载与链接 | 函数、资源、标签 → 数据包 | 用 `-B` 指定解包目录，按[启动顺序](ZH_Runtime)检查实际产物 |

## 优化级别

两阶段可以独立指定级别。`clang -O3 -S` 只设置 LLVM 的优化，后续仍要给 `clang-mc` 传选项。

| clang-mc | 行为 |
| --- | --- |
| `-O0` | 默认。保留便于追踪的控制流 |
| `-O1` | 优化 Mcasm IR，清理未引用的静态数据，重命名内部函数 |
| `-O2` | 再优化生成的命令和函数，可合并或移除未使用路径 |
| `-g` | 保留调试信息并抑制内部函数重命名。其他优化仍按级别执行 |

`--enable-obf` 单独控制 IR 级混淆。`api` 入口适用于外部直接调用。仅由另一数据包或动态字符串引用的 `export` 名称可能被裁剪。标签写法见[指令集](ZH_Instruction-Set)。

## 运行时边界

运行库使用目标版本对应的资源。`std:vm` 和 `vm_regs` 是共享状态，加载另一份带初始化逻辑的数据包可能重置它们。依赖共享指针的模块应打进同一数据包，调试时只在测试世界启用一份完整运行时。

下一步可以[编译示例](ZH_Quick-Start)或[从源码构建](ZH_Build-and-Test)。
