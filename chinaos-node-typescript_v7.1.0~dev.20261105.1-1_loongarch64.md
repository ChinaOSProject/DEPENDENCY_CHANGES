# TypeScript 7 native compiler for Kylin V10 SP1 LoongArch64

VS Code 1.148.0 pins `typescript@7.1.0-dev.20261105.1` under its `@typescript/native` alias. The published platform packages omit Linux Loong64. The native compiler was built without source changes from commit `c46bcd6089ea2e5e84e7fcc60845ac884a5b0ac1`, matching the npm package's `gitHead`. The GitHub source archive had SHA-256 `5637d78e294ba597d0c07d0ede7f0f9f132bf1fc46ea6fb3b05707379dcfcd2f`.

The build reused the existing Go 1.27.1 old-world SDK. It ran `CGO_ENABLED=0 go build -p=2 -mod=readonly -trimpath -buildvcs=false` in `tsc` against `./cmd/tsc`, with the upstream version override and embedded standard TypeScript declarations. The executable is a static LoongArch64 ELF, flags `0x3`, with no interpreter or shared-library dependencies. It passed the VS Code `configuration-editing` browser project type check through the upstream npm wrapper.

Debian packages the TypeScript compiler as `node-typescript`. This compatibility build is named `chinaos-node-typescript` and exposes the native compiler through `/usr/bin/tsc7` pointing to `/usr/lib/chinaos-node-typescript/tsc`. Debian's existing `tsc` path remains available to its owning package. The package contains the upstream license and notices, plus the linked Go library license texts.

The compiler extracted from the package printed `Version 7.1.0-dev.20261105.1`, compiled a TypeScript file, and generated JavaScript that printed `42` on the target host.

- Artifact `binaries/chinaos-node-typescript/loongarch64/chinaos-node-typescript_v7.1.0~dev.20261105.1-1_loongarch64.deb`
- SHA-256 `8b18abeb71d42d97873ee7fd49845c23dbf963153a77360a59fa606f806f0cff`
- References [upstream source](https://github.com/microsoft/TypeScript/tree/c46bcd6089ea2e5e84e7fcc60845ac884a5b0ac1), [Debian compiler package](https://packages.debian.org/sid/node-typescript)
