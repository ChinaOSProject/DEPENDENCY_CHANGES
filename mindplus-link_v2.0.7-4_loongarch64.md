# Mind+ Link 2.0.7-4（LoongArch64）

## 修订内容

以已发布的 `mindplus-link` 2.0.7-3 为基线。该版本在后台调用 `xdg-open` 后立即返回成功，浏览器启动命令的错误和退出码均未保留。`xdg-open` 已安装但执行失败时，启动器不会尝试 `gio open`。已在受控环境复现这一分支，反馈设备的具体故障原因仍待复测。

新版按 `xdg-open`、`gio open`、`sensible-browser` 的顺序调用系统打开器，前一个命令不可用或返回失败时尝试下一个。浏览器命令可运行至自行退出。所有打开器均失败时，启动器返回错误，并在可用时通过 `notify-send` 提示手动访问。启动记录和错误输出保存在 `$XDG_STATE_HOME/mindplus-link/desktop.log`，默认路径为 `~/.local/state/mindplus-link/desktop.log`。

## 交付与验证

- 安装包为 `mindplus-link/loongarch64/mindplus-link_v2.0.7-4_loongarch64.deb`，SHA-256 为 `e445763e61a78eb0efd37d04891f32bddad157be664c261d2756b7528aa1aa76`。
- 使用目标麒麟系统的 `dpkg-query -S` 核对包归属。`xdg-open` 由 `xdg-utils` 提供，沿用 `Recommends: xdg-utils`。`gio` 和 `sensible-browser` 分别由 `libglib2.0-bin` 和 `sensible-utils` 提供，存在时用于回退。
- 对比新旧包的文件权限、属主、链接目标及内容哈希。改动限于桌面启动脚本、包内说明和 Debian 修订号。原生二进制相同，随包 Node 运行库所需的最高 glibc 符号版本仍为 `GLIBC_2.28`。
- 在麒麟 LoongArch64 上解包测试首选打开器、回退、全部失败、运行超过十秒的打开器和独立端口上的后台进程。另用系统 `gio open` 及临时 HTTPS 默认处理程序验证 URL 交付。本轮未在宿主机安装新包，尚未在反馈设备验证浏览器窗口。
