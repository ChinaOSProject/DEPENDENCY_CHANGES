# esbuild 0.28.1-1 for Kylin V10 SP1 LoongArch64

VS Code 1.148.0 also locks esbuild 0.28.1 for part of the extensions workspace. The registry's Linux Loong64 executable exited with `SIGSEGV` on the Kylin V10 SP1 host (kernel 5.4.18-168, glibc 2.28). The upstream esbuild v0.28.1 Go module was downloaded through the Go module proxy and verified against the Go checksum database. Its source was built as-is.

The build reused the project's Go 1.27.1 old-world SDK. It used `CGO_ENABLED=0`, `GOTOOLCHAIN=local`, and `go install -p=2 -trimpath -ldflags='-s -w -buildid=' github.com/evanw/esbuild/cmd/esbuild@v0.28.1`. The resulting static LoongArch64 ELF has flags `0x3`, no program interpreter, and no dynamic library dependencies or GLIBC symbol floor.

The package follows the Debian `esbuild` CLI package and installs `/usr/bin/esbuild` with license texts in `/usr/share/doc/esbuild/copyright`. Its Debian architecture is the host's `loongarch64`. Both the built executable and the one extracted from the `.deb` printed `0.28.1` and transformed a TypeScript smoke input that printed `42` under Node.js.

- Artifact `binaries/esbuild/loongarch64/esbuild_v0.28.1-1_loongarch64.deb`
- SHA-256 `66fba6331c7fadddd722da8faac37ef1a303b3e96cbfda107099384dee223b0f`
- References [upstream release](https://github.com/evanw/esbuild/releases/tag/v0.28.1), [Debian package](https://packages.debian.org/sid/esbuild)
