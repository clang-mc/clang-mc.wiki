[项目首页](Home) · [English](EN_Home)

# clang-mc 中文文档

| 任务 | 建议阅读 |
| --- | --- |
| 从 C 或 Mcasm 生成第一个数据包 | [快速开始](ZH_Quick-Start) |
| 理解 Clang、clang-mc 和优化选项 | [工具链概述](ZH_Overview) |
| 重建编译器与运行库、运行回归 | [构建与测试](ZH_Build-and-Test) |
| 迁移旧 C 文件、读写结构体或函数指针 | [C ABI v2](ZH_C-ABI-v2) · [内存模型](ZH_Memory-Management) |
| 打印消息、读取书和告示牌、使用字符串 | [标准库](ZH_Stdlib) · [文本输入与输出](ZH_Text-IO) |
| 展开宏、引入汇编头文件、检查中间表示 | [预处理与头文件](ZH_Preprocessor) |
| 写汇编或审阅编译结果 | [指令集](ZH_Instruction-Set) · [寄存器](ZH_Register-Convention) · [调用约定](ZH_Calling-Convention) · [栈](ZH_Stack-Convention) |
| 定位加载、静态数据或运行错误 | [数据包加载与排错](ZH_Runtime) |

**版本提示**　这里的 C 示例要求配套的 ABI v2 工具链。若预定义宏 `__MCASM_ABI_VERSION__` 缺失，请先查阅[迁移说明](ZH_C-ABI-v2)。独立的手写 Mcasm 仍以槽寻址。
