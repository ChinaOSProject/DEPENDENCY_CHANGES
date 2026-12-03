# VS Code native watchdog 1.4.6 for Kylin V10 SP1 LoongArch64

The frozen VS Code lockfile selected `@vscode/native-watchdog@1.4.6` from [microsoft/node-native-watchdog](https://github.com/microsoft/node-native-watchdog). Old-world GCC 13.4 and the Electron 43.8.10 headers built the unchanged addon sources with static C++ and GCC runtimes. The `.node` file uses ELF flags `0x3` and requires `GLIBC_2.27`.

The Debian package follows the multiarch Node addon layout used by `node-node-pty` and declares `nodejs (>= 24.22.1)` and `libc6 (>= 2.27)`. From the extracted package, Node 24.22.3 loaded the binding and exposed its `start` and `exit` methods.

- Artifact `binaries/node-vscode-native-watchdog/loongarch64/node-vscode-native-watchdog_v1.4.6-1_loongarch64.deb`
- SHA-256 `97b5b7d21e50e5a5494e428aa0c54d6bbe9773c397d34c6fd5a5068bf320cc90`
