[< 返回](ZH_Home)
# 🚀 快速开始

使用 [Clang-MC 配套的 Clang](ZH_Build-and-Test)，将下面的程序保存为 `hello.c`。

```c
#include <stdio.h>

int main(void) {
    puts("Hello, World!");
    return 0;
}
```

在文件所在目录运行一条命令。

```sh
clang hello.c
```

当前目录会生成 **`a.zip`**。将它放进 Minecraft Java 版 **1.21.4** 测试世界的 `datapacks` 目录，进入世界后执行 `/reload`。等几秒，聊天栏就会显示 **Hello, World!**。

## 常见问题

- **生成了可执行文件？** 用 `clang --version` 确认目标是 `mcasm`。若是系统 Clang，请将配套工具链的 `bin` 目录放到 `PATH` 最前面，详见[工具链设置](ZH_Build-and-Test#让终端找到配套的-clang)。
- **使用其他游戏版本？** 目前省略版本会按 1.21.4 打包。使用 26.3 时运行 `clang -Xclang-mc=--mc-version -Xclang-mc=26.3 hello.c`，首次安装见[加载与排错](ZH_Runtime)。
- **想换文件名？** 运行 `clang -o demo.zip hello.c`。Windows 上更新已加载的包前请先停服。

---

## 用 Mcasm 导出入口

把代码保存为 `math.mcasm`。

```mcasm
api demo:answer:
    mov rax, 40
    add rax, 2
    ret
```

```powershell
clang-mc -N demo -o math math.mcasm
```

单独加载 `math.zip`，等 VM 初始化后调用 `/function demo:answer`。用 `/scoreboard players get rax vm_regs` 读取结果，应为 42。需要自动启动的手写程序可以定义唯一的 `_start:`。

接下来可以尝试[文本输入与输出](ZH_Text-IO)，或查看[多文件编译和分步调试](ZH_Build-and-Test)。
