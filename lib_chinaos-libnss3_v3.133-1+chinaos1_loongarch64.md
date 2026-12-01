# NSS 3.133-1+chinaos1 LoongArch64 适配报告

- 上游 GitHub 仓库为 [nss-dev/nss](https://github.com/nss-dev/nss)。本次使用 Firefox 161.0 发布树内的 NSS 3.133，随浏览器在 Debian 10 LoongArch64 环境中构建。
- 沿用 Debian NSS 的运行库、开发文件和管理工具分包方式，提供 `chinaos-libnss3`、`chinaos-libnss3-dev`、`chinaos-libnss3-tools`。运行库和工具安装在 `/usr/lib/chinaos-nss`，与系统 NSS、NSPR 并存。开发包提供专用 pkg-config 文件和头文件。
- 校验阶段验证 SONAME、LoongArch ABI v0 和 GLIBC 2.28 上限。在隔离环境共装所有配套包，测试 NSS 初始化、证书数据库创建及 PKCS#12 导出和读取。

## 产物校验

- `chinaos-libnss3_v3.133-1+chinaos1_loongarch64.deb`，SHA-256 `ae7306a7f52b5e0bb62c194a9c0d3fc1f27fe2f51071af9e2d6073fa5861f4dd`。
- `chinaos-libnss3-dev_v3.133-1+chinaos1_loongarch64.deb`，SHA-256 `3d14839b2c0061ef0d3262f448757b68fb4d36d95f88668e1f7e124b5f93b2dc`。
- `chinaos-libnss3-tools_v3.133-1+chinaos1_loongarch64.deb`，SHA-256 `b07da7662cb99666ebc9ceffed8faaea496dd825cbea6148eefdd7f9cf5ff94b`。
