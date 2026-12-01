# libvpx 1.15.2-1+chinaos1

在银河麒麟桌面操作系统 V10 SP1 2503 的 `loongarch64` 主机上，用原生 GCC 8.3.0 从 [WebM 项目的 v1.15.2 源码](https://github.com/webmproject/libvpx/tree/v1.15.2) 构建。采用 RustDesk 移植分支选择的 `loongarch64-linux-gcc` 目标，同时构建 PIC 静态库和共享库。LSX、LASX 及运行时 CPU 检测均已启用。源码保持原样。

按 [Debian libvpx 源包](https://sources.debian.org/src/libvpx/) 的惯例拆分为 `libvpx11` 和 `libvpx-dev`。`libvpx11` 提供 `libvpx.so.11`，`libvpx-dev` 提供头文件、静态库、链接入口和 `vpx.pc`，精确依赖同版本运行库。本次构建范围为库和开发文件。

共享库使用旧世界 ELF ABI，`e_flags` 为 `0x3`，最高 glibc 导入为 `GLIBC_2.27`。APT 同装模拟接受本次的七个编解码包且无卸载。将运行包和开发包解包进同一隔离目录后，使用包内头文件及共享库编译测试，并成功初始化与释放 VP9 编码器。
