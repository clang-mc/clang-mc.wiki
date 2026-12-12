[Home](Home) · [中文目录](ZH_Home)

# Using clang-mc

The project compiles C and Mcasm to Minecraft Java Edition datapacks. Use the [Mcasm LLVM fork](https://github.com/clang-mc/llvm-project) with the matching [assembler and runtime](https://github.com/clang-mc/clang-mc). The following example assumes a built Windows tree and ABI v2.

Save this as `main.c` in a scratch directory.

```c
int main(void) { return 42; }
```

Run these PowerShell commands from that directory. Set `$root` to your checkout.

```powershell
$root = "D:/clang-mc"
& "$root/build/bin/clang.exe" -target mcasm -S -O2 main.c -o main.mcasm
& "$root/build/bin/clang-mc.exe" -N demo --mc-version 1.21.4 -O2 -B pack -o demo main.mcasm
```

Place `demo.zip` in your test world's `datapacks` directory, run `/reload` and wait for the scheduled start. Check `/scoreboard players get rax vm_regs` for 42 and `/scoreboard players get rsp vm_regs` for 16384.

C data pointers count bytes. Raw Mcasm addresses and `rsp` count 32-bit slots. Divide a C data pointer by four to get its slot and take the remainder for the byte lane. Function pointers are opaque IDs. Rebuild all generated C assemblies, bitcode and runtime libraries together for ABI v2.

The [Chinese guide](ZH_Home) covers [building](ZH_Build-and-Test), [memory layout](ZH_Memory-Management), [instructions](ZH_Instruction-Set) and [runtime diagnostics](ZH_Runtime).
