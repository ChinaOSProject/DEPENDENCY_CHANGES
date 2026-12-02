# RustDesk 1.5.3-1+chinaos1

目标系统为银河麒麟桌面操作系统 V10 SP1 2503，Debian 架构为 `loongarch64`，系统 glibc 为 2.28。上游 `1.5.3` 标签对应 `95cca3f661f635b3cc85c04935fe8d96d8f432ef`，`hbb_common` 子模块固定在 `fae47e024dd83cef6aaecde0aa7d11731df11649`。官方发行未提供 LoongArch 安装包。[RustDesk 1.5.3](https://github.com/rustdesk/rustdesk/releases/tag/1.5.3)

## 构建

- 复用为旧世界 ABI 验证过的 Rust `1.99.1-dev`、Clang `22.1.8` 和 Flutter `3.46.0-1.0.pre-328`。上游标签和子模块在独立目录构建。[麒麟 Flutter SDK](https://github.com/Flutter-Dart-loong64/flutter-kylin-v10-loongarch64-releases/releases/tag/v3.46.0-1.0.pre-328)
- Cargo 锁定现有 LoongArch 移植的 `nix` `0.23.2`、`0.25.1` 和 `0.26.4`，以及 `mozjpeg` `0.10.13` 和 `mozjpeg-sys` `2.2.4-beta.1`。`nix` `0.26.4` 的 crates.io 版本缺少 LoongArch ioctl 常量。[nix 移植](https://github.com/Flutter-Dart-loong64/nix/tree/87b10c3ae8ceb18ea7fe890bdffab955ebae1e6e) [mozjpeg 移植](https://github.com/Flutter-Dart-loong64/mozjpeg-rust/tree/f9970f2ba88e136db0f5532983c14573ecb0b037) [mozjpeg-sys 移植](https://github.com/Flutter-Dart-loong64/mozjpeg-sys/tree/934fc419bed6ca4183bdf9a36dd67a2bc10cf8b5)
- 界面使用当前 SDK 的 `DialogThemeData` 和 `TabBarThemeData`，并固定 `extended_text 15.0.2` 和 `google_fonts 8.2.0`。使用已安装的 `flutter_rust_bridge_codegen 1.80.1` 生成上游在 CI 中生成的原生桥接，向 ffigen 提供 Clang 的内建头文件路径，再通过 `dart run build_runner build --delete-conflicting-outputs` 生成 Dart 模型。[构建桥接工作流](https://github.com/rustdesk/rustdesk/blob/1.5.3/.github/workflows/bridge.yml)
- 将[适配补丁](patches/rustdesk_v1.5.3-1+chinaos1_loongarch64.patch)应用到上游 `1.5.3` 后，使用 `cargo rustc --locked --release --lib --features flutter,linux-pkg-config -- -C rpath=no` 构建 Rust 核心。使用 `flutter build linux --release --no-pub --target-platform=linux-loong64` 生成 GTK runner、各插件和 AOT 界面，CMake 安装阶段将它们和 Rust 核心合并为 bundle。

## 打包

沿用上游 `rustdesk` 包名、`/usr/share/rustdesk` bundle、桌面与协议入口和 systemd 单元。依赖依据本机构建的 ELF 和 Flutter 动态加载项声明，复用既有的 `libaom3`、`libvpx11` 和 `libyuv0`。此包使用软件视频编解码和 X11，未启用上游可选的硬件编解码、DRM 或 DRM 唤醒特性。[上游 Debian 打包入口](https://github.com/rustdesk/rustdesk/blob/1.5.3/build.py)

- 交付路径为 `rustdesk/loongarch64/rustdesk_v1.5.3-1+chinaos1_loongarch64.deb`，SHA-256 为 `c1a79880f9896ee19bf820b1156d8a177e4a22ff99e4ef138ed8e1343a9891de`。
- GTK runner、Rust 核心和原生插件为 LoongArch LP64，ELF flags 为 `0x3`。Flutter 引擎和 AOT 映像的 flags 为 `0x43`。所有动态库均能在麒麟本机解析，最高 glibc 导入为 `GLIBC_2.28`。
- 新包移除上游已取消的 PAM 和旧 Xorg 启动文件。`dpkg` 在本机保留了旧包的 `/etc/rustdesk` 配置目录和其中两个文件。APT 从 `1.4.9-1+chinaos1` 升级时没有新增或卸载其他软件包。

## 验证

2026 年 12 月 2 日，本机 `LD_BIND_NOW=1` 下版本输出为 `1.5.3`。隔离的 Xvfb 会话成功渲染 800×600 主窗口，升级后实际 UKUI X11 会话也显示主窗口。沿用原有直连配置验证了 TCP `21118` 的认证挑战和对子网外来源的拒绝。验证范围为本机启动、GUI、动态库解析和协议握手。跨设备的完整受控会话没有实测。
