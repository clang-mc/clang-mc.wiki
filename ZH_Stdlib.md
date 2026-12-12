[中文目录](ZH_Home) · [文本输入与输出](ZH_Text-IO)

# 标准库与运行库

项目提供面向数据包的 C 库子集。查看接口时以同版本 `src/resources/libc/include` 和 `src/resources/libmc/include` 中的声明为准。

| 入口 | 常用功能 | 使用注意 |
| --- | --- | --- |
| `<stdint.h>`、`<stddef.h>` | `uint8_t`、`int32_t`、`uintptr_t`、`size_t` | 参照 [ILP32 布局](ZH_C-ABI-v2) |
| `<string.h>` | `memset`、`memcpy`、`memmove`、`memcmp`、`strlen`、`strcmp`、`strcpy` | 长度按字节计。区域重叠时用 `memmove` |
| `<stdlib.h>` | `malloc`、`calloc`、`realloc`、`free`、`atoi`、`strtol` | 分配可能失败，见[内存模型](ZH_Memory-Management) |
| `<stdio.h>` | `puts`、`putchar`、`printf`、`snprintf`、`scanf`、`sscanf` | `scanf` 需要项目定义的输入模式 |
| `<stdarg.h>` | `va_list`、`va_start`、`va_arg`、`va_copy`、`va_end` | 使用 C 的默认参数提升 |
| `<minecraft.h>` | libmc 的目标选择器、文本、NBT 和命令绑定 | 按接口约定释放引用。句柄、C 字符串和 VM 槽号分别处理 |

## 安全地组合字符串

```c
#include <stdio.h>
#include <string.h>
int main(void) {
    char buf[32];
    int n = snprintf(buf, sizeof buf, "%08x %s", 42u, "done");
    if (n < 0 || (size_t)n >= sizeof buf) return 1;
    return strcmp(buf, "0000002a done") != 0;
}
```

检查 `snprintf` 的返回值可以发现截断。`strlen` 不计末尾零，复制为 C 字符串时为它多留一个字节。`memcpy` 不会自行补零。

## 各层职责

- `_ll_std.mch` 引入底层算术等支持。compiler-rt 处理后端所需的宽整数和浮点辅助操作。
- `_ll_libc.mch` 与 `_ll_libmc.mch` 是运行库源代码的汇编产物。完整 LTO 使用对应的 `.bc`，避免再次包含同一份实现。
- `_ll_crt.mch` 提供 C 的 `_start`，调用 `main(0, NULL)`。数据包启动过程见[运行时](ZH_Runtime)。
- `src/resources/stdlib` 提供链接到包中的 Minecraft 运行时资源。使用 `--mc-version` 选择目标版本。

修改 C 库后按[构建顺序](ZH_Build-and-Test)刷新产物。生成的命令绑定由 `tools/commands` 维护。
