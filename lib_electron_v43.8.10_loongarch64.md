# Electron 43.8.10 麒麟 V10 SP1 旧世界依赖核验

2026 年 11 月 29 日。VS Code `1.148.0` 的 `package.json` 指定 Electron `43.8.10`。目标设备为麒麟 V10 SP1（2503）、Loongson 3A5000、Linux `5.4.18-168-generic`、glibc `2.28`。设备的 Debian 架构名为 `loongarch64`，Electron 使用的架构名为 `loong64`。宿主 ELF `e_flags=0x3`，对应旧世界 object ABI v0，龙芯文档称 ABI 1.0，解释器为 `/lib64/ld.so.1`。

2026 年 12 月 3 日，Electron `43.8.10` 旧世界运行时及同构建 LoongArch Node 头文件、libc++ 和 libc++abi SDK 已在目标宿主通过验收。输入源码为 [Electron v43.8.10](https://github.com/electron/electron/tree/v43.8.10)。移植参考为 [darkyzhou/electron-loong64 v43.7.7](https://github.com/darkyzhou/electron-loong64/tree/v43.7.7) 的 `39c3202`，实际补丁位于 [darkyzhou/electron 的 v43.7.7-loong64 分支](https://github.com/darkyzhou/electron/tree/v43.7.7-loong64) 的 `a07b760098e505ceb25632c2693fa2e5c0eb0824`。

## 可取得的运行时

| 来源 | 远端核对结果 |
| --- | --- |
| Electron 官方 43.8.10 | 发行资产共 76 个。Linux 主运行时和 libc++ 对象仅有 `x64`、`arm64`、`armv7l`。本地 VS Code `build/checksums/electron.txt` 与此相符。 |
| darkyzhou Electron Loong64 | `v43.8.10` release API 返回 404。公开 43.x 标签和移植分支最高为 `v43.7.7`。项目声明运行时需要新世界 glibc ≥ 2.38 及 LSX。宿主支持 LSX。 |
| Loongnix 旧世界二进制镜像 | 目录最高为 `v31.7.7`，`v43.8.10/` 返回 404。ABI 1.0 npm 镜像中的 `electron@43.8.10` 元数据指向 197,855 字节的 npm 安装器归档，运行时仍由二进制镜像提供。 |
| 龙芯新世界 GitHub 发行 | 公开发行最高为 `v34.3.4`，`v43.8.10` release API 返回 404。 |

核对入口为 [Electron 官方 43.8.10 发行](https://github.com/electron/electron/releases/tag/v43.8.10)、[darkyzhou 43.7.7 发行](https://github.com/darkyzhou/electron-loong64/releases/tag/v43.7.7)、[龙芯 npm 文档](https://github.com/loongson/npm-registry-docs)、[Loongnix 旧世界二进制目录](https://ftp.loongnix.cn/electron/LoongArch/)及 [loongson/electron 发行](https://github.com/loongson/electron/releases)。

## 宿主 ABI 与 GUI

- 下载了完整的 darkyzhou `electron-v43.7.7-linux-loong64.zip`，145,222,739 字节，SHA256 为 `cdd64fb1365ba965c36055622f4eecad6e30fb81f5a3b2a81eca4995a8ef8875`，与 GitHub 发行元数据一致。主程序、两个 helper 和五个共享库均为 `0x43`，各自 GLIBC 最高符号版本均为 `2.38`。三个可执行 ELF 均请求 `/lib64/ld-linux-loongarch-lp64d.so.1`。宿主缺少该解释器，实测 Xvfb 下 `execve` 返回 `ENOENT`，进程未进入 GUI。隔离 Debian 根中的加载器能够打开该程序，依赖预检停在 `libglib-2.0.so.0` 缺失。
- 同一麒麟内核上的旧世界 Xvfb 执行 `rt_sigaction(..., 16)` 成功。隔离根中的 Debian 新世界 Xvfb 执行 `rt_sigaction(..., 8)` 得到 `EINVAL`，随后报告无法设置信号处理器。此前同宿主隔离实验的 APT 日志也记录了 `select() returned error: Invalid argument`。本轮独立重现了 `rt_sigaction`。由此确认仅提供新世界用户态的容器方案仍受旧内核信号接口限制。
- 从本机此前验证的 Scratch `.deb` 解出的 Loongnix Electron **31.7.7**，其运行目录的八个 ELF 均为 `0x3`。主程序 GLIBC 符号版本最高 `2.28`，其余七个最高 `2.27`。另在宿主私有 Xvfb 和 D-Bus 下，通过缓存副本中的独立应用实测 `BrowserWindow`。窗口出现在 X11 树，renderer 返回预期页面标题并生成 480×253 PNG，进程退出码 0。该对照使用 `--no-sandbox` 和 `--disable-gpu`，覆盖软件渲染。它的 Node `20.18.0`、Chromium `126.0.6478.234`、模块 ABI `125` 与目标版本不同。

## 43.8.10 头文件

以下文件保存在 `/mnt/chinaos-cache/ChinaOSProject-cache/vscode-1.148.0/electron-build/headers/`。Node 归档按官方头文件清单校验，两个 ZIP 按官方发行元数据中的 SHA256 校验并通过 ZIP 完整性检查。

| 文件 | SHA256 |
| --- | --- |
| `node-v43.8.10-headers.tar.gz` | `2534d0737955203fb3d266294543f0b11a6ca380f0afe2dff6c498b018abb41e` |
| `libcxx_headers.zip` | `88a416a00282845ffd802117b47cb419389a3df22df4b6d8586c241ef839cd62` |
| `libcxxabi_headers.zip` | `88a69e434f5a001028891091b32535b7b4e95c7764e4a7597112467042615d9b` |

官方 Node 头文件报告 Node `24.22.1`、模块 ABI `148`、V8 `15.0.245.31`，附带的 `config.gypi` 目标为 `arm64`。可据此核对 API 和预处理条件。旧世界 native addon 集成仍须用目标 Electron 构建生成的 `config.gypi`、头文件与 libc++ 对象重建，再由该运行时实际加载验证。来源为 [官方头文件与摘要目录](https://artifacts.electronjs.org/headers/dist/v43.8.10/SHASUMS256.txt)及 [官方发行](https://github.com/electron/electron/releases/tag/v43.8.10)。

## 源码构建

两个 `DEPS` 均将 Chromium 基线锁定在 `150.0.7871.250`。Electron `v43.8.10` 更新了 Chromium 补丁队列，嵌入式 Node 从 `v24.21.0` 更新为 `v24.22.1`。参考移植提交对下游 Chromium、V8、Skia、FFmpeg、BoringSSL、SwiftShader、XNNPACK 和 Breakpad 应用补丁。Chromium 补丁涉及 LoongArch 编译、sandbox 和系统调用代码。参考脚本用 Deepin 构建容器、LLVM 23、Rust 1.96 nightly 及 `use_sysroot=false`。上游 Electron 的 sysroot 清单没有 LoongArch。现有参考流程会沿用新世界构建容器的 libc ABI。来源为 [目标版本依赖锁](https://github.com/electron/electron/blob/v43.8.10/DEPS)、[参考 GN 设置](https://github.com/darkyzhou/electron/blob/v43.7.7-loong64/build/args/release.gn)及 [官方 sysroot 清单](https://github.com/electron/electron/blob/v43.8.10/script/sysroots.json)。

对 43.8.10 原始文件定向执行 `git apply --check`，darkyzhou `v43.7.7-loong64` 提交中的 `build/args/release.gn` 可应用，而 `patches/chromium/.patches`、`patches/ffmpeg/.patches` 和 `patches/config.json` 三处需要合并。这次预检使用 GitHub 对比数据和上游原始文件。另一路由使用龙芯 `.211` 补丁，已在 Chromium `.250` 固定原像完成下述兼容性核验。

并行 Chromium 核查扫描了 43.8.10 的完整补丁集合，报告了三个 Chromium 同路径交集 `base/BUILD.gn`、`build/config/compiler/BUILD.gn` 和 `sandbox/linux/syscall_broker/broker_process_unittest.cc`。FFmpeg 的交集涉及 `BUILD.gn` 和上游 `link_with_loader_path.patch`。V8、BoringSSL 和 WebRTC 的扫描未发现同路径交集。

龙芯 `.211` 补丁向 Chromium `.250` 迁移时，Crashpad 位于 `src/third_party/crashpad/crashpad`，其拆分补丁以 Chromium `src` 为根，随 Chromium 补丁应用。独立 `DEPS` checkout 为 BoringSSL、FFmpeg、SwiftShader、WebRTC 和 V8。五个独立仓库中只有 V8 的锁定提交发生变化，由 `4485145d8b5db10cb572084a0d848549549b9290` 更新为 `c6e16522def1bf4dc2c91e54f5bfffa459168417`。各仓库根、提交与对应补丁文件见 [拆分清单](/mnt/chinaos-cache/ChinaOSProject-cache/vscode-1.148.0/chromium-build/dependency-split/manifest.json)。

在 Chromium `150.0.7871.250` 固定原像（`f916f1b7136907af19d96b95b891533d091d932a`）上，按 Electron `v43.8.10` 的 `.patches` 顺序叠加涉文件改动，再逐文件检查七组龙芯补丁。154 个文件的补丁块检查零冲突，20 个新增路径均无上游同名文件。固定原像 `DEPS` 的 SHA256 为 `4fab9d412a30ba06f936f8cb56c8c32e1aa513f40b7f7cb84dc6c369da51306e`，与保留的上游 `DEPS` 一致。下游源码修改获授权后，先应用官方 Electron 补丁，再在各仓库根应用龙芯补丁。Chromium 与 Crashpad 共用 `src` 根。如需重新生成 FFmpeg 配置，先处理 Chromium 补丁中的生成脚本。完整编译、链接和运行仍需验证。具体顺序和复现命令见 [补丁应用说明](/mnt/chinaos-cache/ChinaOSProject-cache/vscode-1.148.0/chromium-build/dependency-split/README.md)。

旧世界构建需要主 Agent 接续 Chromium 等下游适配。构建应保持 `v43.8.10` 版本及其上游补丁，使用能生成 LoongArch `0x3` ELF 的工具链和 glibc 2.28 sysroot，并验证 Chromium、Crashpad 和沙箱的 5.4 信号调用。通过最小链接检查后，按 `ninja -j2` 构建运行时，再从同一 output directory 导出 `electron:electron_dist_zip`、`electron:node_headers`、`electron:libcxx_headers_zip`、`electron:libcxxabi_headers_zip` 和 `electron:libcxx_objects_zip`。最终验收覆盖全部 ELF 的 ABI、解释器、符号版本和动态依赖，以及 Xvfb renderer 和 native addon 实际加载。参考构建文档给出的资源基线是 32 GiB RAM 与 200 GiB 磁盘。宿主有 15 GiB RAM 和 18 GiB swap。交叉构建或容器构建仍须以本机 GUI 和内核验证验收。

预检阶段已向负责 VS Code 的主 Agent 上报下游适配要求。主 Agent 完成源码组装后交接独立缓存构建树，构建进展见下文。

## 现有工具与基座

- 旧世界 GN 和 Ninja 位于 `/mnt/chinaos-cache/ChinaOSProject-cache/codex/v0.166.0/directory-replacement-probe-20261107/cargo-home/rusty-v8-native-20261107/tools/`。两者在宿主启动成功且为 `0x3`。现成 GN 来自 `641ace93dd9560e75e7add0d08f77b446fbb3b78`，Electron 参考 Dockerfile 固定 `3357c4f51b1a9e676378c695dd9c7e9911c35ee6`。现成 Ninja 为 `1.12.1`。
- 旧世界 Clang 22.1.8 位于 `/mnt/chinaos-cache/ChinaOSProject-cache/firefox-160.0.1/tools/clang/bin/clang`，依赖 `/home/laevatein/node-debian10-build/toolchain/gcc-13/lib` 中的私有运行库。Firefox 容器实际挂载的 LLVM 22 位于 `/home/laevatein/src/rust-1.98.1-loong64-build/build/loongnix-llvm22-native/install`。Rust 1.98.1 的 `/mnt/chinaos-cache/ChinaOSProject-cache/firefox-160.0.1/tools/rust-official/usr/bin/rustc` 已在宿主配合其私有库启动。`llvm23-compatible-from-v8-150.4` 及 `llvm23-oldworld-wf-v8-*` 指向的 Clang 23 和 libclang 实测为 `0x43`。旧世界 Clang 23 和参考版本 Rust nightly 的可用构建组合仍待验证。
- 并行 Chromium 核查已缓存 [`debian_bullseye_loong64-sysroot.tar.bz2`](/mnt/chinaos-cache/ChinaOSProject-cache/vscode-1.148.0/chromium-build/debian_bullseye_loong64-sysroot.tar.bz2)，确认包含 `libc-2.28.so`，并用既有 Clang 22.1.8 和 LLD 构建了能在宿主执行的 ABI 1.0 探针。Electron 子任务只读核对了该归档的路径，尚无完整 Chromium 链接结果。另有旧世界容器基座 `localhost/firefox-build:157.0.1-buster-loongarch64-online`。麒麟宿主已装 `libc6-dev=2.28-10.kylin.35k1.3` 和 `linux-libc-dev=5.4.18-168.160r1`，可只读取得旧世界 CRT 和内核头。

## 本地证据

以 `/mnt/chinaos-cache/ChinaOSProject-cache/vscode-1.148.0/electron-build/` 为根目录。

- `releases/` 保存官方和候选远端发行元数据与 Loongnix 目录快照。
- `source-metadata/` 保存 `DEPS`、GN、sysroot、GitHub 比对和龙芯文档。
- `logs/loong64-patch-metadata-check.log` 保存 43.8.10 定向补丁预检。
- `logs/oldworld-abi.txt` 保存宿主和旧世界 Electron ELF 证据。
- `logs/newworld-43.7.7-abi.txt` 和 `logs/gui-43.7.7-native-exec.trace` 保存新世界发行包的 ABI 和宿主启动失败证据。
- `logs/xvfb-host-kernel.trace` 和 `logs/xvfb-debian-kernel.trace` 保存同内核的信号系统调用差异。
- `logs/gui-31.7.7-final.json`、`logs/gui-31.7.7-final-x11.txt` 和 `logs/gui-31.7.7-final.json.png` 保存 GUI 测试结果。

## 旧世界构建接管

主 Agent 在 2026 年 11 月 29 日完成源码组装，以 `patch-state/.source-ready` 交接 Chromium `.250` 构建树。私有运行入口及 GN 参数位于 [oldworld-gn-preflight](/mnt/chinaos-cache/ChinaOSProject-cache/vscode-1.148.0/electron-build/oldworld-gn-preflight/)。GN 使用旧世界 Clang/LLD `22.1.8`、Rust `1.98.1`、Python `3.11.9` 和 glibc `2.28` 专用 sysroot，通过 `override_electron_version = "43.8.10"` 为源码归档固定版本。关闭 PGO、ThinLTO 和 Clang 插件，链接池限制为一个任务。GN 生成 30,671 个目标，日志在 `oldworld-gn-preflight/logs/gn-gen-real.log`。C/Rust 探针已在宿主执行，产物均使用 `0x3` 和 `/lib64/ld.so.1`，GLIBC 需求不高于 `2.28`。Chromium 自有 Python bindgen 驱动使用 bindgen `0.72.1`、私有旧世界 libclang 和 rustfmt 生成了有效绑定。

源码组装日志 `logs/prepare-source.log` 逐路径记录 FreeBSD distfile 省略的测试数据，包括 `content/test/data/gpu/webcodecs/copyTo.html`。Electron Linux 补丁和龙芯七组补丁均已交接。

归档内 Chromium host Node `24.12.0` 在本机的 x64 转译环境加载失败。经授权替换为本机 `24.22.3`，同步更新 `third_party/node/update_node_binaries` 的构建用 pin。Chromium 原版版本检查返回 `OK`，另从源文件核对内嵌 Node `24.22.1` 和模块 ABI `148`。构建用 esbuild 从未经修改的 `v0.25.1` 源码原生重建，通过了 TypeScript 转换测试，交付 [esbuild 0.25.1-1](/home/laevatein/ChinaOSProject/binaries/esbuild/loongarch64/esbuild_v0.25.1-1_loongarch64.deb)，SHA256 `95101cd1133cbffb9c8f46e7393de570f280cbf98211b3c6c3086698283a4ddb`。DevTools Rollup 使用同版官方 `@rollup/wasm-node` `4.60.4`，在旧世界 Node 上完成了打包探针。

归档内 x64 gperf 无法在本机运行。用 GNU gperf `3.2` 原始源码重建并通过 `make check`，替换归档的构建工具槽位。日志见 `oldworld-gn-preflight/logs/gperf-3.2.log`。[gperf_3.2-1+chinaos1](/home/laevatein/ChinaOSProject/binaries/gperf/loongarch64/gperf_v3.2-1+chinaos1_loongarch64.deb) 的 SHA256 为 `e612478294d58348040ad5eeff97d9cbc277c1a573b782de71613239818fcb13`。

首次 Ninja 缺少 LoongArch Clang builtins。从 LLVM `22.1.8` 的原始 compiler-rt 源码构建 `libclang_rt.builtins-loongarch64.a`，151 个对象均为 `0x3`，128 位除法链接探针通过。库置于私有 Clang resource directory 后，`electron:electron_dist_zip` 在 `taskset -c 0,1` 和 `ninja -j2` 下恢复。首次错误、builtins ABI 和恢复过程分别见 `oldworld-gn-preflight/logs/ninja-dist-001.log`、`compiler-rt-builtins-elf.log` 和 `ninja-dist-002.log`。[libclang-rt-22-dev_22.1.8-1+chinaos1](/home/laevatein/ChinaOSProject/binaries/libclang-rt-22-dev/loongarch64/libclang-rt-22-dev_v22.1.8-1+chinaos1_loongarch64.deb) 的 SHA256 为 `a1a3771e95c89db3fe876a0446a6c12bd3db6cd01810f64442a19b701d5c53d2`。

三个辅助包均在麒麟 V10 SP1 上完成解包验收。gperf 生成 C 哈希查找函数，ELF 为 `0x3`，最高 GLIBC `2.27`。静态 esbuild 转译 TypeScript 并由 Node 执行，ELF 为 `0x3`。compiler-rt 的 151 个 builtins 对象及两个 CRT 对象均为 `0x3`，解包归档链接出的 128 位除法程序在宿主执行成功。留存 [验收日志](/mnt/chinaos-cache/ChinaOSProject-cache/vscode-1.148.0/electron-build/oldworld-gn-preflight/logs/tool-package-abi.log)以及 [esbuild](/home/laevatein/ChinaOSProject/DEPENDENCY_CHANGES/esbuild_v0.25.1-1_loongarch64.md)、[gperf](/home/laevatein/ChinaOSProject/DEPENDENCY_CHANGES/gperf_v3.2-1+chinaos1_loongarch64.md)、[compiler-rt](/home/laevatein/ChinaOSProject/DEPENDENCY_CHANGES/lib_libclang-rt-22-dev_v22.1.8-1+chinaos1_loongarch64.md)分包报告。

第二次 Ninja 到达 Rust host 工具时发现两个问题。GN 从 `rust_bindgen_root/lib` 加载 libclang，预检时的临时库链接在 `lib64`。私有 bindgen 目录改用 GN 需要的 `bin` 和 `lib` 布局。GN 还要求预构建 Rust sysroot 提供 `profiler_builtins`，而复用的 Rust 1.98.1 sysroot 缺该归档。使用同版 Rust 1.98.1 `profiler_builtins` crate、同源 LLVM 22.1.8 compiler-rt 和锁定的离线 Cargo 依赖重建。23 个归档内 ELF 对象均为 `0x3`。归档 SHA256 为 `e2a809d39accca8424bea63dd369bd6b2bd21499323ac25da0103eadebf83186`。专属 sysroot 选用该归档，原 Rust 安装仅提供只读输入。`-C instrument-coverage` 程序在宿主执行并生成了 `.profraw`。构建和验证记录见 `oldworld-gn-preflight/logs/rust-profiler-original.log` 及 `rust-profiler-and-bindgen-verify.log`。

GN 重新生成后，Rust host 工具链的 `libprofiler_builtins.rlib` 复制和 `alloc_error_handler_impl_ffi_generator/bindings.rs` 生成目标均成功。2026 年 11 月 29 日 18:06:54（UTC+8）从原 `out/Release` 恢复完整构建。构建和后续验收阶段分别记录在 `oldworld-gn-preflight/logs/ninja-dist.cBj67e.log` 与 `release-followup.DQcaHD.log`。

SDK 的 C++ 原生模块探针已使用官方 43.8.10 头文件和 Chromium GN 对应的 libc++ hardening 定义完成旧世界对象试编。该试编的 ELF 为 `0x3`。同构建 SDK 校验仍须使用生成的 `loong64` Node 配置和 libc++ 对象完成链接，再由本地 43.8.10 运行时加载。试编日志见 `oldworld-gn-preflight/logs/sdk-probe-compile-only.log`。

完整 Ninja 在 `obj/base/simdutf_shim/simdutf_shim.o` 首次包含 simdutf 时停在 `HWCAP_LOONGARCH_LSX` 和 `HWCAP_LOONGARCH_LASX` 未声明。glibc 2.28 的 `<sys/auxv.h>` 不导出这两项。sysroot 的 `<asm/hwcap.h>` 与宿主 UAPI 一致，定义 LSX 为第 4 位、LASX 为第 5 位。宿主 `getauxval(AT_HWCAP)` 为 `0x1fff`，两位均置位。专属 Clang++ 入口对包含 Chromium simdutf 的 LoongArch 编译命令补 `-include asm/hwcap.h`。两个 Ninja 编译目标均通过，ELF 均为 `0x3`。2026 年 11 月 29 日 18:23:09（UTC+8）从同一输出目录恢复完整构建。日志在 `oldworld-gn-preflight/logs/simdutf-hwcap-verify.log`、`simdutf-host-hwcap.log`、`ninja-dist.RB4BqK.log` 和 `release-followup.XdlFLV.log`。

Electron 自带 `zip_libcxx.py` 已对实际 `out/Release` 产出的 libc++ 与 libc++abi 做独立归档试验。解出的薄归档及其对象链接了原生模块探针，也链接并运行了 simdutf UTF-8 探针。二者 ELF 均为 `0x3`，最高 GLIBC 符号版本为 `2.27`。本轮 simdutf 默认编译参数在宿主选择 `fallback`，有效和无效 UTF-8 均得到预期结果。最终 SDK 仍需以同构建生成的 Node 头文件和 Electron 运行时作加载验收。试验见 `oldworld-gn-preflight/logs/simdutf-runtime.log`。

同一个 N-API 探针已在宿主构建用 Node `24.22.3`（ABI `137`）加载并返回预期字符串。对照日志 `oldworld-gn-preflight/logs/sdk-probe-host-node.log` 保留宿主版本与模块摘要。

架构头文件预验使用只读挂载下的同一 Node 和 V8 源码，离线运行 Electron 原版 `generate-config-gypi.py`、`generate_node_headers.py` 和归档脚本。`config.gypi` 的 `target_arch` 为 `loong64`，`built_with_electron` 为 `1`。配置和 `node_version.h` 均通过模块 ABI `148` 检查，头文件版本为 Node `24.22.1`。预验归档 SHA256 为 `96922c6fd11dafbab9f2489e931187c190cb417453767c8207267552ddee9b7c`，保存在 `oldworld-gn-preflight/smoke/node-headers-ro.ROVH5x/gen/node-v43.8.10-headers.tar.gz`。日志为 `oldworld-gn-preflight/logs/node-headers-preflight-ro-004.log`。

Electron 依赖树中的 `node-gyp 12.3.0` 已从预验头文件本地构建 C N-API 模块。编译断言验证 `NODE_MODULE_VERSION == 148`。生成的 `.node` 为 `0x3`，最高 GLIBC `2.27`，在宿主 Node 上加载并返回 `148`。日志为 `oldworld-gn-preflight/logs/node-gyp-loong64-preflight.log`。

2026 年 11 月 29 日 19:14:53（UTC+8），Ninja 在 1,888 / 42,647 个动作后因 bytemuck 的 `LaneCount`、`SupportedLaneCount` 引用失败。私有包装器与原始编译器的 `-vV` 字节一致，均为 Rust `1.98.1` stable、提交 `48a229cea`、日期 `2026-09-01`。GN 使用 `RUSTC_BOOTSTRAP=1` 启用 Chromium 所需的 Rust 特性。原有 `rustversion 1.0.22` proc macro 将 stable 归入 `before(2026-01-27)`，为 `Pod` 和 `Zeroable` 选中仍带旧 SIMD bounds 的实现。独立 probe 已证实当前编译器可编译不带这两个 bounds 的 `Simd<T, N>` 实现。

专属 `rust/bin/rustc` 只对 GN 的 `rustversion_lib_v1_build_script` 发起的 `--version` 查询，使用编译器已有的 `RUSTC_OVERRIDE_VERSION_STRING`，传递 `1.98.1-nightly (48a229cea 2026-09-01)` 作为兼容元数据。普通 `-vV`、`--version` 与实际编译保留原来的编译器和版本。通过原 GN 命令重生 `version.expr`，随后 Ninja 重编 proc macro 和 bytemuck。复验通过 `nightly/since` 探针及原 bytemuck 目标。改动位于专属工具包装器，保留 Chromium 和 Rust 依赖源码。诊断和复验分别见 `oldworld-gn-preflight/logs/bytemuck-rustversion-diagnosis.log` 与 `bytemuck-rustversion-target.log`。

2026 年 11 月 30 日 11:29:41（UTC+8），原 `out/Release` 继续 `ninja -j2 electron:electron_dist_zip`。主日志为 `oldworld-gn-preflight/logs/ninja-dist.3S92yW.log`，运行时和 SDK 验收接续日志为 `release-followup.RIGCYd.log`。

2026 年 11 月 30 日 12:16:52（UTC+8），构建在第 782 / 40,759 个动作停止。`SkCpu.cpp` 从 glibc 2.28 的 `<sys/auxv.h>` 无法获得 `HWCAP_LOONGARCH_LSX` 和 `HWCAP_LOONGARCH_LASX`。专属 `clang/bin/clang++` 复用 simdutf 的 UAPI 头文件方案，仅为该旧 sysroot 下的 `SkCpu.cpp` 加上 `-include asm/hwcap.h`。Clang 驱动参数对照确认了新规则的作用范围、其他 sysroot 的原调用和 simdutf 入口，见 `oldworld-gn-preflight/logs/skia-hwcap-wrapper-scope.log`。

原 Ninja `obj/skia/skia_core_and_effects/SkCpu.o` 单目标通过。以原命令在私有目录重编得到字节一致的对象，链接的探针为 ELF `0x3`、解释器 `/lib64/ld.so.1`、最高 GLIBC `2.27`。宿主 `AT_HWCAP=0x1fff`，Skia 检测到 LSX 和 LASX。模拟缺失能力字（`0`、`ENOENT`）或仅有 LSX（`0x10`）时，保留现有 GN 设置的 `-mlsx` 基线，关闭可选 LASX 路径。模拟 `0x30` 时启用 LASX。面向无 LSX 设备的构建需要调整 ISA 基线。证据见 `oldworld-gn-preflight/logs/skia-hwcap-verify.log` 与 `skia-hwcap-runtime.log`。

2026 年 12 月 1 日 16:34:46（UTC+8），从现有 `out/Release` 恢复 `ninja -j2 electron:electron_dist_zip` 并重新挂接 GUI、ABI 和 SDK 验收。原 `args.gn`、`build.ninja` 与 `SkCpu.cpp` 的 SHA256 均一致。日志为 `oldworld-gn-preflight/logs/ninja-dist.I4VhPU.log` 和 `release-followup.qKJmUU.log`。

2026 年 12 月 1 日 21:55:35（UTC+8），Ninja 在 7,187 / 39,977 个动作处因 Clang 22.1.8 编译 FFmpeg `libavcodec/decode.c` 发生 SIGSEGV。原命令可复现，单独语法检查通过。跟踪子进程并解析故障地址，定位到生成 `ff_decode_exif_attach_buffer` IR 时的 `LoongArchABIInfo::classifyArgumentType`。FFmpeg 的 `decode.h` 先对 `enum AVExifHeaderMode` 作前向声明，`exif.h` 随后给出完整定义。预加载本来就会读到的 `config.h` 和 `libavcodec/exif.h` 后，原命令的对象和 LLVM IR 均生成成功。证据见 `oldworld-gn-preflight/logs/ffmpeg-decode-clang-probe.log`、`ffmpeg-decode-wrapper-scope.log` 和 `ffmpeg-decode-exif-first.log`。

专属 `clang/bin/clang` 仅为旧 sysroot 的 FFmpeg `decode.c` 添加这两个强制包含参数。实测其他编译单元和其他 sysroot 的 Clang 驱动参数与原入口一致。原 Ninja 目标通过，输出与隔离重放对象字节一致，ELF flags 为 `0x3`。GN 参数、构建图和 FFmpeg 源文件摘要均通过核对。2026 年 12 月 1 日 22:04:43（UTC+8），Ninja 从现有 `out/Release` 恢复，PID `3001954`，绑定 CPU `0,1`。单目标、构建和验收接续日志分别为 `oldworld-gn-preflight/logs/ffmpeg-decode-target.log`、`ninja-dist.EDcgXt.log` 和 `release-followup.TrvgIV.log`。

2026 年 12 月 2 日 01:52:23（UTC+8），Ninja 在 6,246 / 32,790 个动作处停于 DevTools `resources/inspector_overlay/main.js`。私有 `@rollup/wasm-node` 4.60.4 经软链接提供给 Chromium，Node 从真实路径执行其中的 `require` 和 `import`。在该路径上缺少项目固定的 `@rollup/plugin-terser` 1.0.0，Rollup 因而回退尝试直接加载 `terser` 并报告模块缺失。已在私有 Rollup 的 `node_modules/@rollup/` 连接 Chromium 已固定的插件目录。该插件继续从 Chromium 原目录解析 Terser 5.44.1。原 Ninja 目标通过，生成 84,067 字节的 overlay，低于原 85,000 字节上限，并通过宿主 Node 语法检查。构建图和 DevTools 脚本摘要均一致，日志为 `oldworld-gn-preflight/logs/devtools-rollup-terser-target.log`。

2026 年 12 月 2 日 01:54:52（UTC+8），原 `out/Release` 恢复两核发行构建。新日志为 `oldworld-gn-preflight/logs/ninja-dist.DJ37Q7.log` 和 `release-followup.HpOAjX.log`。

2026 年 12 月 2 日 03:09:52（UTC+8），Ninja 在第 1,850 / 26,544 个动作中停于 V8 `script-tq.o`。生成单元经 `objects/string.h` 使用从 Chromium 根解析的 `third_party/simdutf/simdutf.h`。该命令没有独立的 simdutf include 参数，先前的兼容规则未覆盖。专属 Clang++ 入口为旧 sysroot 下含 V8 内部 include 根路径的 C++ 编译补入相同的 `<asm/hwcap.h>`。原 Ninja 目标通过，ELF flags 为 `0x3`。其他 sysroot 的 Clang 原参数和该规则下的参数一致，GN 图、V8 和 simdutf 文件摘要通过核对。2026 年 12 月 2 日 03:11:50（UTC+8），原输出恢复两核构建。日志为 `oldworld-gn-preflight/logs/v8-simdutf-hwcap-target.log`、`ninja-dist.JpeXs9.log` 和 `release-followup.8pmO3V.log`。

本轮 Ninja 已在宿主执行 `//v8:run_mksnapshot_default` 并生成 363,408 字节的 `snapshot_blob.bin`。`mksnapshot` 和 `libffmpeg.so` 均为旧世界 ELF `0x3`，宿主 `ldd` 无缺项，最高 GLIBC 符号版本分别为 `2.28` 和 `2.27`。`mksnapshot` 使用 `/lib64/ld.so.1`。

2026 年 12 月 3 日 02:43:40（UTC+8），Ninja 在第 12,004 / 24,694 个动作处退出。将本机 npm 11.19.1 链接到 Electron 私有构建工具目录后，原 npm 预检通过，随后 `@electron/typescript-definitions` 9.1.5 CLI 退出 139。Node 22.23.5、24.22.3 和 26.13.1 均可复现。Ora 初始化经 `string-width` 调用 `Intl.Segmenter`，在宿主 Node 24.22.3 上直接分段也触发 SIGSEGV。`--jitless` 与 `--regexp-interpret-all` 探针仍复现。直接调用锁定包导出的 `generateDefinitions()` 成功。

私有 `definitions-progress.mjs` 通过这一次 Ninja 调用的 `NODE_OPTIONS=--import=…` 加载，只将锁定 CLI 入口导入的 Ora 替换为纯文本进度输出。原 `build_electron_definitions` 目标和独立执行的 TypeScript smoke 均通过。CLI、GN 目标及直接调用生成器得到的声明文件 SHA256 均为 `a37db333920c989dded9c005d8122d02628dfaf72773ae132f5aad9969887abe`。`args.gn`、`build.ninja`、`npm-run.py`、Electron `BUILD.gn`、`package.json` 和 `yarn.lock` 原摘要验证通过。详细结果在 `oldworld-gn-preflight/logs/electron-definitions-fixed.xSpbWS.log`。

2026 年 12 月 3 日 02:56:26（UTC+8），原 `out/Release` 恢复两核构建。Ninja PID 为 `4080405`，构建与运行时验收接续日志为 `ninja-dist.fpXg6z.log` 和 `release-followup.SAidEi.log`。

使用本轮 `libicui18n.a`、`libicuuc.a` 和 `icudtl.dat` 链接的独立探针在宿主给出预期字素边界 `0, 1, 6, 8, -1`。探针为 ELF `0x3`、解释器 `/lib64/ld.so.1`、最高 GLIBC `2.27`。本轮 `mksnapshot` 也执行了 JavaScript `Intl.Segmenter` 断言，成功生成隔离快照。相关证据位于 `oldworld-gn-preflight/smoke/typescript-segmenter.IW6Vz9/`。成品 GUI 验收已加入相同用例，待构建完成后在 Electron 主进程和渲染进程各执行一次。

运行时和同构建 SDK 验收通过后，私有打包接续任务将生成 `electron43`、`electron43-common`、`electron43-sandbox` 和 `electron43-dev`。前三个包沿用本机 Electron 43 系列的版本化布局，参考 Debian 12 源码包 `chromium 156.0.8078.114-1~deb12u1` 的 `chromium`、`chromium-common` 和 `chromium-sandbox` 划分，并已按 `.dsc` 核对该打包源码摘要。开发包按本机 `libnode-dev` 的惯例独立提供头文件，并收录 Electron 专用的 libc++ SDK 和 TypeScript 声明。运行依赖由 `dpkg-shlibdeps` 提取，整组包将在 APT 模拟安装和解包运行后交付。当前接续任务跟随最新运行时验收日志，记录在 `oldworld-gn-preflight/logs/electron43-deb-followup.yzIRa2.log`。

2026 年 12 月 3 日 15:08:18（UTC+8），Ninja 在第 7,451 / 12,689 个动作报告内嵌 Node 的 `simdjson.o` 编译失败，旧 sysroot 的 `<sys/auxv.h>` 缺少 `HWCAP_LOONGARCH_LSX` 和 `HWCAP_LOONGARCH_LASX`。同一 sysroot 的 `<asm/hwcap.h>` 提供对应的第 4 和第 5 位。

私有 Clang++ 入口只为 LoongArch 旧 sysroot 的 `third_party/electron_node/deps/simdjson/simdjson.cpp` 增加 `-include asm/hwcap.h`。驱动参数检查覆盖原目标、另一编译单元和宿主 sysroot。原 Ninja 目标生成 ELF `0x3`，GN 参数、构建图及 simdjson 源文件的 SHA256 均通过原摘要核验。使用同一个 `simdjson.o` 和 Chromium 的 libc++ 归档链接的探针使用 `/lib64/ld.so.1`，最高 GLIBC 符号版本为 `2.27`。真实宿主 `AT_HWCAP=0x1fff`，模拟 `ENOENT`、`0`、`0x10` 及 `0x30` 时，本轮编译参数下的实现均为 `fallback`，合法 JSON 解析和非法 JSON 拒绝均通过。证据见 `oldworld-gn-preflight/logs/simdjson-hwcap-target.44MRfH.log`、`simdjson-hwcap-runtime.Euw9qq.log` 及 `oldworld-gn-preflight/smoke/simdjson-hwcap.imUaHF/`。

2026 年 12 月 3 日 15:14:02（UTC+8），从原 `out/Release` 继续运行 `ninja -j2 electron:electron_dist_zip`，绑定 CPU `0,1`。Ninja PID 为 `327509`，恢复时有 5,237 个待处理动作。构建和验收日志分别为 `ninja-dist.llDmmp.log`、`release-followup.VKOIO6.log`，Electron Debian 打包接续任务和 VS Code 桌面打包任务均继续等待验收标记。

2026 年 12 月 3 日 19:01:30（UTC+8），Electron 的 `libnotify_loader.o` 因私有 sysroot 缺少 `libnotify/notify.h` 中断。按麒麟 APT 索引校验 `libnotify-dev` `0.7.9-1kylin2` loongarch64 包，SHA256 为 `33555a810e50db7c780a770891adf5087e2deb3151815845bef42fd0ecf0e7a2`，版本与宿主 `libnotify4` 一致。将包内四个头文件补入私有 sysroot 后，原目标通过并生成 ELF `0x3`。宿主 `libnotify.so.4` 导出生成的加载器所需全部 12 个函数，`args.gn`、`build.ninja` 和 Electron `BUILD.gn` 摘要均一致。证据为 `oldworld-gn-preflight/logs/libnotify-sysroot.a0pgtr.log` 与 `libnotify-target.ro60nt.log`。19:04:51（UTC+8）从原输出恢复两核构建，日志为 `ninja-dist.9uJBnQ.log` 与 `release-followup.1yRvQv.log`。

2026 年 12 月 3 日 20:09（UTC+8），第 510 / 512 个动作尝试链接 `electron`，Rust 静态归档中的旧 ABI 分支重定位 `R_LARCH_SOP_POP_32_S_0_10_10_16_S2` 超出 ±128 MiB。以 HarfRust 的 `compose` 为例，配对的 `R_LARCH_SOP_PUSH_PLT_PCREL` 指向 `core::panicking::panic_bounds_check`，原布局位移为 `-197568856` 字节。基线探针在 `oldworld-gn-preflight/logs/electron-link-map.Kip68g.log` 保存越界记录，链接 map 在 `oldworld-gn-preflight/smoke/electron-link.9mS7Yn/baseline.map`。

私有 `electron-oldworld.lds` 把 Blink、V8、content 的约 94 MiB 可执行代码置于输出段前部，再放入全部 Rust rlib 的约 6 MiB 可执行代码。Rust 调用因此能够覆盖布局两端。原对象和响应文件在该布局下完整重链通过，ELF 为 `0x3`，解释器为 `/lib64/ld.so.1`，最高 GLIBC 符号版本为 `2.28`。Clang++ 驱动对照确认脚本只应用于旧 sysroot 下的 `./electron` 最终链接，且 GN 参数、构建图、链接响应文件的原摘要均通过。日志为 `oldworld-gn-preflight/logs/electron-link-rust-layout.8z3lYQ.log` 与 `electron-link-wrapper-scope.NyM9Hq.log`。20:23:08（UTC+8）从原输出继续分发构建，日志为 `ninja-dist.pPbj5o.log` 与 `release-followup.U1xFN6.log`。

`electron43` 与 Loong64 `code-oss` 的 Debian 控制信息将 `libnotify4` 列为 `Recommends`。Electron 在启动桌面通知功能时动态加载该库，加载失败时会关闭原生通知。头文件来自现有发行包，已由 build sysroot 提供。

2026 年 12 月 3 日 20:26:14（UTC+8），Electron 分发通过 ZIP 完整性、全部八个 ELF 的旧世界 ABI、宿主动态依赖和 Xvfb/D-Bus 窗口验收。主程序与 Crashpad 最高 GLIBC 符号版本为 `2.28`，其余六个 ELF 为 `2.27`。可见 `BrowserWindow` 捕获到 480×253 像素，主进程和渲染进程的 `Intl.Segmenter` 给出相同预期字素边界。实际版本为 Chromium `150.0.7871.250`、Node `24.22.1`、模块 ABI `148`。`electron-build/desktop-assets/` 内的 `electron-v43.8.10-linux-loong64.zip` SHA256 为 `f14ef82c4e074a5bdd91f8419005f04af24edca02ce1ed7760886ad5a4178927`，同目录含二进制模式校验清单及 `.runtime-verified`。日志为 `oldworld-gn-preflight/logs/smoke-dist.teNQy9.log`，窗口记录和截图位于 `oldworld-gn-preflight/release-smoke.YMgoLu/`。

20:29:01（UTC+8），同批构建的 `node-v43.8.10-headers.tar.gz`、`libcxx_headers.zip`、`libcxxabi_headers.zip`、`libcxx_objects.zip` 通过归档校验。用这些归档编译的旧世界原生模块由实际 Electron 43.8.10 加载，返回预期字符串。证据见 `oldworld-gn-preflight/logs/ninja-sdk.6krDPS.log` 和 `smoke-sdk.QZY614.log`。

20:31:31（UTC+8），`electron43`、`electron43-common`、`electron43-sandbox`、`electron43-dev` 四个 `43.8.10-1` loongarch64 包通过 APT 联合安装模拟及解包运行验证，并写入各自的 `binaries/<包名>/loongarch64/`。包名、版本、架构及 SHA256 另外独立复核。四包校验值和打包过程见 `oldworld-gn-preflight/logs/electron43-deb-followup.yzIRa2.log`，APT 结果见 `electron-build/deb.IobnUH/apt-simulation.log`。
