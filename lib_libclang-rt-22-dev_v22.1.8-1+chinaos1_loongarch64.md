# compiler-rt builtins 22.1.8-1+chinaos1 for Kylin V10 SP1 LoongArch64

Electron 43.8.10’s Chromium build needed `libclang_rt.builtins-loongarch64.a`. The compiler-rt 22.1.8 source was built with the existing Clang/LLD 22.1.8 and glibc 2.28 sysroot. The archived 151 builtins objects and the two CRT objects all have LoongArch ELF flags `0x3`. The private Clang resource directory uses a byte-identical copy of the archive.

The package follows Debian’s `libclang-rt-22-dev` resource directory layout under `/usr/lib/llvm-22/lib/clang/22/lib/linux/`. Its scope is the builtins static archive and the two CRT objects generated in this build. Linking the package’s archive into a 128-bit division probe selected `__udivti3` from `udivti3.c.o`. The linked probe ran successfully using `/lib64/ld.so.1` and requires GLIBC `2.27`. [LLVM compiler-rt 22.1.8 source](https://github.com/llvm/llvm-project/tree/llvmorg-22.1.8/compiler-rt) · [Debian libclang-rt-22-dev](https://packages.debian.org/sid/libclang-rt-22-dev)

- Artifact [libclang-rt-22-dev_v22.1.8-1+chinaos1_loongarch64.deb](/home/laevatein/ChinaOSProject/binaries/libclang-rt-22-dev/loongarch64/libclang-rt-22-dev_v22.1.8-1+chinaos1_loongarch64.deb)
- SHA-256 `a1a3771e95c89db3fe876a0446a6c12bd3db6cd01810f64442a19b701d5c53d2`
- Build and test [compiler-rt-builtins.log](/mnt/chinaos-cache/ChinaOSProject-cache/vscode-1.148.0/electron-build/oldworld-gn-preflight/logs/compiler-rt-builtins.log) · [tool-package-abi.log](/mnt/chinaos-cache/ChinaOSProject-cache/vscode-1.148.0/electron-build/oldworld-gn-preflight/logs/tool-package-abi.log)
