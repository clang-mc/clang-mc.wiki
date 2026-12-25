[< 返回](Home)
# 🏗️ Clang-MC Wiki

欢迎来到 **Clang-MC Wiki**！

本 Wiki 详细介绍 `clang-mc` 的核心架构、汇编语法、高级工具链使用等内容，帮助你快速上手 `clang-mc`。

## 📖 目录

### 🔹 核心架构
- [概述](ZH_Overview)
- [调用约定](ZH_Calling-Convention)
- [寄存器约定](ZH_Register-Convention)
- [栈约定](ZH_Stack-Convention)
- [内存模型](ZH_Memory-Management)

### 🔹 mcasm 汇编
- [预处理与头文件](ZH_Preprocessor)
- [指令集](ZH_Instruction-Set)
- [标准库](ZH_Stdlib)

### 🔹 使用 C/C++ 进行开发
- [用 C 编写 Hello World](ZH_Quick-Start)
- [C ABI v2 与旧项目迁移](ZH_C-ABI-v2)
- [在 C 中使用 compute 与浮点运算](ZH_Compute)
- [文本输入与输出](ZH_Text-IO)
- [多文件编译与 LTO](ZH_Build-and-Test#多文件与-lto)

本节示例使用 C，工具链暂不提供完整的 C++ 标准库。

## 🚀 快速开始

准备好配套工具链后，把[第一个程序](ZH_Quick-Start)保存为 `hello.c`，运行 `clang hello.c` 即可生成 `a.zip`。

- [从源码构建与测试](ZH_Build-and-Test)
- [兼容数据包与版本选择](ZH_Compatibility)
- [数据包加载与排错](ZH_Runtime)

---

`clang-mc` 仍处于早期开发阶段，欢迎贡献文档和代码！

如有问题，请提交 [Issue](https://github.com/clang-mc/clang-mc/issues)。

祝你开发愉快！🚀
