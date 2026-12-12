[中文目录](ZH_Home) · [构建与测试](ZH_Build-and-Test)

# 快速开始

以下 PowerShell 示例需要已构建的 Windows 工具链。`$root` 指向包含 `build/bin` 和 `build/include` 的项目目录。使用单独的测试世界，选定目标版本后再打包。

```powershell
$root = "D:/clang-mc"
$demo = Join-Path $root "run/wiki-demo"
New-Item -ItemType Directory -Path $demo -Force | Out-Null
Set-Location $demo
$clang = "$root/build/bin/clang.exe"
$asm = "$root/build/bin/clang-mc.exe"
$includes = @("-nostdinc", "-I", "$root/build/include", "-I", "$root/build/libc/include", "-I", "$root/build/libmc/include")
```

## 用 C 返回结果

把以下内容保存为 `main.c`。

```c
#include <stdio.h>
int main(void) {
    puts("Hello from clang-mc!");
    return 42;
}
```

```powershell
& $clang -target mcasm @includes -fdeclspec -O2 -S main.c -o main.mcasm
& $asm -N demo --mc-version 1.21.4 -O2 -B pack -o demo main.mcasm
```

将 `demo.zip` 放到测试世界的 `datapacks` 目录。进服后执行 `/reload`，等待加载和定时启动完成，再运行 `/scoreboard players get rax vm_regs`，应得到 42。若目标为 26.3，把 `--mc-version` 的值替换成 `26.3`。Windows 上更新已加载的 zip 前先停服。使用 26.3 的对话框或启动时运行大型程序时，请先按[首次安装说明](ZH_Runtime)准备世界。

## 用 Mcasm 导出入口

把代码保存为 `math.mcasm`。

```mcasm
api demo:answer:
    mov rax, 40
    add rax, 2
    ret
```

```powershell
& $asm -N demo --mc-version 1.21.4 -B math-pack -o math math.mcasm
```

单独加载 `math.zip`，等 VM 初始化后调用 `/function demo:answer`。结果同样在 `rax`。需要自动启动的手写程序可以定义唯一的 `_start:`。

## 多文件与 LTO

普通跨文件函数在定义侧写 `__declspec(dllexport) int answer(void)`，引用侧写 `__declspec(dllimport) int answer(void);`。编译时传 `-fdeclspec`。导出的无参函数可以在加载后由 `/function _ll_shared:answer` 调用。若改用 LLVM 全程序链接，普通 C 声明也能跨文件解析。

```powershell
& $clang -target mcasm @includes -O2 -flto main.c helper.c -Xclang-mc=-N -Xclang-mc=demo -Xclang-mc=--mc-version -Xclang-mc=1.21.4 -o demo.zip
```

`-flto` 使用配套的 `llvm-link`、`opt` 和 `build/lib/mcasm/*.bc`。ThinLTO 暂不支持。`-nostdlib` 会跳过打包的库位码。普通多文件若重复带入完整库，会增加静态区占用。
