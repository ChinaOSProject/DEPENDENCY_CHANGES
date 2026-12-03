# node-pty 1.2.0-beta.18 for Kylin V10 SP1 LoongArch64

The published `node-pty@1.2.0-beta.18` source comes from [microsoft/node-pty](https://github.com/microsoft/node-pty). VS Code 1.148.0 pins it for its terminal. The npm package was installed from the frozen lockfile and rebuilt without source changes using node-gyp and the project's existing old-world GCC 13.4.0. The build used the Electron 43.8.10 headers with `--arch=loong64`.

The resulting N-API binding is LoongArch ELF64 with flags `0x3` and highest requirements `GLIBC_2.28`, `GLIBCXX_3.4.22`, and `CXXABI_1.3.9`. Its runtime dependencies include libc, libstdc++6 and libgcc1. The package follows Debian's [node-node-pty](https://packages.debian.org/sid/node-node-pty) naming and multiarch Node module layout. The payload includes its JavaScript API, declaration files and the locally compiled `.node` file.

Node.js 24.22.3 loaded the built binding and ran a shell process in a pseudoterminal. The same test, repeated against the files extracted from the package, captured `packaged-node-pty-ok` with exit code zero. The full Electron desktop runtime still needs end-to-end validation.

- Artifact `binaries/node-node-pty/loongarch64/node-node-pty_v1.2.0~beta.18-1_loongarch64.deb`
- SHA-256 `7f5c35f800232feec6e394ab7ca215b4d238e9697491a71ad7937b61b39925bf`
