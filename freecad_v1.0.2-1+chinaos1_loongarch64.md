# FreeCAD 1.0.2-1+chinaos1 · loongarch64

在银河麒麟桌面操作系统 V10 SP1 2503 的 Loongson 3A5000 上原生编译。选择 FreeCAD 1.0.2 以使用本机旧世界 ABI 的 GCC 8.3.0、CMake 3.16.3、Qt 5.12.12、Python 3.8.10 和发行版 OpenCASCADE 7.3.3。上游提交为 `256fc7eff3379911ab5daf88e10182c509aa8052`，源码归档 SHA-256 为 `228ee52f00627c7d8fa61998179deb01865ece69390829feb1300228d24f7e9e`。[FreeCAD 源码](https://github.com/FreeCAD/FreeCAD/tree/1.0.2)

构建根和 Ninja 缓存位于 `/mnt/chinaos-cache/ChinaOSProject-cache/freecad`。沿用上游的 Qt 5.12 兼容分支，以麒麟 `pyrcc5` 和 `pyuic5` 生成资源并将生成文件的绑定导入切换到 PySide2。独立构建 OndselSolver 1.0.1，给 GCC 8 链接 `libstdc++fs`。启用 GUI、装配、Part、Part Design、Sketcher、CAM、BIM 和 FEM。禁用 Web 模块、Netgen 集成和 C++ 开发者测试。

沿用 Debian Trixie 的 `freecad`、`freecad-python3`、`freecad-common`、`libfreecad-python3` 分包方式。麒麟原生 ELF 包使用 `loongarch64`，元包和公共资源包使用 `all`。由麒麟 `dpkg-shlibdeps` 解析动态依赖，桌面入口调用 `/usr/bin/freecad`。OndselSolver 和 E57 开发库另行打包。[Debian 打包源码](https://packages.debian.org/source/trixie/freecad)

在麒麟隔离根完成整组包安装和启动。命令行检查以 Part 建立体积为 24 的实体，并验证 FCStd 保存重开和 STEP 导入导出。装配、FEM、Mesh、Part Design 和 Sketcher 的 Python 扩展可加载。Xvfb 下启动 GUI、打开模型、切换 Part 工作台并渲染 3D 图。程序解释器为 `/lib64/ld.so.1`，所有包内 FreeCAD ELF 中最高的 glibc 符号版本是 `GLIBC_2.27`。
