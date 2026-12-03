# native-keymap 3.3.9 on Kylin V10 SP1 LoongArch

Code - OSS 1.148.0 locks [`microsoft/node-native-keymap`](https://github.com/microsoft/node-native-keymap) at npm version `3.3.9`. Its native library provides X11 keyboard layout and key mappings. The locked source built with node-gyp `12.4.0`, Clang and LLD `22.1.8`, the glibc 2.28 LoongArch sysroot, and Node and libc++ headers and archives from the same Electron `43.8.10` build.

The build used the sysroot X11 development files and headers from Kylin `libxkbfile-dev 1:1.1.0-1`, matched to the installed `libxkbfile1` version. The extracted build package matched SHA256 `a5f308c01c55636ae380825248d97ff0523f73a197d7d4430f27d6946f9eaad9`. The native module uses ELF flags `0x3` and requires at most `GLIBC_2.27`. Its `DT_NEEDED` entries include `libX11.so.6` and `libxkbfile.so.1`. The loader resolved every dependency on the target system.

`node-native-keymap` follows the workspace's Debian native Node add-on layout used by `node-node-pty`. It places the JavaScript entry point, TypeScript declarations and native module under the architecture-specific Node module directory. Its native dependencies come from `dpkg-shlibdeps`. The Node-API plugin accepts either Node.js or Electron 43. The Code - OSS package embeds its own copy in `node_modules.asar.unpacked`.

The extracted Debian package returned the US XKB layout and mapped `KeyA` to `a` in Xvfb under Node `22.23.5`, Node `24.22.3`, and Electron `43.8.10` with module ABI `148`. APT simulated installing it alongside the Electron runtime and common package.

The Debian package is `node-native-keymap_v3.3.9-1_loongarch64.deb`. SHA256 is `e7cb47ba9838fb9fff9ff9c846801188ce41dbbb55759880568b97a19347d928`. Compilation evidence is in `logs/build-native-keymap.3N8tm0.log`. The unpacked probes and APT result are in `pkg/native-keymap.mn5bkV/deb.onHMvK/` under the build cache.
