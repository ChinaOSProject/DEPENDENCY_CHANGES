# VS Code SQLite 5.1.12-vscode for Kylin V10 SP1 LoongArch64

The frozen VS Code lockfile selected `@vscode/sqlite3@5.1.12-vscode` from [microsoft/vscode-node-sqlite3](https://github.com/microsoft/vscode-node-sqlite3). The module built with old-world GCC 13.4 and the Electron 43.8.10 headers. Static linkage of the C++ and GCC runtimes avoids a `GLIBCXX` requirement above the base system. The resulting `vscode-sqlite3.node` is LoongArch ELF64 with flags `0x3` and requires at most `GLIBC_2.28`.

Kylin provides the conventional `node-sqlite3` package at `4.1.1+ds1-1build1`. The VS Code fork uses the package name `chinaos-node-sqlite3` and the separate `@vscode/sqlite3` module path under the multiarch Node directory. The package depends on `nodejs (>= 24.22.1)` and `libc6 (>= 2.28)`.

An SQL operation passed under Node 24.22.3 using the files extracted from the package. The target Electron load test remains pending.

- Artifact `binaries/chinaos-node-sqlite3/loongarch64/chinaos-node-sqlite3_v5.1.12+vscode-1_loongarch64.deb`
- SHA-256 `6c374680164bc1e041d868a4b9aaff07a9921927cee1e4e9110e14ed5d1f39b0`
