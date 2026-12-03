# VS Code policy watcher 1.7.0 for Kylin V10 SP1 LoongArch64

The frozen VS Code lockfile selected `@vscode/policy-watcher@1.7.0` from [microsoft/vscode-policy-watcher](https://github.com/microsoft/vscode-policy-watcher). Old-world GCC 13.4 and the Electron 43.8.10 headers built the unchanged addon sources with static C++ and GCC runtimes. The `.node` file uses ELF flags `0x3` and requires at most `GLIBC_2.27`.

The Debian package uses the multiarch Node addon layout and depends on `nodejs (>= 24.22.1)`, `libc6 (>= 2.27)` and `node-bindings`. Node 24.22.3 loaded `createWatcher` from the extracted package with Kylin's `node-bindings` `1.2.1-1` extracted alongside it.

- Artifact `binaries/node-vscode-policy-watcher/loongarch64/node-vscode-policy-watcher_v1.7.0-1_loongarch64.deb`
- SHA-256 `8d9005115702f2c103139ac302f8135e3b03ed5a226a0783db4521dd3fde4351`
