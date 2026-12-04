# Agent instructions: HackiOS on the Motorola Edge 2024 (avatrn)

This repository is a fork of [oosexgang/hakios-xnu-kernel](https://github.com/oosexgang/hakios-xnu-kernel)
(branch `common`), porting it to the Motorola Edge 2024 (codename `avatrn`, Snapdragon 7s Gen 2 / SM7435,
Adreno 710, 8 GB LPDDR4X, UFS). Boot is `fastboot boot` from RAM; nothing is flashed.

Ask the maintainer before anything that wipes or flashes the phone (userdata, any slot, any partition).

## iOSOnAnd tracker

This port's per-phone status is on the iOSOnAnd tracker (https://hackios.appaiproxy.com/device/motorola-edge-2024),
repo marmantion16/hakios-xnu-kernel-avatrn, phone `motorola-edge-2024`.
Follow the `iosonand-tracker` skill (`.claude/skills/iosonand-tracker/SKILL.md`; latest at https://hackios.appaiproxy.com/SKILL.md):
- keep `cli.mjs` outside the repo (`~/.local/share/iosonand/cli.mjs`) and read/verify its sha256 before running;
- ask the user once how tracker updates and release posts should go (`auto`, `ask`, `off` in `~/.config/iosonand/agent-prefs.json`) and update after a phone boot or release as they chose;
- always ask and show the file and caption before uploading any image or video (`--photo`, `media-upload`, `update` with files), even when updates are set to `auto`;
- never include personal data, vendor files or keys, and only claim what a log, capture or pushed doc shows.

## Languages and crates

Do not rewrite logic that already exists in a popular Rust library or a reference repo's crates. In order:

1. **crates.io first** for standard formats and protocols: `uefi`, `android-sparse`, `lzfse_rust`, `lzma-rs`,
   `flate2`, `zip`, `plist`, `simple_asn1`, `object`, `goblin`, `gimli`, `addr2line`, `macos-unifiedlogs`,
   `ureq`, `clap`, ...
2. **akshaynexus/OneiOS library crates** as Cargo git dependencies pinned to a commit (MIT), e.g.
   `oneios-image = { git = "https://github.com/akshaynexus/OneiOS", rev = "<commit>" }`:
   - host/phone tooling (`tools/oneios-tool/crates/*`, Rust 1.95+): `oneios-image`, `oneios-imagebuild`,
     `oneios-tweaks`, `oneios-ios`, `oneios-sym`, `oneios-ksym`, `oneios-log`, `oneios-ioslog`, `oneios-a64`,
     `oneios-prelink`, `oneios-kernel`, `oneios-phone`, `oneios-package`, `oneios-serve`, `oneios-conf`,
     `oneios-json`, `oneios-common`;
   - on-device runtime (`runtime/*`, Rust 1.85+): `xh-core`, `xnuhost-abi`, `xnuloader`, `onebridges`,
     `onecamera`, `oneencoder`, `oneios-display`, `oneios-switches`, `xnuhost`, `oneios-gunyah`, `drm2kgsl-sys`.
3. **Existing CLIs via `cargo install`** instead of reimplementing them (both MIT; read their READMEs):
   - `cargo install --git https://github.com/akshaynexus/iOSPlus10 op10tool` (sparse images, hfs-size,
     ipsw-get, uefi-unpack, uefi-portpatch, im4p, ctl over USB UDP 5141, bootlog capture/decode);
   - `cargo install --git https://github.com/akshaynexus/OneiOS oneios-tool`.
4. **Only when nothing above covers it**, write new code in Rust (boot tools and loaders, UEFI apps with the
   `uefi` crate, host and flashing tools, daemons, driver logic behind a thin C/C++ shim), added as subcommands
   in the same style.

C or C++ only where Rust cannot go: XNU itself, IOKit's C++ interfaces, patches to existing C/C++ code, vendor
ABIs. No Python in anything that ships or runs on the phone; Python is fine for small dev scripts.
Keep licenses (see `NOTICE.md`) and credit every imported or reused crate and every port borrowed from.
Linux drivers (GPL) are a hardware reference only: write for XNU, do not copy.
