[中文目录](ZH_Home) · [快速开始](ZH_Quick-Start)

# 从源码构建与测试

## 工具准备

Windows 需要 C++20 编译环境、CMake、Ninja、xmake 3.0+、xrepo、Python 3 和 Git Bash。请使用项目的 [LLVM 分支](https://github.com/clang-mc/llvm-project)。两仓提交需要匹配，可在 clang-mc 的 `.github/actions/setup-mcasm-clang/action.yml` 查看 `revision` 的默认值。

下例在已设置编译环境的 PowerShell 中执行，按本机目录调整变量。

```powershell
$root = "D:/clang-mc"
$llvm = "D:/llvm-project"
$out = "D:/build/mcasm-llvm"
cmake -G Ninja -S "$llvm/llvm" -B $out -DCMAKE_BUILD_TYPE=Release -DLLVM_ENABLE_PROJECTS=clang -DLLVM_TARGETS_TO_BUILD=Mcasm -DLLVM_NATIVE_ARCH=Mcasm -DLLVM_DEFAULT_TARGET_TRIPLE=mcasm
cmake --build $out --target clang llc opt llvm-link clang-resource-headers
Set-Location $root
New-Item -ItemType Directory -Force build/bin | Out-Null
foreach ($tool in "clang","llc","opt","llvm-link") {
    Copy-Item "$out/bin/$tool.exe" build/bin/
}
xmake f -p windows -m release --toolchain=clang-cl -a x64 -y
```

## 同步运行库

从 `src/resources` 运行脚本。ABI 或后端更新时重建所有层，确认每一步退出码为零。生成文件应由源代码重新生成。

```powershell
Set-Location "$root/src/resources"
foreach ($lib in "compiler-rt","libc","libmc","crt") {
    bash "./build_$lib.sh"
    if ($LASTEXITCODE -ne 0) { throw "Failed to build $lib" }
}
Set-Location $root
xmake
```

核对 `src/resources/include/_ll_*.mch` 和实际运行使用的 `build/include`，以及 `build/lib/mcasm` 下的位码。`_ll_std.mch` 是手工维护的运行库入口。修改 `src` 后应重新执行 `xmake`。测试程序请放在 `run` 下的独立目录。

## 让终端找到配套的 Clang

如果终端还没有使用刚构建的工具链，在前面的 PowerShell 窗口中执行以下命令，设置只影响当前会话。

```powershell
$env:Path = "$root/build/bin;$env:Path"
clang --version
```

确认输出含 `Target: mcasm`。保留 `build/bin` 和头文件、库目录的相对位置。驱动会查找 `clang-mc`、`build/include`、`build/libc/include` 和 `build/libmc/include`。若自行构建了支持多个目标的配套 Clang，默认目标不同，可用 `clang -target mcasm hello.c`。普通发行版的 Clang 需要先换成包含 Mcasm 后端的版本。

## 分步调试

[快速开始](ZH_Quick-Start)中的 `clang hello.c` 会自动完成编译和打包。要检查中间文件，请在 `hello.c` 所在目录分开执行两个阶段。

```sh
clang -O2 -S hello.c -o hello.mcasm
clang-mc -N demo --mc-version 1.21.4 -O2 -B pack -o demo hello.mcasm
```

上例显式指定单一版本，便于逐个检查文件。去掉 `--mc-version 1.21.4` 即可测试[兼容包](ZH_Compatibility)。查看 `hello.mcasm`、`pack` 下的函数和最终的 `demo.zip`。用 `clang -### hello.c` 查看驱动将要调用的工具与参数。只有需要替换默认头文件搜索路径时，才需要自行组合 `-nostdinc` 和 `-I`。

## 多文件与 LTO

普通跨文件函数在定义侧写 `__declspec(dllexport) int answer(void)`，引用侧写 `__declspec(dllimport) int answer(void);`。配套驱动默认启用 `-fdeclspec`。导出的无参函数可以在加载后由 `/function _ll_shared:answer` 调用。若改用 LLVM 全程序链接，普通 C 声明也能跨文件解析。

```powershell
clang -O2 -flto main.c helper.c -o demo.zip
```

`-flto` 使用配套的 `llvm-link`、`opt` 和 `build/lib/mcasm/*.bc`。ThinLTO 暂不支持。`-nostdlib` 会跳过打包的库位码。普通多文件若重复带入完整库，会增加静态区占用。

在最终链接命令上加 `-Xclang-mc --mc-version -Xclang-mc 26.3`，可让后端在全程序优化后选择 [`compute` 块](ZH_Compute)。用 `-###` 检查最后一次编译的参数。

## 验证

| 命令 | 检查内容 |
| --- | --- |
| `xmake run clang-mc-unit` | C++ 单元测试 |
| `python tests/run_fast_tests.py` | 无服务器测试，含 IR、静态数据、资源、优化及 ABI 编译矩阵 |
| `python tests/run_input_tests.py` | 比较兼容包与显式版本的运行库文件，覆盖三档优化、版本选择及自带资源 |
| `python tests/run_sched_tests.py` | 检查计时器、调度器、标签合并与最低版本 |
| `python tests/run_compute_tests.py` | 检查块语法、版本限制、浮点运算和运行库 |
| `python tests/run_llvm_compute_tests.py` | 使用配套的 Clang、llvm-link、opt 和 clang-mc，检查普通编译、完整 LTO 和旧版本回退 |
| `python tests/run_memory_abi_tests.py` | 1、2、4、8 字节对齐和四档 LLVM 优化，每次编译上限 10 秒 |
| `python tests/run_memory_abi_tests.py --interp D:/McfInterp --host-cc C:/LLVM/bin/clang.exe --lto` | 比较固定种子的访存和分配器、字符串测试，运行 NBT、引用释放和完整 LTO 用例 |
| `python benchmark/measure_memory_abi.py --interp D:/McfInterp` | 比较整数循环、复制、字符串、格式化与 CoreMark 的命令数、代码行数及内存用量 |
| `python tests/run_datapack_tests.py --validate-only` | 检查用例清单和期望值，无需服务器 |
| `python tests/run_datapack_tests.py --case memory_abi_v2` | 在配置好的专用测试服务器执行两档 ABI 回归 |

宿主编译器必须能生成本机可执行文件。额外的内联测试对每个长度强制使用 `__builtin_memcpy_inline` 和 `__builtin_memset_inline`，再经函数指针调用 libc，分别检查目标区域和两侧字节。

差分结果和各项日志保存在 `run/memory-abi`。解释器按生成的计划顺序执行初始化，无法替代真实服务器的命令解析、调度、文本和实体行为。

性能记录在 `run/memory-profile/summary.json`。先按调度顺序执行初始化，再分别调用导出的函数。动态命令数不计启动开销。代码规模按本次访问过的函数体各计一次，栈峰值按调用期间 `rsp` 的最大降幅计算。静态槽数分为当前翻译单元和包含运行库的整个包。每个槽为 4 字节。CoreMark 只运行一次迭代并检查 CRC，不能据此给出正式跑分。

在 LLVM 构建目录准备好 `FileCheck` 等测试工具后，可运行 `python "$out/bin/llvm-lit.py" -v --timeout=10 "$llvm/llvm/test/CodeGen/Mcasm" "$llvm/clang/test/CodeGen/mcasm-abi.c"`。

服务器套件使用 `run/server`，需要单独的 Fabric 测试世界、Carpet 和本机 RCON。套件会管理服务进程并替换测试包。请勿指向正在使用的世界。详见[加载与排错](ZH_Runtime)。
