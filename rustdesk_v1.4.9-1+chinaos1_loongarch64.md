# RustDesk 1.4.9-1+chinaos1

2026 年 12 月 1 日在银河麒麟桌面操作系统 V10 SP1 2503 上原生构建。目标为 `loongarch64` 旧世界 ABI，系统 glibc 为 2.28。源码来自现有 `uos20-loongarch64` 移植分支，RustDesk 版本为 1.4.9，提交为 `31de40f8cc5a51c3d2faebf5884e8a3c61951277`。`hbb_common` 子模块为 `69cea8dafee147848ae88702029f4bf7df7224c3`。[RustDesk 移植源码](https://github.com/Flutter-Dart-loong64/rustdesk/tree/31de40f8cc5a51c3d2faebf5884e8a3c61951277)

## 构建

- 复用本机旧世界 Rust 1.99.1-dev、Clang 22.1.8 和麒麟 GCC 8.3.0。Flutter SDK 为面向麒麟的 `3.46.0-1.0.pre-328`，Dart 为 `3.13.0-edge.bede5b5178ecb4e0307a9ad81a8026abcf34df24`。SDK 下载归档通过发行方的 SHA-256 校验。依赖及发布构建保存在 `/mnt/chinaos-cache/ChinaOSProject-cache/rustdesk`，活动 Rust 编译使用本机 NVMe 临时目录。[Flutter SDK 发行](https://github.com/Flutter-Dart-loong64/flutter-kylin-v10-loongarch64-releases/releases/tag/v3.46.0-1.0.pre-328)
- 将 `Cargo.lock` 的八个 crates.io 摘要校正为官方索引的值，版本保持一致。使用 C 和 Rust 分别测得 `stat` 结构尺寸为 128 字节，选定字段偏移一致。从锁定 GitHub 提交的源码归档提取和校验 `portable-pty` 与 `filedescriptor`，供 Cargo 离线解析。[WezTerm 锁定提交](https://github.com/rustdesk-org/wezterm/tree/80174f8009f41565f0fa8c66dab90d4f9211ae16)
- 使用 `flutter_rust_bridge_codegen 1.80.1` 生成桥接。为 ffigen 提供 Clang 内建头文件目录，生成的 Dart 回调使用 `ffi.Bool`、`ffi.Int64` 端口及原生指针。随后重新生成 Freezed 代码。
- Rust 核心使用 `cargo rustc --offline --locked --release --lib --features flutter,linux-pkg-config -- -C rpath=no` 构建。最终链接 `libvpx.so.11`、`libaom.so.3` 和 `libyuv.so.0`。Flutter 界面使用 `flutter build linux --release --no-pub --target-platform=linux-loong64`，并通过 CMake 安装阶段将 GTK runner、九个界面插件、Flutter AOT 和原生核心组装进同一 bundle。

## 打包与验证

交付包为 `binaries/rustdesk/loongarch64/rustdesk_v1.4.9-1+chinaos1_loongarch64.deb`。沿用上游包名、`/usr/share/rustdesk` bundle、桌面入口、协议处理器和系统服务定义。根据 ELF 依赖声明麒麟版运行库，并将 Flutter 动态加载的 EGL 和 GLES 纳入运行依赖。三个新版本编解码器通过独立 Debian 包提供。[上游 Debian 打包入口](https://github.com/Flutter-Dart-loong64/rustdesk/blob/31de40f8cc5a51c3d2faebf5884e8a3c61951277/build.py)

GTK runner、Rust 核心和本机构建的插件为 LoongArch LP64，ELF flags 为 `0x3`。Flutter SDK 引擎和 AOT 映像的 flags 为 `0x43`。所有动态依赖均可由麒麟本机加载，最高 glibc 导入为 `GLIBC_2.28`。正式 bundle 在本机 `LD_BIND_NOW=1` 下返回版本 `1.4.9`，并在 Xvfb 的 X11 会话显示和渲染了 800×600 主窗口。

APT 模拟将客户端与编解码器各分包共同安装，结果为新装 12 个包，升级与卸载均为 0。将成品 `.deb` 和运行库解包到用户目录后，通过 `~/.local/bin/rustdesk` 再次验证版本入口和 800×600 主窗口像素输出。验证范围包括本机启动、图形渲染、动态加载及独立 VP9、AV1、YUV 探测。

RustDesk 成品 SHA-256 为 `5c35f977cdbe440157da9ec0eeb3a4088b1e88dd1bd538c0c6738fb60b2c31e5`。
