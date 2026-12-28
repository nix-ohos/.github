# nix-ohos

English | [简体中文](https://github.com/nix-ohos/.github/blob/main/profile/README.zh-CN.md)

The [Nix](https://nixos.org) package manager on HarmonyOS PC, with a Nixpkgs
that targets HarmonyOS natively. This is not NixOS: Nix runs as a single-user
installation inside the HiShell terminal app, evaluates and builds on the
device, and fetches prebuilt packages from a binary cache. It is early work
with rough edges, but the core of Nix works: flakes, `nix shell` and
`nix run`, building from source, and substitution from the cache.

To Nixpkgs, HarmonyOS is its own platform here, `aarch64-ohos` (target
`aarch64-unknown-linux-ohos`, OHOS libc, LLVM), with a stdenv bootstrapped on
a real device. Linux binaries from cache.nixos.org do not run on it, so
packages come from this project's cache, https://cache.ohnix.fyi, or are built
on the device.

This is an unofficial project, not affiliated with NixOS or Huawei. Almost
all of the work was done by an AI agent ([Claude](https://www.anthropic.com/claude))
running the automation end to end; the maintainer uses the result and does
not review the code.

## Repositories

- [nixpkgs](https://github.com/nix-ohos/nixpkgs), branch `ohos-26.11`: the
  `aarch64-ohos` platform, the native stdenv and bootstrap tools, and package
  fixes.
- [nix](https://github.com/nix-ohos/nix), branch `ohos-2.35`: Nix with
  HarmonyOS fixes, and the installer.
- [home-manager](https://github.com/nix-ohos/home-manager), branch
  `ohos-26.11`: `targets.ohos`, the session defaults HarmonyOS needs.

It has only been tested on a Huawei MateBook (HAD-W32) with HarmonyOS API 26.

## Installation

Run in HiShell, using the file from the
[latest release](https://github.com/nix-ohos/nix/releases):

```sh
curl -LO https://github.com/nix-ohos/nix/releases/download/2.35.7-ohos.6/nix-2.35.7-aarch64-ohos.tar.gz
tar xzf nix-2.35.7-aarch64-ohos.tar.gz
sh nix-2.35.7-aarch64-ohos/install
```

Then open a new HiShell tab. Nix lives in HiShell's private storage,
`/data/storage/el2/base/files/nix`; clearing HiShell's data removes it.

To upgrade, run the installer of a newer release the same way; installed
packages are kept. `nix upgrade-nix` works too, unless the profile is managed
by `nix profile`.

## Usage

The installer points `nixpkgs` and `home-manager` in the flake registry at
the forks, so the usual commands work:

```sh
nix run nixpkgs#hello
nix shell nixpkgs#ripgrep
nix profile add nixpkgs#jq
```

It also subscribes you to a `nixpkgs` channel, a tarball of the Nixpkgs fork's
branch, so commands without flakes work too: `nix-shell -p hello`,
`nix-env -iA nixpkgs.hello`, `import <nixpkgs>`. Pass `--no-channel-add` to the
installer to skip it.

In your own flakes, use `github:nix-ohos/nixpkgs/ohos-26.11` as the Nixpkgs
input and `aarch64-ohos` as the system. The templates of `nix flake init` use
upstream Nixpkgs, so change both there.

Besides Nix and the standard environment, the cache has common command-line
tools, among them Git, delta, gitui, GnuPG, OpenSSH, mosh, curl, xh, rsync,
ripgrep, fd, fzf, jq, bat, eza, tmux, Zellij, Zsh, fish, Vim, Neovim, Helix,
Emacs (`emacs-nox`), Starship, uv, gopls and the Nix tools alejandra, statix,
deadnix and nvd, and
the compilers and interpreters for C and C++ (Clang), Rust, Go, Python, Perl,
Ruby, Lua and Node.js (with npm), and Python packages such as NumPy, pandas,
pydantic, Black and pipx, as well as Graphviz and memcached.
Packages that are not in the cache yet are built on the device.

## Home Manager

Follow the standalone setup of the
[Home Manager manual](https://nix-community.github.io/home-manager/):

```sh
nix run home-manager -- init --switch
```

On HarmonyOS, `init` writes a flake that uses the two forks, and
`targets.ohos` is enabled by default. Among other things, it makes the shells
that Home Manager configures load Nix, as the lines the installer adds to
`.zshrc`, `.bashrc` and `.profile` do.

## Caveats

- There is no build sandbox: HarmonyOS does not let apps create namespaces.
  Without one, Nix builds an output that already exists (`nix build --rebuild`)
  into a temporary path and then rewrites that path in the files. A file that
  contains its own store path can come out laid out differently, and
  `nix build --rebuild` then reports the package as not deterministic.
- `nix-store --optimise` saves little: HarmonyOS allows hard links to symbolic
  links but not to files, so only symbolic links are deduplicated.
- The main thread's stack is fixed at 8 MiB, so very deep recursion in Nix
  expressions crashes instead of reporting `max-call-depth`.
- The system allows only about 300,000 program starts per boot. Long builds
  need a reboot partway through.
- Flake references to GitHub branches, `nixpkgs` and `home-manager` included,
  are resolved through the GitHub API, which allows 60 requests per hour per IP
  address without a token. Behind a shared IP address, add
  `access-tokens = github.com=<token>` to `~/.config/nix/nix.conf`.
- A library loaded with `dlopen` cannot use the symbols of another library
  loaded with `RTLD_GLOBAL`. Plugin systems that rely on that need changes, as
  zsh's modules did.
- The C library's `tmpfile()` always fails: it creates the file in `/tmp`,
  which apps may not write to, and ignores `TMPDIR`. Programs that use it need
  changes, as fontforge did.
- The system kills a process that makes certain newer system calls, such as
  `openat2`, `clone3` and `close_range`, instead of returning `ENOSYS`, so
  programs that try them and fall back need changes, as uv and D-Bus did. It
  also kills processes that call `setreuid` or `setregid`, which Python's
  `subprocess` uses for its `user` and `group` arguments.
- Python's `pathlib.Path.copy()` fails: the system rejects the `FICLONE`
  request with an error that Python does not expect. `shutil.copy()` works.
- Stripping a program or library after it is linked removes its signature,
  and HarmonyOS then refuses to run or load it. scikit-build-core strips by
  default, so when pip builds a package with it, set
  `SKBUILD_INSTALL_STRIP=false`.
- PyPI has no wheels for HarmonyOS. pip and uv install pure Python wheels and
  build packages with native code from source, which needs a C compiler, for
  example in `nix shell nixpkgs#clang`.
- Rust programs that use a recent `chrono` (through `iana-time-zone` 0.1.63 or
  later) fail to link with `unable to find library -ltime_service_ndk`: on
  HarmonyOS that crate asks the system for the time zone, through a library
  the linker does not look for in `/system/lib64/ndk`. Build them with
  `RUSTFLAGS="-L native=/system/lib64/ndk"`. Packages in Nixpkgs that need it,
  such as ruff, just and nushell, do not build yet.
- The home directory is on hmdfs, which shows every file as owned by another
  user, sets the modes itself and cannot hold Unix sockets. Programs that check
  the owner or mode of their files need changes, as Git, OpenSSH, GnuPG, pass,
  Vim and Neovim did. The sshd of Nixpkgs needs `StrictModes no` to accept
  `~/.ssh/authorized_keys`, and a directory created there under `umask 077`
  cannot be entered, even by the program that created it.
- The C library accepts a locale only with the codeset spelled `UTF-8`:
  `LANG=en_US.UTF-8` works, `en_US.utf8` and `C.utf8` do not.
- Apps may not use `ptrace` or FUSE, so there is no strace or gdb, and
  `rclone mount` and similar commands do not work.
- There is no GHC for HarmonyOS yet, so programs written in Haskell
  (ShellCheck, pandoc, nixfmt) and packages that need them are not available.

## License

Each repository keeps its upstream license: Nixpkgs and Home Manager are MIT,
Nix is LGPL-2.1.
