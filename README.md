# USB GameLoaderR

A Wii homebrew launcher project based on [USB Loader GX](https://github.com/wiidev/usbloadergx), with the long-term goal of an Aurora-inspired library interface.

> **Development status: bootstrap / build pipeline only.** This repository does not yet contain the GameLoaderR interface or a completed fork of USB Loader GX. The current workflow builds the upstream `enhanced` branch as a reproducible starting point and publishes its build output as a GitHub Actions artifact. A successful build is not evidence that the planned GameLoaderR features are implemented.

## Current scope

- Build the upstream USB Loader GX `enhanced` source using the official devkitPro devkitPPC container.
- Publish `boot.dol` (and `boot.elf` when produced) as workflow artifacts.
- Keep the project changes separate from upstream until the custom interface and storage behavior are implemented and tested.

## Build

1. Open the **Actions** tab.
2. Select **Build USB GameLoaderR**.
3. Choose **Run workflow**.
4. When the run finishes, open it and download the artifact named `USB-GameLoaderR-build`.

The first run may take a while because it downloads the upstream source and compiles it.

## Storage design target

The intended target is a single USB flash drive. The Wii NAND is not suitable for storing full game images; it is limited system storage. The future loader should read supported game files from the connected USB drive and, where the upstream code allows it, keep its own configuration and artwork on that same drive. The drive must remain connected while using content stored on it.

## Planned work (not implemented yet)

- Aurora-inspired horizontal cover carousel and selected-game detail view.
- Wii Remote navigation and accessible focus states.
- Library scanning and sorting.
- USB-only configuration and artwork handling, subject to filesystem and upstream constraints.
- Safe handling of supported personal game backups and WBFS metadata.
- Real Wii hardware testing, including USB compatibility and recovery behavior.

## Upstream and attribution

USB GameLoaderR is based on the open-source [USB Loader GX](https://github.com/wiidev/usbloadergx) project. The build workflow currently checks out the upstream `enhanced` branch at build time. Review the upstream repository's license and notices before distributing modified binaries or source. This repository is not affiliated with or endorsed by the upstream maintainers.

## Contributing

Please keep changes small and document which features are implemented, which are experimental, and which still require testing on real Wii hardware.
