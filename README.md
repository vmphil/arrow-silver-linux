# Arrow Silver Linux

A lightweight Debian forky distro with XFCE 4.20, in four editions: Base x64, Base ARM64, Gaming x64, and PineTab2 (PINE64 PineTab2, with reliable landscape orientation and touchscreen from boot console to desktop).

This repo holds the project website (`index.html`, served via GitHub Pages) and the signed APT update repository. Download the current images (version 1.1) from the [v2026.12.28 GitHub Release](https://github.com/vmphil/arrow-silver-linux/releases/tag/v2026.12.28):

| Edition | File | Size | SHA-256 |
|---|---|---|---|
| Base x64 (XFCE, BIOS + UEFI/Secure Boot) | [`arrow-silver-base-x64-2026-12-28.iso`](https://github.com/vmphil/arrow-silver-linux/releases/download/v2026.12.28/arrow-silver-base-x64-2026-12-28.iso) | 2,136,997,888 bytes | `815f593c99eb0a7b7ec1a04b5bf08faccc3132d04558cf4cecdbfad4afac02f4` |
| Base ARM64 | [`arrow-silver-base-arm64-2026-12-28.iso`](https://github.com/vmphil/arrow-silver-linux/releases/download/v2026.12.28/arrow-silver-base-arm64-2026-12-28.iso) | 1,320,318,976 bytes | `b518c58fc12bd3e5542e223781c8784425fa339aba98c89f4c399454a69940aa` |
| Gaming x64, part 1 of 2 | [`arrow-silver-gaming-x64-2026-12-28.iso.part01`](https://github.com/vmphil/arrow-silver-linux/releases/download/v2026.12.28/arrow-silver-gaming-x64-2026-12-28.iso.part01) | 1,610,612,736 bytes | `9e543936be2eead38e34877074f27951579a208ba15449bd8a597a8f5b6985ba` |
| Gaming x64, part 2 of 2 | [`arrow-silver-gaming-x64-2026-12-28.iso.part02`](https://github.com/vmphil/arrow-silver-linux/releases/download/v2026.12.28/arrow-silver-gaming-x64-2026-12-28.iso.part02) | 1,255,489,536 bytes | `55882c79d72aafa646a7116b2a327330681b175b9e478c9a4e68f35eb1168339` |
| PineTab2 (microSD/eMMC image) | [`arrow-silver-pinetab2-2026-12-28.img.xz`](https://github.com/vmphil/arrow-silver-linux/releases/download/v2026.12.28/arrow-silver-pinetab2-2026-12-28.img.xz) | 1,591,470,420 bytes | `d9e8606bf8ad363322d2608e941e6c00901fd0f150ae619b168aa6dbb73877a1` |

Checksums for every file: [`SHA256SUMS`](https://github.com/vmphil/arrow-silver-linux/releases/download/v2026.12.28/SHA256SUMS). Verify with `sha256sum -c SHA256SUMS --ignore-missing`.

Gaming x64 is split into two parts because of GitHub's 2 GiB file limit. Join them before writing to USB:

```bash
cat arrow-silver-gaming-x64-2026-12-28.iso.part01 arrow-silver-gaming-x64-2026-12-28.iso.part02 > arrow-silver-gaming-x64-2026-12-28.iso
```

Write an x64 or ARM64 ISO to a USB stick (replace `/dev/sdX`):

```bash
sudo dd if=arrow-silver-base-x64-2026-12-28.iso of=/dev/sdX bs=4M status=progress conv=fsync
```

Flash the PineTab2 image to microSD (replace `/dev/mmcblkX`):

```bash
xz -dc arrow-silver-pinetab2-2026-12-28.img.xz | sudo dd of=/dev/mmcblkX bs=64M status=progress conv=fsync
```

What's new: see the [release notes](https://github.com/vmphil/arrow-silver-linux/releases/download/v2026.12.28/RELEASE-NOTES.md) and [CHANGELOG.md](CHANGELOG.md).

PineTab2 default login: `ArrowSilver` / `live`. Credits: Debian, PINE64, inindev/uboot-rockchip, pine64-org/bes2600-firmware, the bes2600 driver project.
