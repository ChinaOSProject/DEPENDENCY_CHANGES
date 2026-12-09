# libE57Format 2.2.1-1+chinaos1 · loongarch64

在银河麒麟桌面操作系统 V10 SP1 2503 的 Loongson 3A5000 主机上构建。FreeCAD 1.0.2 的 `src/3rdParty/libE57Format` 提供 2.2.1 源码，生成的静态库由 Points 工作台使用。[FreeCAD 内置源码](https://github.com/FreeCAD/FreeCAD/tree/1.0.2/src/3rdParty/libE57Format) [libE57Format 上游仓库](https://github.com/asmaloney/libE57Format)

隔离构建根使用麒麟 GCC 8.3.0、CMake 3.16.3 和 Xerces-C 3.2.2。沿用 Debian 的 `libe57format-dev` 开发包命名，提供 `libE57Format.a`、公共头文件、导出头和 pkg-config 文件。静态库通过 `Requires.private` 声明 Xerces-C，开发包依赖麒麟的 `libxerces-c-dev`。[Debian 分包源码](https://packages.debian.org/source/sid/libe57format)

开发包已在麒麟 `loongarch64` 隔离根安装。测试程序使用 `pkg-config --cflags --libs --static E57Format` 编译、链接，随后创建 E57 文件并重新打开验证。
