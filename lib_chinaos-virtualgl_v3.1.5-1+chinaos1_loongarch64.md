# VirtualGL 3.1.5 EGL interposer

VirtualGL source: https://github.com/VirtualGL/virtualgl

This private package uses the upstream 3.1.5 source release and installs its `libvglfaker.so` to `/opt/chinaos/virtualgl/lib`. The upstream `release/deb-control.in` supplied the packaging reference. The package carries the interposer used by the Wine launcher, with the distribution's EGL and Mesa libraries and the pinned private X11 dependencies.

The library uses LoongArch LP64D, has SHA-256 `0d539743fe3f4b304e46d4a95bbf7132cd631126e5698aca95b4cc2bc8af2659`, and passed dynamic relocation checks in the Debian 10 container. The installed game process mapped this exact library. Replanted used AMD OLAND through Mesa EGL under isolated Xvfb on the target host.

The upstream 3.1.5 release tarball and library build configuration are pinned in the local adaptation archive. The tarball SHA-256 is `8a3249c4fa8eea928362ca97b8fe16e5b356e3a18cd16d87e3efa72a870750b6`.
