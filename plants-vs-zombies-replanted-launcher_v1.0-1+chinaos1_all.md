# Plants vs. Zombies: Replanted on LoongArch

The launcher runs the existing Windows AMD64 game on the native LoongArch Wine Proton 11.0 revision 154 runtime using the Box64 interpreter. It starts with one Unity job worker and uses VirtualGL with Mesa EGL. The game files are supplied by the user. The runtime and launcher use private paths and a dedicated Wine prefix.

On November 28, 2026, the original build reached the first tutorial, selected the Peashooter and rendered it on the lawn. The sun counter changed from 150 to 50. The 63.469-second post-planting interval contained 132 matching presents (2.08 FPS, 599.634 ms P95). The original service later reached its 12-hour time limit.

On November 29, the packaged launcher started the same game from a new prefix. It reached the menu and new player dialog after the observer sent four X11 clicks bound to the game window and Linux PID. The process mapped the pinned Wine ntdll, Box64 adapter and interpreter, VirtualGL and X11 libraries. The observer missed text entry in the new player dialog, and systemd stopped the test after its 90-minute runtime limit. There is no separate packaged first-level FPS result. The two tests used 1600x900 Xvfb and Radeon OLAND.

The isolated Debian 10 install had an empty `dpkg --audit` and a successful `apt-get check`. Dynamic relocations resolved for 119 packaged ELF files. A real AMD64 executable returned 37, and a second AMD64 fixture accepted an X11-injected key and verified its input method context. The launcher package passed local signed APT index generation with the exact LFS byte identities.

The five Debian packages passed local validation. A public APT release is pending publication of the corresponding Wine source. For the local `loongarch64` packages, install the launcher and its dependencies, then run `plants-vs-zombies-replanted /path/to/Replanted.exe` from an X11 session. Startup on this interpreter takes substantial time. Audio was silent in the isolated game test. The FPS results cover the first tutorial on the tested GPU and do not establish general game compatibility. Wine revision 155 is separate from these packages.
