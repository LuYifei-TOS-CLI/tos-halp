# halp for TerraMaster TOS

在终端运行 halp，查找已安装命令的帮助或版本选项。上游开发者为 Orhun Parmaksız，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载与 TNAS 架构对应的 Deb（`amd64` 对应 x86_64，`arm64` 对应 aarch64）和 `SHA256SUMS`，核对摘要后在应用中心手动安装，也可从应用中心卸载。 [TOS 包 Releases](https://github.com/LuYifei-TOS-CLI/tos-halp/releases)

```sh
halp ls
```

工具会实际运行所选命令并尝试常见帮助和版本参数，建议对可信且熟悉的命令使用。

## 上游与许可证

安装包使用 soarpkgs 固定清单的上游 Linux 可执行文件，并附有许可证。 [上游项目](https://github.com/orhun/halp) · [对应版本源码](https://github.com/orhun/halp/tree/v0.2.0) · [源码归档](https://github.com/orhun/halp/archive/refs/tags/v0.2.0.tar.gz)
