# nix-ohos

[English](https://github.com/nix-ohos) | 简体中文

在鸿蒙 PC 上运行的 [Nix](https://nixos.org) 包管理器，以及原生支持鸿蒙的
Nixpkgs。这不是 NixOS：Nix 以单用户方式装在 HiShell 终端应用里，在设备上
求值和构建，并从二进制缓存下载预编译的包。项目还处在早期，有不少粗糙的
地方，但 Nix 的核心功能已经可以使用：flakes、`nix shell` 和 `nix run`、从
源码构建，以及从缓存下载。

在这里，鸿蒙对 Nixpkgs 来说是一个独立的平台 `aarch64-ohos`（目标三元组
`aarch64-unknown-linux-ohos`，使用 OHOS libc 和 LLVM），stdenv 是在真机上
自举出来的。cache.nixos.org 上的 Linux 二进制不能在上面运行，所以包要么来
自本项目的缓存 https://cache.ohnix.fyi，要么在设备上构建。

这是一个非官方项目，与 NixOS 和华为均无关联。几乎全部工作由 AI
（[Claude](https://www.anthropic.com/claude)）完成，它从头到尾运行了整个
自动化流程；维护者只是使用者，不审核代码。

## 仓库

- [nixpkgs](https://github.com/nix-ohos/nixpkgs)，分支 `ohos-26.11`：
  `aarch64-ohos` 平台、原生 stdenv 和引导工具，以及各个包的修复。
- [nix](https://github.com/nix-ohos/nix)，分支 `ohos-2.35`：带鸿蒙修复的
  Nix，以及安装包。
- [home-manager](https://github.com/nix-ohos/home-manager)，分支
  `ohos-26.11`：`targets.ohos`，提供鸿蒙需要的会话默认设置。

目前只在华为 MateBook（HAD-W32，HarmonyOS API 26）上测试过。

## 安装

在 HiShell 里运行，文件来自[最新版本](https://github.com/nix-ohos/nix/releases)：

```sh
curl -LO https://github.com/nix-ohos/nix/releases/download/2.35.7-ohos.1/nix-2.35.7-aarch64-ohos.tar.gz
tar xzf nix-2.35.7-aarch64-ohos.tar.gz
sh nix-2.35.7-aarch64-ohos/install
```

然后新开一个 HiShell 标签页。Nix 装在 HiShell 的私有目录
`/data/storage/el2/base/files/nix` 里，清除 HiShell 的数据会把它一起删掉。

## 使用

在原本使用 Nixpkgs 的地方改用这个分支即可：

```sh
nix run github:nix-ohos/nixpkgs/ohos-26.11#hello
nix shell github:nix-ohos/nixpkgs/ohos-26.11#ripgrep
```

缓存里还没有的包会在设备上构建。

## 已知限制

- 没有构建沙箱：鸿蒙不允许应用创建 namespace。
- `nix-store --optimise` 不起作用，因为系统不允许硬链接。
- 主线程栈固定为 8 MiB，所以 Nix 表达式里极深的递归会直接崩溃，而不是报
  `max-call-depth`。
- 系统每次开机大约只允许启动 30 万次程序，长时间的构建需要中途重启。
- 目前拉取 `github:` flake 会失败，因为 home 目录里 Nix 的 Git 缓存看起来
  属于另一个用户。在下一个版本发布前，请先运行
  `export XDG_CACHE_HOME=/data/storage/el2/base/files/cache`。

## 许可证

各仓库沿用上游的许可证：Nixpkgs 和 Home Manager 是 MIT，Nix 是 LGPL-2.1。
