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
curl -LO https://github.com/nix-ohos/nix/releases/download/2.35.7-ohos.6/nix-2.35.7-aarch64-ohos.tar.gz
tar xzf nix-2.35.7-aarch64-ohos.tar.gz
sh nix-2.35.7-aarch64-ohos/install
```

然后新开一个 HiShell 标签页。Nix 装在 HiShell 的私有目录
`/data/storage/el2/base/files/nix` 里，清除 HiShell 的数据会把它一起删掉。

升级时，用同样的方式运行新版本的安装器即可，已装的包会保留。也可以用
`nix upgrade-nix`，但 profile 由 `nix profile` 管理时不行。

## 使用

安装器把 flake registry 里的 `nixpkgs` 和 `home-manager` 指向了这两个分支，
所以常用命令可以直接用：

```sh
nix run nixpkgs#hello
nix shell nixpkgs#ripgrep
nix profile add nixpkgs#jq
```

安装器还会订阅一个 `nixpkgs` channel（Nixpkgs 鸿蒙分支的 tarball），所以
不用 flake 的命令也能用：`nix-shell -p hello`、`nix-env -iA nixpkgs.hello`、
`import <nixpkgs>`。不需要的话，给安装器加上 `--no-channel-add`。

在自己的 flake 里，把 Nixpkgs 输入写成 `github:nix-ohos/nixpkgs/ohos-26.11`，
系统写成 `aarch64-ohos`。`nix flake init` 的模板用的是上游 Nixpkgs，这两处
都要改。

除了 Nix 和标准环境，缓存里还有常用的命令行工具，比如 Git、delta、gitui、
GnuPG、OpenSSH、mosh、curl、xh、rsync、ripgrep、fd、fzf、jq、bat、eza、tmux、
Zellij、Zsh、fish、Vim、Neovim、Helix、Emacs（`emacs-nox`）、Starship、uv、gopls，
Nix 工具 alejandra、statix、deadnix、nvd，以及 C 和 C++（Clang）、Rust、Go、Python、
Perl、Ruby、Lua、Node.js（含 npm）的编译器和解释器，NumPy、pandas、pydantic、
Black、pipx 等 Python 包，以及 Graphviz 和 memcached。缓存里还没有的包会在设备上构建。

## Home Manager

按 [Home Manager 手册](https://nix-community.github.io/home-manager/)里独立
安装的步骤即可：

```sh
nix run home-manager -- init --switch
```

在鸿蒙上，`init` 生成的 flake 会使用这两个分支，`targets.ohos` 默认开启。
它会让 Home Manager 管理的 shell 加载 Nix，作用和安装器写进 `.zshrc`、
`.bashrc`、`.profile` 的那一行相同。

## 已知限制

- 没有构建沙箱：鸿蒙不允许应用创建 namespace。因此输出路径已经存在时
  （`nix build --rebuild`），Nix 先构建到临时路径，再在文件里把路径改写回来。
  包含自身 store 路径的文件可能因此布局不同，`nix build --rebuild` 会把这个包
  报成结果不确定。
- `nix-store --optimise` 几乎省不了空间：鸿蒙只允许给符号链接建硬链接，不允许
  给文件建，所以只有符号链接会被去重。
- 主线程栈固定为 8 MiB，所以 Nix 表达式里极深的递归会直接崩溃，而不是报
  `max-call-depth`。
- 系统每次开机大约只允许启动 30 万次程序，长时间的构建需要中途重启。
- 指向 GitHub 分支的 flake 引用（包括 `nixpkgs` 和 `home-manager`）要通过
  GitHub API 解析，不带 token 时每个 IP 每小时只能请求 60 次。多人共用出口
  IP 时，在 `~/.config/nix/nix.conf` 里加上 `access-tokens = github.com=<token>`。
- 用 `dlopen` 加载的库不能使用另一个以 `RTLD_GLOBAL` 加载的库的符号。依赖
  这一点的插件机制需要修改，zsh 的模块就是这样处理的。
- C 库的 `tmpfile()` 总是失败：它把文件建在应用不能写入的 `/tmp`，而且不看
  `TMPDIR`。用到它的程序需要修改，fontforge 就是这样处理的。
- 进程调用某些较新的系统调用（如 `openat2`、`clone3`、`close_range`）时，系
  统会直接杀掉它，而不是返回 `ENOSYS`。先尝试这些调用、失败再回退的程序需要
  修改，uv 和 D-Bus 就是这样处理的。调用 `setreuid` 或 `setregid` 的进程也会被
  杀掉，Python 的 `subprocess` 处理 `user`、`group` 参数时就会调用它们。
- Python 的 `pathlib.Path.copy()` 会失败：系统拒绝 `FICLONE` 请求时返回的错误
  不在 Python 预期之内。`shutil.copy()` 正常。
- 程序或库链接后再 strip 会丢掉签名，鸿蒙随后拒绝运行或加载它。
  scikit-build-core 默认会 strip，所以 pip 用它构建包时，请设置
  `SKBUILD_INSTALL_STRIP=false`。
- PyPI 上没有鸿蒙的 wheel。pip 和 uv 安装纯 Python 的 wheel，带本地代码的包
  从源码构建，这需要 C 编译器，例如在 `nix shell nixpkgs#clang` 里。
- 用了较新 `chrono` 的 Rust 程序（经由 `iana-time-zone` 0.1.63 及以上）链接时报
  `unable to find library -ltime_service_ndk`：这个 crate 在鸿蒙上向系统查询
  时区，用到的库在 `/system/lib64/ndk`，链接器不会去那里找。构建时设置
  `RUSTFLAGS="-L native=/system/lib64/ndk"` 即可。Nixpkgs 里需要它的包，例如
  ruff、just 和 nushell，暂时还不能构建。
- 主目录在 hmdfs 上：所有文件都显示为属于另一个用户，权限位由文件系统自己
  决定，也不能放 Unix socket。检查自身文件属主或权限的程序需要修改，Git、
  OpenSSH、GnuPG、pass、Vim 和 Neovim 就是这样处理的。Nixpkgs 的 sshd 需要
  `StrictModes no` 才会接受 `~/.ssh/authorized_keys`；在主目录里以
  `umask 077` 创建的目录，连创建它的程序自己也进不去。
- C 库只接受字符集写作 `UTF-8` 的 locale：`LANG=en_US.UTF-8` 可以，
  `en_US.utf8` 和 `C.utf8` 不行。
- 应用不能使用 `ptrace` 和 FUSE，所以没有 strace 和 gdb，`rclone mount` 之类
  的命令也用不了。
- 鸿蒙上还没有 GHC，所以 Haskell 写的程序（ShellCheck、pandoc、nixfmt）以及
  依赖它们的包都还不可用。

## 许可证

各仓库沿用上游的许可证：Nixpkgs 和 Home Manager 是 MIT，Nix 是 LGPL-2.1。
