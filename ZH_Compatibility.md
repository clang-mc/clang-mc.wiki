[< 返回](ZH_Home) · [快速开始](ZH_Quick-Start) · [加载与排错](ZH_Runtime)
# 📦 兼容数据包与版本选择

在[快速开始](ZH_Quick-Start)的目录运行 `clang hello.c`。默认生成一个 `a.zip`，可把同一份文件放进不同版本的世界。游戏加载数据包时选择该版本的运行库，无需每次调用函数都探测版本。

兼容包从 [PR #16](https://github.com/clang-mc/clang-mc/pull/16) 开始提供。用 `clang-mc --help` 查看 `--mc-version` 的说明。若仍显示默认版本 1.21.4，请先更新配套工具链或使用下面的单版本命令。

## 🎯 什么时候指定版本

只部署到固定服务器、需要逐个检查打包文件，或者要保留自己编写的 `pack.mcmeta` 和覆盖目录时，可以显式选择单一版本。

| 输入 | 默认兼容包 | 只为 26.3 打包 |
| --- | --- | --- |
| C | `clang hello.c` | `clang -Xclang-mc --mc-version -Xclang-mc 26.3 hello.c` |
| mcasm | `clang-mc -N demo math.mcasm` | `clang-mc -N demo --mc-version 26.3 math.mcasm` |

显式模式只链接选定版本的资源。即使显式选择 1.21.4，也与省略参数有区别。输出名用 `-o` 设置。Clang 驱动接受 `-o demo.zip`，直接调用汇编器时写 `-o demo`。

## 🧩 程序能在哪些版本运行

| 程序使用的功能 | 默认包最低版本 | 数据包主格式 |
| --- | --- | ---: |
| Hello World、普通运算、读告示牌 | [1.21.4](https://www.minecraft.net/en-us/article/minecraft-java-edition-1-21-4) | 61 |
| 原生对话框及运行库对话框入口 | [1.21.6](https://www.minecraft.net/en-us/article/minecraft-java-edition-1-21-6) | 80 |
| `stopwatch`、内置计时和调度 | [1.21.11](https://www.minecraft.net/en-us/article/minecraft-java-edition-1-21-11) | 94 |
| 生成文件中保留的 `compute` 命令 | [26.3](https://www.minecraft.net/en-us/article/minecraft-java-edition-26-3) | 121 |

需要 LLVM [自动合并 C 表达式](ZH_Compute)时，请显式指定 26.3 并启用 `-O2` 或 `-O3`。省略版本时，LLVM 保留兼容路径。手写的 `compute` 块即使在 `-O0` 也会生成原生命令，显式选择旧版本时汇编器会报错。

链接器根据生成的命令、函数标签和进度奖励中的函数引用选择最低版本。使用多项功能时取其中最高的要求。把命令写在聊天消息里不会提高要求。若显式要求过低的版本，编译器会指出需要的版本。玩家交互和加载顺序请看[文本输入与输出](ZH_Text-IO)及[首次安装](ZH_Runtime)。

`scanf` 和 `vscanf` 的普通常量选择器（如 `SCANF_BUFFER` 和 `SCANF_SIGN(0, 300, 0, 0)`）不需要对话框。选择器在运行时决定时，编译器保留所有可选分支，最低版本可能升至 1.21.6。坐标来自变量的告示牌读取也可能触发这一保守判断。如果版本要求出乎预料，可用 `clang -S hello.c` 检查是否还包含 `std:input/dialog_open`。

函数标签里标有 `"required": false` 的可选引用不会提高最低版本。例如，`std:sched/start` 作为可选项时，1.21.4 仍能加载，1.21.11 及以上会链接调度器并注册 tick 函数。如果实际差异只出现在新版本，`overlays.entries` 中还可能有一项旧版范围，ZIP 中没有对应的文件。这让旧版可以解析整个覆盖目录清单。

当前上限为 [26.3](https://www.minecraft.net/en-us/article/minecraft-java-edition-26-3) 的主格式 121。范围覆盖项目适配的正式版。任意 `inline` 命令、宏运行时拼出的函数名和用户自带资源仍需按目标版本测试。快照、未来版本以及其他模组添加的命令没有兼容保证。

## 🔍 如何检查生成的包

1. 打开 ZIP 根目录的 `pack.mcmeta`，读取 `pack.min_format` 和 `pack.max_format`。涉及旧格式时还会有 `pack_format` 和 `supported_formats`。旧版与新版字段共存的规则见 [1.21.9 格式说明](https://www.minecraft.net/en-us/article/minecraft-java-edition-1-21-9)。
2. 先查看 `data/` 的共用文件。再从 `overlays.entries` 选出范围包含目标格式的**所有**目录，将各目录的 `data/` 作为同名资源树查看。比如 1.21.4 读告示牌会使用旧文本的 JSON 解码逻辑，1.21.5 起可读取原生文本。不要把所有覆盖目录同时复制到根目录。
3. `-O1` 和 `-O2` 会逐版本去除未用到的运行库资源。如果所需的文件完全相同，兼容包可以只有版本范围，没有 `overlays`。用 `python tests/run_input_tests.py` 可对比各版本生效的文件。

## 🛠️ 附加资源

通过 `clang-mc -D 目录` 提供的同路径文件优先于内置资源。默认模式会保留附带 `pack.mcmeta` 的描述和其他自定义字段，由链接器填写版本范围。自带 `overlays` 时请显式指定 `--mc-version`，防止覆盖用户的选择规则。自动生成的覆盖目录名形如 `clang_mc_61_70`，自定义文件请避开这些目录。

显式指定版本时，链接器先读取根目录的 `data/`，再按声明顺序应用与目标版本匹配的自定义覆盖目录。未启用的目录仍会打包，其中的命令不影响最低版本。注意格式的次版本。例如 [26.2](https://www.minecraft.net/en-us/article/minecraft-java-edition-26-2) 的格式为 107.1，`"max_format": [107, 0]` 不包含它，`"max_format": 107` 则包含整个 107 系列。

根目录的元数据文件建议统一命名为 `pack.mcmeta`。链接器会规范大小写，遇到同名的多个变体会报错。`pack.png` 和压缩结构文件按原始字节复制。
