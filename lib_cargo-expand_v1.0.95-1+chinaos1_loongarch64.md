# cargo-expand 1.0.95-1+chinaos1

在银河麒麟 V10 SP1 2503 上，使用已有的旧世界 Rust 1.99.1-dev 和该版本发布的 Cargo 锁文件构建 `cargo-expand 1.0.95`。此版本对应 RustDesk 的桥接构建配置。上游源码按 MIT 或 Apache-2.0 授权。[cargo-expand GitHub](https://github.com/dtolnay/cargo-expand)

单包提供 `/usr/bin/cargo-expand`，运行依赖为 Cargo、Rust 和本机 ELF 所需的系统库。可执行文件为 `loongarch64` 旧世界 ABI，`e_flags` 为 `0x3`，最高 glibc 导入为 `GLIBC_2.28`。编译后的 `cargo-expand --version` 返回 `1.0.95`。
