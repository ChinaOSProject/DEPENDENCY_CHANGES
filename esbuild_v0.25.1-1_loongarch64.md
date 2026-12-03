# esbuild 0.25.1-1 for Kylin V10 SP1 LoongArch64

Electron 43.8.10 uses esbuild 0.25.1 to build Chromium DevTools. The original Go source was built for the host with the existing old-world Go SDK and `CGO_ENABLED=0`. The native executable replaced the archived x64 binary in the private Chromium build tree. Ninja completed DevTools packaging actions with this tool.

The package follows the Debian `esbuild` CLI layout with `/usr/bin/esbuild` and the license texts under `/usr/share/doc/esbuild/`. The extracted binary printed `0.25.1` and transformed a TypeScript input. Host Node executed the generated JavaScript and printed `148`. The ELF has LoongArch flags `0x3` and no interpreter, dynamic libraries or GLIBC symbol requirements. [Upstream esbuild v0.25.1](https://github.com/evanw/esbuild/tree/v0.25.1) · [Debian esbuild](https://packages.debian.org/trixie/esbuild)

- Artifact [esbuild_v0.25.1-1_loongarch64.deb](/home/laevatein/ChinaOSProject/binaries/esbuild/loongarch64/esbuild_v0.25.1-1_loongarch64.deb)
- SHA-256 `95101cd1133cbffb9c8f46e7393de570f280cbf98211b3c6c3086698283a4ddb`
- Verification [tool-package-abi.log](/mnt/chinaos-cache/ChinaOSProject-cache/vscode-1.148.0/electron-build/oldworld-gn-preflight/logs/tool-package-abi.log)
