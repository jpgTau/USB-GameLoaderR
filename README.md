# USB GameLoaderR

A Wii homebrew loader based on [USB Loader GX](https://github.com/wiidev/usbloadergx), customized toward an Aurora-inspired game library.

> **Status: beta candidate — experimental.** The project now includes a horizontal cover strip, USB-local loader data paths, and a quiet automatic cover-download attempt. It still needs a successful full build and testing on real Wii hardware. Do not treat it as a stable release yet.

## Implemented in this beta candidate

- Starts in the upstream cover-carousel view, modified into a horizontal row of up to seven covers.
- Enlarges the center cover and reduces the size of neighboring covers.
- Keeps the existing upstream game selection and launch flow.
- Attempts to download missing 3D covers once when automatic networking is enabled and the network is available.
- Rebuilds default configuration, cover, theme and cache paths after detecting the USB launch location.
- Packages the loader and a wbfs destination folder for a single-USB layout.

## Single-USB layout

The package is structured to be copied to one supported USB device:

```text
USB:/
├── apps/
│   └── usbloader_gx/
│       ├── boot.dol
│       ├── icon.png
│       ├── meta.xml
│       └── GameLoaderR.them
└── wbfs/
```

The wbfs directory in the package is only an empty destination folder. No game images are included. The USB device must have enough free capacity for the content stored on it. An 8 GB device will not normally hold ten full Wii games.

When launched from the USB app path, the loader's configuration, covers, theme and cache are intended to live beside the app. The Wii NAND is not used as game storage.

## Build and beta package

1. Open the repository's Actions tab.
2. Select Build USB GameLoaderR.
3. Choose Run workflow.
4. After a successful run, download USB-GameLoaderR-build.

The artifact is a homebrew app package, not a complete Wii setup and not a bundle of game files. A successful compile confirms source compatibility only; it does not prove that every USB device, cover download, or UI interaction works on a physical Wii.

## Known limitations

- The UI is a first horizontal-strip pass, not a pixel-perfect Aurora recreation.
- The selected-game information panel, animated transitions, and polished settings screens are not complete.
- Cover downloading depends on a working network connection and the availability of artwork for each game.
- The new horizontal layout and USB data-path changes require hardware testing.
- Game library scanning, supported backup formats, settings persistence, sorting, favorites and categories are inherited from USB Loader GX; behavior can vary with device and filesystem.

## Upstream and attribution

USB GameLoaderR is based on [USB Loader GX](https://github.com/wiidev/usbloadergx). The upstream source is included as a pinned Git submodule revision and modified during the build by the patches in patches/. Preserve upstream copyright and license notices when modifying or redistributing the project. This project is not affiliated with or endorsed by the upstream maintainers.
