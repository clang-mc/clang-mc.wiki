[< 返回](ZH_Home) · [文本输入与输出](ZH_Text-IO)

# 标准库 API

项目提供面向数据包的 C 库子集。查看接口时以同版本 `src/resources/libc/include` 和 `src/resources/libmc/include` 中的声明为准。

| 入口 | 常用功能 | 使用注意 |
| --- | --- | --- |
| `<stdint.h>`、`<stddef.h>` | `uint8_t`、`int32_t`、`uintptr_t`、`size_t` | 参照 [ILP32 布局](ZH_C-ABI-v2) |
| `<string.h>` | `memset`、`memcpy`、`memmove`、`memcmp`、`strlen`、`strcmp`、`strcpy` | 长度按字节计。区域重叠时用 `memmove` |
| `<stdlib.h>` | `malloc`、`calloc`、`realloc`、`free`、`atoi`、`strtol` | 分配可能失败，见[内存模型](ZH_Memory-Management) |
| `<stdio.h>` | `puts`、`putchar`、`printf`、`snprintf`、`scanf`、`sscanf` | `scanf` 需要项目定义的输入模式 |
| `<stdarg.h>` | `va_list`、`va_start`、`va_arg`、`va_copy`、`va_end` | 使用 C 的默认参数提升 |
| `<math.h>` | `sqrtf`、`sinf`、`cosf`、`powf` 等 | 26.3 运行库加速部分单精度函数，调用约定不变 |
| `<mcfpu.h>` | `mc_fpu_load_a`、`mc_fpu_mul`、`mc_fpu_read_r_f32` 等 | 指定 26.3。使用[共享的浮点槽](ZH_Compute#运行库中的浮点槽)，及时读出结果 |
| `<minecraft.h>` | 目标选择器、文本、NBT 和 `exec` | 按接口约定释放引用。句柄、C 字符串和 VM 槽号分别处理 |
| `<commands.h>` | 命令绑定 | 见 `src/resources/include/commands.h` 和各命令的函数声明 |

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

## 字符串句柄与命令返回值

`String` 管理 C 字符串及其缓存。`String_FromLiteral` 适用于在对象整个生命周期内有效的字面量，复制临时缓冲区用 `String_FromCString`。两者生成的对象都要调用 `String_Release`。单独创建的 `McfStrRef` 和 `Nbt` 分别由 `McfStrRef_Release` 和 `Nbt_Release` 释放。字符串池和 NBT 池各自从槽编号 0 开始计数。它们的编号与 C 内存地址无关，创建函数返回的对象指针为 0 才表示分配失败。

```c
#include <minecraft.h>

int main(void) {
    String cmd = String_FromLiteral("say Hello from clang-mc");
    if (!cmd) return 2;
    int ok = exec(cmd);
    String_Release(cmd);
    return ok == 1 ? 0 : 1;
}
```

传给 `exec` 的命令不带开头的斜杠。命令成功时返回 1，条件不成立时返回 0，内部转换失败时返回 -1。不要传空指针。即使成功设置计分项为 42，`exec` 返回的仍然是 1。需要读取具体分数时使用 `scoreboard_players_get` 等返回数值的绑定。观察聊天输出时需要在线玩家。

## 各层职责

- `_ll_std.mch` 引入底层算术等支持。compiler-rt 处理后端所需的宽整数和浮点辅助操作。
- `_ll_libc.mch` 与 `_ll_libmc.mch` 是运行库源代码的汇编产物。完整 LTO 使用对应的 `.bc`，避免再次包含同一份实现。
- `_ll_crt.mch` 提供 C 的 `_start`，调用 `main(0, NULL)`。数据包启动过程见[运行时](ZH_Runtime)。
- `src/resources/assets/stdlib` 提供链接到包中的 Minecraft 运行时资源。省略版本时，由[兼容包](ZH_Compatibility)的覆盖目录提供对应实现。

修改 C 库后按[构建顺序](ZH_Build-and-Test)刷新产物。生成的命令绑定由 `tools/commands` 维护。
