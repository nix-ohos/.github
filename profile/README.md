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
curl -LO https://github.com/nix-ohos/nix/releases/download/2.35.7-ohos.1/nix-2.35.7-aarch64-ohos.tar.gz
tar xzf nix-2.35.7-aarch64-ohos.tar.gz
sh nix-2.35.7-aarch64-ohos/install
```

Then open a new HiShell tab. Nix lives in HiShell's private storage,
`/data/storage/el2/base/files/nix`; clearing HiShell's data removes it.

## Usage

Use the Nixpkgs fork wherever you would use Nixpkgs:

```sh
nix run github:nix-ohos/nixpkgs/ohos-26.11#hello
nix shell github:nix-ohos/nixpkgs/ohos-26.11#ripgrep
```

Packages that are not in the cache yet are built on the device.

## Caveats

- There is no build sandbox: HarmonyOS does not let apps create namespaces.
- `nix-store --optimise` does nothing, since hard links are not allowed.
- The main thread's stack is fixed at 8 MiB, so very deep recursion in Nix
  expressions crashes instead of reporting `max-call-depth`.
- The system allows only about 300,000 program starts per boot. Long builds
  need a reboot partway through.
- Fetching `github:` flakes currently fails because Nix's Git cache in the home
  directory looks owned by another user. Until the next release, run
  `export XDG_CACHE_HOME=/data/storage/el2/base/files/cache` first.

## License

Each repository keeps its upstream license: Nixpkgs and Home Manager are MIT,
Nix is LGPL-2.1.
