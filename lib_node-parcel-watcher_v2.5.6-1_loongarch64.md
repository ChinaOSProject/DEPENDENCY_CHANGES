# Parcel watcher 2.5.6 for Kylin V10 SP1 LoongArch64

The frozen VS Code lockfile selected `@parcel/watcher@2.5.6` from [parcel-bundler/watcher](https://github.com/parcel-bundler/watcher). The module built with old-world GCC 13.4 and the Electron 43.8.10 headers. It uses ELF flags `0x3` and requires at most `GLIBC_2.27`, with statically linked C++ and GCC runtimes.

The `node-parcel-watcher` Debian package follows the multiarch Node addon layout used by `node-node-pty`. The package contains the JavaScript loader and locally built `.node` module. Its declared runtime baseline is Node `24.22.1` and glibc `2.28` for the target system.

The watcher from the extracted package reported a file event under Node 24.22.3. The target Electron load test remains pending.

- Artifact `binaries/node-parcel-watcher/loongarch64/node-parcel-watcher_v2.5.6-1_loongarch64.deb`
- SHA-256 `5b092018b405c9ff48295739d48d32841d44575ae59fd2cf46d1cc8ea687633e`
