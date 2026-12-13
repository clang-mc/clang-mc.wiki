[中文目录](ZH_Home) · [标准库](ZH_Stdlib)

# 文本输入与输出

`puts`、`putchar`、`printf` 最终通过 Minecraft 命令输出。检查聊天消息时需要在线接收者。`snprintf` 用于写入 C 缓冲区，可以直接校验长度和内容。

## 读取告示牌

```c
#include <stdio.h>
int main(void) {
    char buf[7] = {0};
    if (scanf(SCANF_SIGN(0, 300, 0, 0), "%7c", buf) != 1) return 91;
    if (buf[0] != 'A' || buf[2] != 'B' ||
        buf[4] != 'C' || buf[6] != 'D') return 92;
    return buf[1] * 10000 + buf[3] * 100 + buf[5];
}
```

让所在区块保持加载。正面第 0 行若依次包含 A、制表符、B、换行、C、回车、D 七个字符，结果是 `9 × 10000 + 10 × 100 + 13 = 91013`。`%7c` 读取七个字符，不额外写入结尾零。要当作 C 字符串使用时请分配八字节并设置 `buf[7] = 0`。

## 输入模式

普通常量输入不会引入原生对话框依赖。使用动态选择器或自定义模式时，请核对[最低游戏版本](ZH_Compatibility)。

| 选择器 | 数据来源 |
| --- | --- |
| `SCANF_BUFFER` | 已准备好的 `std:vm input.text` |
| `SCANF_SIGN(x,y,z,line)` | 告示牌正面指定行 |
| `SCANF_BOOK(page)`、`SCANF_LECTERN(x,y,z,page)` | 手持书或讲台书页 |
| `SCANF_ITEM_NAME` | 手持物品自定义名称 |
| `SCANF_KEYBOARD` | 通过 `/trigger std_input_kb` 交互的键盘 |
| `SCANF_DIALOG`、`SCANF_DIALOG_ALL` | 1.21.6 起的对话框，针对自身或全部玩家 |
| `SCANF_PLAYER_KEYS`、`SCANF_PLAYER_KEYS_NEAREST` | 玩家按键位掩码，要求 1.21.2 及以上 |
| `SCANF_PLAYER_SLOT`、`SCANF_PLAYER_YAW100`、`SCANF_PLAYER_PITCH100` | 选中栏位、偏航或俯仰角乘 100 |
| `SCANF_PLAYER` | 按键、栏位、偏航、俯仰的组合 |

从 C 字符串解析时用 `sscanf("123", "%d", &value)`。当前扫描接口支持整数、指针、字符、字符串、字符集合、`%n` 和 `%%`，不支持浮点或宽字符转换。给 `%s` 和 `%[ ]` 设置与缓冲区相符的最大宽度。

排错时先检查目标版本和执行者，再看 `/data get storage std:vm input.text`。旧版本告示牌中的序列化文本和 C 看到的控制字符有不同表现形式。测试参考 `tests/cases/libc_scanf_buffer.c`。
