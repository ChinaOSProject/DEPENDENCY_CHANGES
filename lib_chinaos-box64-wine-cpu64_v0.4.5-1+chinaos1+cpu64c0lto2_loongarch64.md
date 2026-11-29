# Box64 interpreter backend for Wine CPU64

Box64 source: https://github.com/ptitSeb/box64

`chinaos-box64-wine-cpu64` packages the Box64 0.4.5 C0 interpreter LTO candidate and its stopped-entry adapter in `/opt/chinaos/box64-wine-cpu64/lib`. The C0 library is opened by the adjacent adapter. The architecture's native `CONTEXT` is translated by the independent Wine CPU64 interface. This package is tied to the Wine AMD64 runtime and can coexist with the separate i386 WoW64 `box64-wine` package.

The shared library and adapter preserve the game-tested SHA-256 values `df5edd13cd5bf5e371726e605bdeacd16a5541028db5da91e023374fc935e2bf` and `69dbecff39d07db3aa187362e4ff15b8090999d63f5b7c685d5a774d70044117`. Their ELF architecture is LoongArch LP64D. Both used the target distribution glibc successfully during the offline AMD64 `exit37` test. The game process mapped both files, verified by mapping inode and hash.

The corresponding source, LTO build commands, execution-check glue and stopped-entry adapter are retained in the local adaptation archive.
