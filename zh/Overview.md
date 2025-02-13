[< 返回](./Home.md)
# 概述

## 运行时模型
`clang-mc` 运行在 Minecraft 的 `function` 执行环境中，所有代码最终都会被转换为 `mcfunction` 文件。

- **指令执行**：`clang-mc` 代码会被翻译为 `scoreboard` 操作、`function` 调用等，类似一个虚拟机。
- **单线程模型**：Minecraft 的 `function` 机制是 **单线程的**，因此 `clang-mc` 代码也是 **顺序执行** 的，不支持多线程。


## POD 类型
`clang-mc` 唯一支持的 POD 类型为**有符号32位整型 (int32)**，由 Minecraft 原生提供。

所有寄存器、栈、堆都存储 `int32` 类型。这是因为 `int32` 是 Minecraft 唯一能够进行运算的类型。

### 例外：字符串
`clang-mc` 通过独立的字符串堆改善字符串性能，并提供与 Minecraft 游戏交互的能力。

一般的，可以通过方法`std:string/alloc_str`创建一个新字符串，方法返回一个新字符串指针。字符串需要通过`std:string/free_str`显式释放。

字符串是不可变的，也就是说，一个字符串指针在被释放前指向的数据是相同的。

示例：创建一个字符串并释放
```mcfunction
# 创建字符串
function std:string/alloc_str {string: "Hello, World!", length: 13}

# 释放字符串
scoreboard players operation r0 vm_regs = rax vm_regs
function std:string/free_str
```

