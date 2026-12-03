# VS Code spdlog binding 0.15.8 for Kylin V10 SP1 LoongArch64

The frozen VS Code lockfile selected `@vscode/spdlog@0.15.8` from [microsoft/node-spdlog](https://github.com/microsoft/node-spdlog). The module built with old-world GCC 13.4 and the Electron 43.8.10 headers. The `.node` file uses ELF flags `0x3`. It requires at most `GLIBC_2.27` and carries the C++ and GCC runtimes statically.

The Debian `node-vscode-spdlog` package follows the Node native addon layout used by `node-node-pty`. It ships the JavaScript entry point and binding as a Node module. Its declared runtime baseline is Node `24.22.1` and glibc `2.28` for the target system.

The extracted package wrote a log under Node 24.22.3. The target Electron load test remains pending.

- Artifact `binaries/node-vscode-spdlog/loongarch64/node-vscode-spdlog_v0.15.8-1_loongarch64.deb`
- SHA-256 `f75fb909358e0a07ca2165cf618f857f52d67c7edd84a2e53895a9b08a08be81`
