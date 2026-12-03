# Ripgrep 15.2.0 with PCRE2 for Kylin V10 SP1 LoongArch64

The source is [BurntSushi/ripgrep](https://github.com/BurntSushi/ripgrep) release `15.2.0`. The unchanged source built from its frozen Cargo lock using the old-world Rust 1.98.1 standard library, Clang and LLD 22.1.8. The build enabled `pcre2` and compiled PCRE2 10.45 statically from the locked `pcre2-sys` source.

The output uses LoongArch ELF flags `0x3`, requests `/lib64/ld.so.1` and requires at most `GLIBC_2.28`. The package dependencies were derived using the host's `dpkg-shlibdeps`. The Kylin host already has `ripgrep 15.2.0-0local1`. The `chinaos-ripgrep` package places the PCRE2-enabled executable under `/usr/lib/chinaos-ripgrep/` and exposes it as `/usr/bin/chinaos-rg`.

The command from the extracted package reported PCRE2 and JIT support, and an actual lookahead search passed. VS Code stages the same tested binary under its `@vscode/ripgrep-universal` Linux Loong64 path.

- Artifact `binaries/chinaos-ripgrep/loongarch64/chinaos-ripgrep_v15.2.0-1_loongarch64.deb`
- SHA-256 `bdd1e68d3ece15835b70360d3412c5756331d6ee2d0b6c90852ada7334e83e84`
