[< 返回](ZH_Home)
# 概述

**clang‑mc** 是一个专为 Minecraft 数据包开发设计的编译工具链，旨在提供更高效、更易维护的开发环境，并附带标准库来减少重复实现常见功能。

---

### 1. 背景与动机

Minecraft 数据包（Datapack）开发长期面临以下难题。

- **缺乏现代编程语言特性**
  字符串处理、浮点运算、大整数运算等都非常困难。
- **代码组织混乱**
  依赖大量手写 `/execute`、`scoreboard` 和多个 `.mcfunction` 文件来模拟流程控制、参数传递，难以复用与扩展。
- **维护成本高**
  项目成长后，文件碎片化严重，修改一处逻辑常常需跨多个文件。

本项目目标是在保留 mcfunction 平台兼容性的前提下，引入 **汇编风格 DSL（mcasm）** 与 **可选标准库**，缓解上述问题。

---

### 2. 核心组件

`clang -target mcasm` 使用项目的 LLVM 后端，负责 C 类型、优化、调用约定和指令选择。`clang-mc` 读取 Mcasm，负责[预处理](ZH_Preprocessor)、验证、生成函数、链接运行时及输出数据包。

| 阶段 | 输入与输出 | 排查位置 |
| --- | --- | --- |
| Clang | C → LLVM IR | 用 `-S -emit-llvm` 检查 DataLayout、字段偏移和模块标记 |
| LLVM Mcasm | LLVM IR → `.mcasm` | 查看 `cabi 2`、`static`、`cinit`、`movd` 和访存 |
| 汇编与优化 | `.mcasm` → IR → `.mcfunction` | `clang-mc -E` 输出 `.mci`。用 `-g` 保留可读内部函数名 |
| 加载与链接 | 函数、资源、标签 → 数据包 | 用 `-B` 指定解包目录，按[启动顺序](ZH_Runtime)检查实际产物 |

---

### 3. 亮点

- **复杂逻辑**　用 C 表达循环与分支，也可以直接编写 mcasm 代码，精确控制寄存器和函数调用。
- **静态数据**　用 `static` 集中声明数组和字符串，加载时由编译器生成的函数初始化。
- **内存模型**　C 通过字节地址访问对象，汇编用 32 位槽访问同一片内存。两者混用时参照[地址换算](ZH_Memory-Management)。

#### 优化级别

两阶段可以独立指定级别。`clang -O3 -S` 只设置 LLVM 的优化，后续仍要给 `clang-mc` 传选项。

| clang-mc | 行为 |
| --- | --- |
| `-O0` | 默认。保留便于追踪的控制流 |
| `-O1` | 优化 Mcasm IR，清理未引用的静态数据，重命名内部函数 |
| `-O2` | 再优化生成的命令和函数，可合并或移除未使用路径 |
| `-g` | 保留调试信息并抑制内部函数重命名。其他优化仍按级别执行 |

`--enable-obf` 单独控制 IR 级混淆。`api` 入口适用于外部直接调用。仅由另一数据包或动态字符串引用的 `export` 名称可能被裁剪。标签写法见[指令集](ZH_Instruction-Set)。

#### 运行时边界

运行库使用目标版本对应的资源。`std:vm` 和 `vm_regs` 是共享状态，加载另一份带初始化逻辑的数据包可能重置它们。依赖共享指针的模块应打进同一数据包，调试时只在测试世界启用一份完整运行时。

---

### 4. Hello World 示例

将下面的内容保存为 `hello.mcasm`。这里用 `inline` 嵌入一条游戏命令。

```mcasm
api demo:hello:
    inline say Hello, World!
    ret
```

运行 `clang-mc -N demo -o hello hello.mcasm`，加载 `hello.zip` 后执行 `/function demo:hello`。如果你想用 C 写同一个例子，请看[快速开始](ZH_Quick-Start)。
