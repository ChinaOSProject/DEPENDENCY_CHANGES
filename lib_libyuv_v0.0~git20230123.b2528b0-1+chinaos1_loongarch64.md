# libyuv 0.0~git20230123.b2528b0-1+chinaos1

在银河麒麟桌面操作系统 V10 SP1 2503 的 `loongarch64` 主机上，用原生 GCC 8.3.0 构建。[Debian libyuv 源包](https://sources.debian.org/src/libyuv/0.0~git20230123.b2528b0-1/) 固定上游版本 `b2528b0`，沿用其 CMake 补丁、JPEG 链接规则和 SONAME。[上游源码](https://chromium.googlesource.com/libyuv/libyuv/) · [GitHub 镜像](https://github.com/lemenkov/libyuv)

按 Debian 惯例拆分为 `libyuv0`、`libyuv-dev`、`libyuv-utils`，分别提供 `libyuv.so.0`、开发文件以及 `yuvconvert` 和 `yuvconstants`。开发包额外提供 RustDesk 的 `linux-pkg-config` 构建路径使用的 `libyuv.pc`。

共享库使用旧世界 ELF ABI，`e_flags` 为 `0x3`，最高 glibc 导入为 `GLIBC_2.27`。APT 同装模拟接受本次的七个编解码包且无卸载。将运行包和开发包解包进同一隔离目录后，使用包内头文件及共享库编译和验证了 `I420ToARGB` 黑白像素转换，`yuvconstants 0.2126 0.0722` 运行成功。
