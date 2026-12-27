# USB GameLoaderR

A Wii homebrew launcher project based on [USB Loader GX](https://github.com/wiidev/usbloadergx), with the long-term goal of an Aurora-inspired library interface.

> **Development status: early prototype.** The build now applies one GameLoaderR source change: fresh settings start in the upstream cover-carousel view. It also packages the initial blue/dark theme preset. This is not yet the finished Aurora-style interface or a fully tested Wii release. A successful build only confirms that the patched source compiles.

## Current scope

- Build the pinned upstream USB Loader GX `enhanced` source using the official devkitPro devkitPPC container.
- Apply a source patch that makes the existing cover carousel the first-run default.
- Package the initial `GameLoaderR.them` theme preset with the loader.
- Publish `boot.dol` (and `boot.elf` when produced) as workflow artifacts.
- Keep project changes separate from upstream until the custom interface and storage behavior are implemented and tested.

## Build

1. Open the **Actions** tab.
2. Select **Build USB GameLoaderR**.
3. Choose **Run workflow**.
4. When the run finishes, open it and download the artifact named `USB-GameLoaderR-build`.

The first run may take a while because it downloads the upstream source and compiles it.

## Storage design target

The intended target is a single USB flash drive. The Wii NAND is not suitable for storing full game images; it is limited system storage. The future loader should read supported game files from the connected USB drive and, where the upstream code allows it, keep its own configuration and artwork on that same drive. The drive must remain connected while using content stored on it.

## Planned work (not implemented yet)

- Replace the upstream curved carousel with the intended Aurora-inspired horizontal cover row and selected-game detail view.
- Wii Remote navigation and accessible focus states.
- Library scanning and sorting.
- USB-only configuration and artwork handling, subject to filesystem and upstream constraints.
- Safe handling of supported personal game backups and WBFS metadata.
- Real Wii hardware testing, including USB compatibility and recovery behavior.

## Upstream and attribution

USB GameLoaderR is based on the open-source [USB Loader GX](https://github.com/wiidev/usbloadergx) project. The build workflow currently checks out the upstream `enhanced` branch at build time. Review the upstream repository's license and notices before distributing modified binaries or source. This repository is not affiliated with or endorsed by the upstream maintainers.

## Contributing

Please keep changes small and document which features are implemented, which are experimental, and which still require testing on real Wii hardware.
