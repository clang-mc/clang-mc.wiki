[< Back](Home) · [简体中文](ZH_Home)
# 🏗️ Clang-MC Wiki

Clang-MC compiles C and Mcasm into Minecraft Java Edition datapacks. Install the [Mcasm Clang fork](https://github.com/clang-mc/llvm-project) together with the matching [assembler and runtime](https://github.com/clang-mc/clang-mc). Put the toolchain's `bin` directory first on your `PATH` and check that `clang --version` reports `Target: mcasm`.

## 🚀 Hello World

Save this as `hello.c`.

```c
#include <stdio.h>

int main(void) {
    puts("Hello, World!");
    return 0;
}
```

```sh
clang hello.c
```

Move `a.zip` into your Minecraft Java Edition world's `datapacks` folder. Join the world and run `/reload`. After a few seconds, you should see **Hello, World!** in chat.

With the [compatible pack](ZH_Compatibility) linker, this example targets 1.21.4 through 26.3. Older builds default to 1.21.4. To target one release, run `clang -Xclang-mc=--mc-version -Xclang-mc=26.3 hello.c`. See [first-time setup](ZH_Runtime) for 26.3.

## 📖 C ABI v2

C data pointers count bytes. Raw Mcasm addresses and `rsp` count 32-bit slots. Divide a C data pointer by four to get its slot and take the remainder for the byte lane. Function pointers are opaque IDs. Rebuild all generated C assemblies, bitcode and runtime libraries together for ABI v2.

The [Chinese guide](ZH_Home) covers [building](ZH_Build-and-Test), [memory layout](ZH_Memory-Management), [instructions](ZH_Instruction-Set) and [runtime diagnostics](ZH_Runtime).
