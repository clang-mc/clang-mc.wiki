[中文目录](ZH_Home) · [构建与测试](ZH_Build-and-Test) · [兼容数据包](ZH_Compatibility)

# 数据包加载与排错

## 启动顺序

1. 如果是[兼容包](ZH_Compatibility)，先按游戏的数据包格式选中相应覆盖目录。打开 `-B` 指定目录下的 `data/minecraft/tags/function/load.json`，查找本次构建生成的加载函数。名称可能随构建改变。
2. 加载函数在 `1t` 调度 `std:init_vm`，初始化寄存器、堆、栈顶与动态调用池。使用时间功能的包可能还会调度 `std:time/init`。
3. 若有静态数据或 C ABI 标记，同一时刻还会按登记顺序运行静态加载函数。C 模式把 `shp` 设为槽 16384，在函数 ID 池保留 0，再记录静态基址。构建器将槽值直接写入 `std:vm heap[...]`，推进 `shp`，随后调用各 `cinit`。
4. 若存在 `_start`，加载函数在 `2t` 调度它。只有导出函数的包可以没有自动入口。等初始化结束后手动调用即可。

## 可复现的测试流程

在专用测试世界停服后移走旧测试包。启动 Fabric 服务器，等 RCON 就绪。需要聊天输出时让玩家在线，或用 Carpet 的 `player CodexBot spawn`。复制新包后运行 `reload`，给世界数秒完成加载，再检查状态。每次替换 zip 前先停服，避免 Windows 上旧文件被占用。

| 观察 | 命令或检查 |
| --- | --- |
| C 返回值 | `scoreboard players get rax vm_regs` |
| 栈是否平衡 | `scoreboard players get rsp vm_regs`，启动程序结束后应恢复为 16384 |
| 静态区末端 | `scoreboard players get shp vm_regs`，C 模式应介于 16384 和 131072 之间 |
| 首个静态槽与函数池 | `data get storage std:vm heap[16384]`、`data get storage std:vm int2str_pool` |
| 文本与临时状态 | `data get storage std:vm input.text`、`data get storage std:vm s1` |

上表按控制台或 RCON 写法给出，游戏聊天中需加前导斜线。`data get` 读取列表长度时不要附加数字缩放参数。指针池里首项为空字符串是 C 模式保留零编号的结果。

## 26.3 的首次安装

使用对话框资源时，先将包放到测试世界的 `datapacks` 目录，再启动服务器。仅在已启动的服务器中添加压缩包并 `reload`，可能导致 `std:input_text` 尚未注册，对话框函数无法加载。请带包重新启动后检查日志。26.3 拒绝空 NBT 键，混合列表中的普通字符串直接由队列处理，复合节点读取 `text` 和 `extra`。

若测试程序在启动时就会执行大量命令，先在未装入这个包的专用世界运行 `gamerule minecraft:max_command_sequence_length 10000000`，确认成功后正常停服。再放入压缩包并启动，保留从启动开始的完整日志。测试结束后可恢复原先的规则值。

加载函数可能早于第一条 RCON 命令执行。在新建的 26.3 世界中，我们观察到先出现 `Command execution stopped due to limit (executed 65536 commands)`，随后才出现更新规则的日志。之后的 `reload` 即使得到正确的 `rax` 和 `rsp`，也只能说明重载成功。需要验证首次启动时，应检查规则已经保存，重新启动并确认日志中没有中断。

## 常见故障

- **程序没有启动**　检查压缩包根部的 `pack.mcmeta`、函数标签和加载日志，确认目标版本正确、`_start` 只定义一次。只提供 `api` 的包需要主动调用。
- **返回值不对**　分别核对 `rax`、`rsp` 与报错日志。导出函数的命令成功值和 C 返回值不同。需要测量具体函数时用 `-fdeclspec` 和 `__declspec(dllexport)`，正常加载后运行 `function _ll_shared:函数名`。
- **跨槽写入破坏相邻字段**　记录字节地址、访问宽度、对齐、前后两个槽的值。检查是否混入旧 C 汇编、旧位码或手写地址运算。
- **运行中断**　搜索 `Command execution stopped`、`Aborted`、`Exception` 和 `Failed to load function`。重型测试可在 1.21.4 使用 `gamerule maxCommandChainLength 10000000`，在 26.3 使用 `gamerule minecraft:max_command_sequence_length 10000000`。仍中断时沿生成的调用链排查递归与异常路径。
- **输出缺失**　确认命令执行者和接收者在线。解释器记录的外部命令只能说明代码走到了该位置。
