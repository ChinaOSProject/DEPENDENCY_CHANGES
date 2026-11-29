# Wine Proton 11.0 AMD64 on LoongArch

ValveSoftware Wine source: https://github.com/ValveSoftware/wine

The Wine `loong64` branch is based on `upstream/main` through `debian10`. The Wine source used for revision 154 is recorded at `7f51a4c5fd24bf8d00cd01d4c2d3747e5760ba1b`. The five local commits add the experimental CPU64 host, an explicit GLX provider, Win32 double-click timer dispatch, input context calls and AMD64 IME key state marshalling. The CPU backend interprets the Windows AMD64 instructions while Wine runs natively on LoongArch. The explicit opt-in applies to both the Wine client and the wineserver.

The package layout follows the separate [Debian `wine64` loader](https://packages.debian.org/bookworm/wine64) and [versioned `libwine` dependency](https://packages.debian.org/bookworm/libwine). Here the base supports the LoongArch Unix host and the native Wine process initialization. The second package adds the AMD64 Windows modules and depends on the exact base and CPU64 backend versions. Their private `/opt/chinaos/wine-proton-amd64` installation path and `chinaos-wine-amd64` entry point allow them to coexist with distribution Wine and with the GOTY packages.

The 526-file runtime was copied from the tested payload by SHA-256 with the actual revision 154 `ntdll.so` selected from the verified test mount. The 55 AMD64 PE modules had 7,429 ordinary imports resolve against package providers. The four primary Replanted images resolved all 970 ordinary and three delay imports, including ordinal and API-set redirects. The selected game flow exercised a subset of Win32 APIs. There are 133 optional delay imports from Wine DLLs for providers outside this built module set. `RoGetBufferMarshaler` resolves to the upstream stub in `wintypes.dll`.

The native artifacts use LoongArch LP64D `e_flags=3`, GLIBC versions through 2.27, and the 2.28 target system. `ldd -r` for the private build passed in an isolated Debian 10 package installation. The native dependencies use the distribution GCC support libraries. X11 uses the pinned ChinaOS `libx11-6-proton` and `libx11-xcb1-proton` packages. The package test used a new prefix and a real AMD64 program returning exit status 37.

The corresponding Wine revision and build records are retained in the local adaptation archive. See the companion game report for the gameplay result and limitations.
