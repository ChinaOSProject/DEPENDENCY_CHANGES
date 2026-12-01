# flutter-rust-bridge-codegen 1.80.1-1+chinaos1

在银河麒麟 V10 SP1 2503 上，用旧世界 Rust 1.99.1-dev 构建 RustDesk 所需的 `flutter_rust_bridge_codegen 1.80.1`，启用 `uuid`。发布时的旧锁文件引入缺少 LoongArch 绑定的 `linux-raw-sys 0.1.4`。将 `tempfile` 固定到 `3.10.1`，将 `is-terminal` 更新到 `0.4.12`，使解析结果使用已有 LoongArch 支持的依赖。工具源码保持原样。[Flutter Rust Bridge GitHub](https://github.com/fzyzcjy/flutter_rust_bridge)

单包提供 `/usr/bin/flutter_rust_bridge_codegen`。本次在本机验证版本入口，并使用旧世界 libclang 和 Flutter SDK 生成 Rust 与 Dart 的 FFI 绑定。可执行文件为 `loongarch64` 旧世界 ABI，`e_flags` 为 `0x3`，最高 glibc 导入为 `GLIBC_2.28`。
