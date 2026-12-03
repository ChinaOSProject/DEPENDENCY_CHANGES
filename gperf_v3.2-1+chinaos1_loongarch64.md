# gperf 3.2-1+chinaos1 for Kylin V10 SP1 LoongArch64

The archived x64 gperf failed on the Kylin host while building Electron 43.8.10. The GNU gperf 3.2 source was rebuilt without source changes and passed `make check`. The private build tree uses the resulting executable.

The package follows the host repository’s `gperf` 3.1 packaging layout for `/usr/bin/gperf`, copyright, manual page and Info manual. On the target host, the extracted binary printed `GNU gperf 3.2` and generated a C lookup function for a three-keyword input. Its ELF flags are `0x3`, the interpreter is `/lib64/ld.so.1` and its highest required GLIBC symbol version is `2.27`. The host resolved `libc.so.6`, `libm.so.6`, `libgcc_s.so.1` and `libstdc++.so.6` from the system. The package declares the host repository’s glibc 2.28 baseline. [GNU gperf source](https://ftp.gnu.org/gnu/gperf/gperf-3.2.tar.gz) · [Debian gperf](https://packages.debian.org/trixie/gperf)

- Artifact [gperf_v3.2-1+chinaos1_loongarch64.deb](/home/laevatein/ChinaOSProject/binaries/gperf/loongarch64/gperf_v3.2-1+chinaos1_loongarch64.deb)
- SHA-256 `e612478294d58348040ad5eeff97d9cbc277c1a573b782de71613239818fcb13`
- Build and test [gperf-3.2.log](/mnt/chinaos-cache/ChinaOSProject-cache/vscode-1.148.0/electron-build/oldworld-gn-preflight/logs/gperf-3.2.log) · [tool-package-abi.log](/mnt/chinaos-cache/ChinaOSProject-cache/vscode-1.148.0/electron-build/oldworld-gn-preflight/logs/tool-package-abi.log)
