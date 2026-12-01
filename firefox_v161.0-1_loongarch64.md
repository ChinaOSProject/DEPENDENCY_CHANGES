# Firefox 161.0-1 LoongArch64 简体中文适配报告

## 源码和构建

- Mozilla `FIREFOX_161_0_RELEASE` 的提交为 `9c70d5d48c866afc2e581d6b7ff6de98a1371d99`。保留 LoongArch ABI v0、seccomp、麒麟系统缺失本地首页时的回退和 Mozilla 官方品牌。沿用 Debian 10 构建容器、Clang 22.1.8、Rust 1.98.1 和 WASI SDK 27.0。
- 简体中文资源取自 Firefox 161.0 的 `l10n-changesets.json` 指定的 [Mozilla 本地化提交](https://github.com/mozilla-l10n/firefox-l10n/commit/42a7ce6302b5a5214997f637a18ce68ca1103e3d)。用 `--enable-ui-locale=zh-CN` 和 `--with-l10n-base` 构建，执行 Mozilla 的 `chrome-zh-CN` 目标合并翻译，再将 `zh-CN` 加入内置语言清单。新配置首次启动即可离线显示简体中文。
- 依照 [Debian Firefox 161.0-1 源码包](https://deb.debian.org/debian/pool/main/f/firefox/firefox_161.0-1.debian.tar.xz) 的包名及运行依赖惯例。简体中文资源放入主包，以支持安装后直接显示中文。桌面条目包含简体中文名称和说明，已有本地用户的桌面快捷方式按用户权限创建和卸载。
- 运行依赖通过包内 ELF 和 Debian 10 库符号计算。`libasound2 (>= 1.0.16), libatk1.0-0 (>= 1.12.4), libc6 (>= 2.28), libcairo-gobject2 (>= 1.10.0), libcairo2 (>= 1.10.0), libdbus-1-3 (>= 1.9.14), libffi7 (>= 3.3~20180313), libfontconfig1 (>= 2.12.6), libfreetype6 (>= 2.6), libgcc1 (>= 1:8.3.0-6.lnd.vec.36.1), libgdk-pixbuf2.0-0 (>= 2.22.0), libglib2.0-0 (>= 2.39.90), libgtk-3-0 (>= 3.13.7), libpango-1.0-0 (>= 1.14.0), libpangocairo-1.0-0 (>= 1.14.0), libx11-6, libx11-xcb1 (>= 2:1.6.9), libxcb-shm0, libxcb1, libxcomposite1 (>= 1:0.3-1), libxcursor1 (>> 1.1.2), libxdamage1 (>= 1:1.1), libxext6, libxfixes3 (>= 1:5.0), libxi6, libxrandr2 (>= 2:1.4.0), libxrender1`。

## 验证和产物

- 原生 LoongArch64 包内 24 个 ELF 通过 ABI v0 检查。最高 GLIBC 导入版本为 `2.28`。验证了包内 MD5，以及 WebAssembly、Canvas 和 Cookie。
- Debian 10 隔离环境从 `160.0.1-5` 升级至 `161.0-1`。在断网、`C.UTF-8` 系统 locale 和新 Firefox 配置下，应用菜单可直接打开题为“设置”的中文界面。检查了中文桌面入口、文件所有者、卸载清理和 APT 依赖。
- 宿主加载本地 HTTP 网页后，实测网页内容进程的线程为 `Seccomp: 2` 和 `NoNewPrivs: 1`。现代 LoongArch 内核尚未实测。
- 安装包为 `firefox_v161.0-1_loongarch64.deb`，大小 92834280 字节，SHA-256 为 `b44916a05d2abf425b1cf42655244c677aa2346812a7a5654b7a74630aa8c016`。
- Firefox 构建配套组件的校验和和共装测试结果记录在构建缓存的 `logs/components.log`。
