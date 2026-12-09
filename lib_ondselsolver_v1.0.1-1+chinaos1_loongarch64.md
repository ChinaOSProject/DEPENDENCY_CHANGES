# OndselSolver 1.0.1-1+chinaos1 · loongarch64

在银河麒麟桌面操作系统 V10 SP1 2503 的 Loongson 3A5000 主机上构建。使用 FreeCAD 1.0.2 固定的 OndselSolver 提交 `09d6175a2ba69e7016fcecc4f384946a2f84f92d`。CMake 项目版本为 1.0.1。[OndselSolver 源码](https://github.com/FreeCAD/OndselSolver/tree/09d6175a2ba69e7016fcecc4f384946a2f84f92d)

隔离构建根使用麒麟 GCC 8.3.0、CMake 3.16.3 和 glibc 2.28。保留上游源码，通过 `CMAKE_CXX_STANDARD_LIBRARIES=-lstdc++fs` 为 GCC 8 提供 `std::filesystem` 实现，并通过 `-Wl,--no-undefined` 在共享库链接时验证符号。

依照 Debian Trixie 的分包惯例交付 `libondselsolver1` 和 `libondselsolver-dev`。运行库包含 `libOndselSolver.so.1.0.1` 及 SONAME 链接。开发包包含链接器符号链接、公共头文件、架构相关目录中的 `OndselSolver.pc` 和可重定位的 CMake 导入配置。[Debian 分包源码](https://packages.debian.org/source/trixie/ondselsolver)

两包已共同安装到麒麟隔离根，`pkg-config --modversion OndselSolver` 返回 `1.0.1`。通过 `find_package(OndselSolver CONFIG)` 编译并运行了创建装配对象的最小程序，`ldd -r` 完成运行库重定位检查。SONAME 为 `libOndselSolver.so.1`，架构为麒麟 `loongarch64` 旧世界 ABI，最高 glibc 符号需求是 `GLIBC_2.27`，最高 libstdc++ 符号需求是 `GLIBCXX_3.4.21`。
