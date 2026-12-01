# libaom 3.12.1-1+chinaos1

在银河麒麟桌面操作系统 V10 SP1 2503 的 `loongarch64` 主机上，用原生 GCC 8.3.0 构建。RustDesk 引用的若干 AV1 编码控制项需要新版头文件。本次通过 CMake 的 `generic` CPU 后端构建 PIC 静态库和共享库。[Debian aom 3.12.1 源包](https://sources.debian.org/src/aom/) · [AOMedia 上游源码](https://aomedia.googlesource.com/aom/) · [GitHub 镜像](https://github.com/libsdl-org/aom)

按 Debian 惯例拆分为 `libaom3` 和 `libaom-dev`。运行库提供 `libaom.so.3`，可与麒麟现有 `libaom0` 并存。开发包提供头文件、静态库、链接入口和 `aom.pc`，精确依赖同版本运行库。本次构建范围为库和开发文件。

共享库使用旧世界 ELF ABI，`e_flags` 为 `0x3`，最高 glibc 导入为 `GLIBC_2.27`。APT 同装模拟接受本次的七个编解码包且无卸载。将运行包和开发包解包进同一隔离目录后，使用包内头文件及共享库编译测试，并成功初始化与释放 AV1 解码器。
