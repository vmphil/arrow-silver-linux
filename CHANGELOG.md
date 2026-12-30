# Changelog

## Update 1.1-5 (2026-12-29, delivered through the APT repository)

Published to the signed APT repository only (`https://vmphil.github.io/arrow-silver-linux/apt`). No new images were built or uploaded for this update. Installed Arrow Silver 1.1 systems get it with `sudo apt update && sudo apt upgrade`. Packages: `arrow-silver-common` (1.1-5, `all`), `arrow-silver-keyring` (1.1-5, `all`), and `arrow-silver-gaming-config` (1.1-5, `amd64`).

This update delivers the 2026-12-28 changes (kernel-level performance tweaks and Synaptic, described in the sections below) to systems that were installed earlier.

1. **Kernel-Level Performance Tweaks (`arrow-silver-common`, all architectures)**
   - `zram-tools` is a dependency, so compressed swap in RAM is installed on upgrade. `/etc/default/zramswap` belongs to `zram-tools`, so the package does not ship it. Instead, on configure, it appends `ALGO=zstd`, `PERCENT=50`, and `PRIORITY=100` only if that file has no uncommented settings yet, so existing user settings are kept. It then enables and restarts `zramswap.service`.
   - Ships `/etc/sysctl.d/99-arrow-silver-performance.conf`, `/etc/modules-load.d/arrow-silver-bbr.conf`, and `/etc/udev/rules.d/60-arrow-silver-ioschedulers.rules`, loads the BBR/fq modules, applies the sysctls, and applies the I/O scheduler rules to disks that are already present.
   - Ships `/etc/default/grub.d/90-arrow-silver-performance.cfg` (`preempt=full`). Because this package is `Architecture: all`, its postinst removes that drop-in again on non-amd64 systems (Base ARM64, PineTab2), matching the images. It runs `update-grub` only when `/boot/grub` and `update-grub` exist.
2. **Synaptic Package Manager (`arrow-silver-common`)**
   - `synaptic` is a dependency, so it is installed on upgrade.
3. **Gaming Tweaks (`arrow-silver-gaming-config`, Gaming x64)**
   - Ships `/etc/sysctl.d/99-arrow-silver-gaming-performance.conf` (`vm.max_map_count = 1048576`) and `/etc/default/grub.d/95-arrow-silver-gaming-performance.cfg` (`split_lock_detect=off`), then applies the sysctls and runs `update-grub` when available.
   - Ships `/etc/sway/config.d/60-arrow-silver-polkit-agent.conf`, which starts the MATE polkit agent and runs `xhost +si:localuser:root` in Sway, so `pkexec` apps such as Synaptic can show a password prompt and open under Sway. Adds `mate-polkit` and `x11-xserver-utils` (which provides `xhost`) as dependencies.
   - The drop-in applies at the next Sway login, or after `Super+Shift+C` (reload).
4. `arrow-silver-keyring` is bumped to 1.1-5 so all Arrow Silver packages share one version. Its contents are the same as 1.1-4.

The GRUB changes take effect on the next reboot.

## Kernel-Level Performance Tweaks (2026-12-28, included in the 2026-12-28 images)

Added to the build trees on 2026-12-28. These tweaks ship in all four images built on 2026-12-28 (Base x64, Base ARM64, PineTab2, and Gaming x64). Already-installed systems get them through APT update 1.1-5 (2026-12-29).

**All 4 active images (Base x64, Base ARM64, PineTab2, Gaming x64)**

1. **zram Compressed Swap In RAM**
   - `zram-tools` is now installed on Base x64, Base ARM64, and Gaming x64. PineTab2 already had it.
   - `/etc/default/zramswap` sets `ALGO=zstd`, `PERCENT=50`, `PRIORITY=100`, the same settings PineTab2 already used. PineTab2's own file is unchanged.
2. **Performance sysctl Settings** (`/etc/sysctl.d/99-arrow-silver-performance.conf`)
   - `vm.swappiness = 100`, `vm.page-cluster = 0`, and `vm.watermark_boost_factor = 0` make the system prefer the compressed zram swap.
   - `vm.dirty_background_ratio = 5` and `vm.dirty_ratio = 10` start disk writeback earlier, so big copies to USB drives, SD cards, or eMMC are less likely to stall the desktop.
   - `net.core.default_qdisc = fq` and `net.ipv4.tcp_congestion_control = bbr` switch TCP to BBR with fq queueing.
   - `/etc/modules-load.d/arrow-silver-bbr.conf` loads the `tcp_bbr` and `sch_fq` modules (both are modules in Debian's 7.2 kernel) before the sysctl settings are applied.
   - No keys overlap with `/etc/sysctl.d/99-arrow-silver-hardening.conf`.
3. **I/O Schedulers By Storage Type** (`/etc/udev/rules.d/60-arrow-silver-ioschedulers.rules`)
   - NVMe: `none`. Non-rotational SATA/USB/virtio SSDs: `mq-deadline`. Rotating hard disks, SD cards, and eMMC: `bfq`.
   - Only whole disks are matched (`ENV{DEVTYPE}=="disk"`), so partitions are never touched.
4. **Full Kernel Preemption** (`/etc/default/grub.d/90-arrow-silver-performance.cfg`, Base x64 and Gaming x64)
   - Adds `preempt=full` to the GRUB kernel command line on installed systems, for snappier desktop, audio, and frame pacing.
   - Not added on Base ARM64 or PineTab2: Debian's arm64 kernel 7.2.8 is built without `CONFIG_PREEMPT_DYNAMIC`, so `preempt=full` would do nothing there.
   - The live ISO/USB boot menus are unchanged; this applies to installed systems.

**Gaming x64 only**

5. **Higher Memory-Mapping Limit** (`/etc/sysctl.d/99-arrow-silver-gaming-performance.conf`): `vm.max_map_count = 1048576`, for Proton/Wine games (matches SteamOS/Fedora). Debian forky's systemd already sets this value in `/usr/lib/sysctl.d/50-default.conf`, so this keeps it explicit.
6. **Split-Lock Throttling Off** (`/etc/default/grub.d/95-arrow-silver-gaming-performance.cfg`): adds `split_lock_detect=off` so older Windows games under Proton are not slowed down by split-lock detection. It is appended after the EAC flags from `eac.cfg`, which are unchanged.

Not changed: no custom kernel (Liquorix/XanMod) and no `mitigations=off`.

APT repository: these tweaks are delivered to already-installed systems by APT update 1.1-5 (2026-12-29), through `arrow-silver-common` and `arrow-silver-gaming-config`.

## Synaptic Package Manager (2026-12-28, included in the 2026-12-28 images)

Added to the build trees on 2026-12-28, together with the kernel-level performance tweaks above. Synaptic ships in all four images built on 2026-12-28 (Base x64, Base ARM64, PineTab2, and Gaming x64). Already-installed systems get it through APT update 1.1-5 (2026-12-29).

1. **Synaptic Package Manager (`synaptic`, All 4 Active Images)**
   - Added `synaptic` (Debian forky 0.92) to Base x64, Base ARM64, PineTab2, and Gaming x64. It is a graphical package manager for installing, removing, and upgrading software, alongside GNOME Software.
   - The menu entry "Synaptic Package Manager" runs `synaptic-pkexec`, which asks for the administrator password through polkit. `pkexec` and `polkitd` are already installed on all four images, and XFCE starts its polkit agent (`xfce-polkit`).
   - PineTab2 gets it from its own package list in `build-pinetab2-image.sh`, and also from Base ARM64 if that image is rebuilt first.
2. **Password Prompts In The Sway Session (Gaming x64)**
   - Sway had no polkit authentication agent: `xfce-polkit` only starts in XFCE, and the MATE agent autostart is hidden. So apps that ask for a password through `pkexec` (Synaptic, GParted, "Install System") could not show a prompt in Sway.
   - Added `/etc/sway/config.d/60-arrow-silver-polkit-agent.conf`, which starts the MATE polkit agent in Sway. The Arrow Silver Sway config includes `/etc/sway/config.d/*`, so new and existing users get it.
   - The Sway polkit agent drop-in also runs `xhost +si:localuser:root`, so Synaptic and other root graphical apps started through `pkexec` can open under Sway/XWayland.

APT repository: `synaptic` is delivered to already-installed systems by APT update 1.1-5 (2026-12-29), as a dependency of `arrow-silver-common`. The Sway polkit agent drop-in is delivered by `arrow-silver-gaming-config` 1.1-5.

## Update 1.1-4 (2026-12-23, delivered through the APT repository)

Published to the signed APT repository only (`https://vmphil.github.io/arrow-silver-linux/apt`). No new images were uploaded for this update. Installed Arrow Silver 1.1 systems get it with `sudo apt update && sudo apt upgrade`. Packages: `arrow-silver-common` (1.1-4, `all`), `arrow-silver-keyring` (1.1-4, `all`), and `arrow-silver-gaming-config` (1.1-4, `amd64`).

1. **Fixed: Sway Lines Not Added To Existing Users (Gaming x64)**
   - 1.1-3 failed to edit existing Sway configs because of an ID mismatch. The helper scripts `/usr/lib/arrow-silver/sway-1.1-3-add` and `/usr/lib/arrow-silver/sway-close-keys-add` only ran when `/etc/os-release` said `ID=arrow-silver`, but Arrow Silver sets `ID=arrowsilver`, so they exited without changing anything. The new files were installed, but existing users' `~/.config/sway/config` did not get the startup shortcut sheet, the `Super+Shift+?` binding, or the VirtualBox helper line.
   - 1.1-4 fixes that: both scripts now accept `ID=arrowsilver` (and still accept `ID=arrow-silver`). `/usr/lib/os-release` is not changed.
   - On upgrade, `arrow-silver-gaming-config` 1.1-4 appends the missing lines to existing users' `~/.config/sway/config`: `exec /usr/local/bin/arrow-silver-vbox-client`, `exec /usr/lib/arrow-silver/sway-shortcuts`, and `bindsym --to-code $mod+Shift+slash exec /usr/lib/arrow-silver/sway-shortcuts`. Lines that are already there (for example added by hand) are not added again, and existing lines are not changed. A backup is saved as `config.bak-arrow-silver-1.1-3`. The changes work after the next Sway login, or after `Super+Shift+C` (reload).
2. `arrow-silver-common` and `arrow-silver-keyring` are bumped to 1.1-4 so all Arrow Silver packages share one version. Their contents are the same as 1.1-3.
3. The 1.1-3 changes stay: battery indicator on the top panel next to the systray, `wdisplays` for Sway display settings, the Sway shortcut sheet, and `Super+Shift+?`.

## Update 1.1-3 (2026-12-23, delivered through the APT repository)

Published to the signed APT repository only (`https://vmphil.github.io/arrow-silver-linux/apt`). No new images were built or uploaded for this update. Installed Arrow Silver 1.1 systems get it with `sudo apt update && sudo apt upgrade`. Packages: `arrow-silver-common` (1.1-3, `all`), `arrow-silver-keyring` (1.1-3, `all`), and `arrow-silver-gaming-config` (1.1-3, `amd64`).

1. **Battery Indicator Back On The Top Panel (All 4 Active Images)**
   - `power-manager-plugin` (`plugin-22`) is back on the top panel (`panel-1`), right after the notification area (systray), in `/etc/xdg/xfce4/panel/default.xml`, so fresh installs show it on the top tray again.
   - Already-installed systems: the XFCE login script `/usr/lib/arrow-silver/dock-battery-add` now moves a battery plugin that is on the bottom dock (`panel-2`) back to the top panel, right after the systray, through xfconf. It keeps the plugin's number and settings and the rest of the panel layout. If the layout has no battery plugin, it adds one next to the systray. A battery plugin already on the top panel, or on another panel, is left alone. It runs once per user (marker `~/.config/arrow-silver/battery-top-1.1-3.done`) and ignores the old 1.1-2 marker, so users who received the 1.1-2 dock placement still get moved. It takes effect at the next XFCE login.
2. **Sway Display Settings (Gaming x64)**
   - `arrow-silver-gaming-config` now depends on `wdisplays`, a display settings app for Wayland/Sway. The XFCE Display settings dialog only sees XWayland's short mode list under Sway (it stopped at 800x600), so it could not change Sway's resolution. `wdisplays` (in the app launcher) or `swaymsg output <name> mode <WxH>` can.
   - Sway now starts the VirtualBox session helpers (`/usr/local/bin/arrow-silver-vbox-client`: shared clipboard, drag and drop, and VM window auto-resize). Before, only XFCE started them. The helper does nothing outside VirtualBox.
   - No fixed resolution is forced.
3. **Sway Shortcut Sheet At Startup (Gaming x64)**
   - When Sway starts, `/usr/lib/arrow-silver/sway-shortcuts` opens `/usr/share/doc/arrow-silver-gaming-config/sway-shortcuts.txt` in a foot window (scroll with the arrow keys, close with `q`). The sheet lists the Sway window commands, including the Arrow Silver `Super+Q` and `Super+BackSpace` close keys, plus the display commands above.
4. **Super+Shift+? Opens The Shortcut Sheet (Gaming x64)**
   - Added `bindsym --to-code $mod+Shift+slash exec /usr/lib/arrow-silver/sway-shortcuts`. `--to-code` binds the physical `Shift+/` key, which types `?` on the US layout.
   - Existing users: the package appends the VirtualBox helper line, the startup sheet line, and the `Super+Shift+?` binding to `~/.config/sway/config` when they are missing (backup `config.bak-arrow-silver-1.1-3`). Existing lines are not changed. The new bindings work after the next Sway login, or after `Super+Shift+C` (reload).
5. The 1.1-2 behavior stays: Calamares cleanup on installed systems, backlight udev rule, Mesa video decode drivers, power manager packages, and the Sway `Super+Q` / `Super+BackSpace` close keys.


## Version 1.1 (2026-12-23)

- **Signed APT update repository** (`https://vmphil.github.io/arrow-silver-linux/apt`, `forky/main`, `amd64` + `arm64`): all four active images ship the public keyring (`/usr/share/keyrings/arrow-silver-archive-keyring.gpg`) and deb822 source (`/etc/apt/sources.list.d/arrow-silver.sources`). Packages: `arrow-silver-keyring` (1.1-2), `arrow-silver-common` (1.1-2), `arrow-silver-gaming-config` (1.1-2). The 1.1 images install these packages so later Arrow Silver updates arrive through `apt upgrade`.
- **Calamares cleanup** (Base x64, Base ARM64, Gaming x64): added `calamares` to `try_remove` in `/etc/calamares/modules/packages.conf` so "Install System" is removed after installation. For systems already installed, `arrow-silver-common` 1.1-2 removes the `calamares` package and leftover `calamares.desktop` / `arrow-silver-install.desktop` launchers on installed systems only (never in a live session, build chroot, or on a PineTab2 SD card).
- **Battery indicator & power management** (all 4 images): added `xfce4-power-manager`, `xfce4-power-manager-plugins`, and `power-manager-plugin` at the end of the bottom dock (`panel-2`) by default. For existing users, `arrow-silver-common` 1.1-2 adds the battery indicator to the end of their bottom dock once, at XFCE login, without resetting their panel layout.
- **Hardware video decode** (all 4 images): added `mesa-va-drivers` and `mesa-vdpau-drivers`.
- **Sway keybindings** (Gaming x64): added `Super+Q` and `Super+BackSpace` to close windows in `/etc/skel/.config/sway/config` (keeping `Super+Shift+Q`). For existing users, `arrow-silver-gaming-config` 1.1-2 appends whichever of those bindings is missing to `~/.config/sway/config` (backup `config.bak-arrow-silver-1.1`), without changing existing lines or keys the user already bound.
- **Backlight brightness permissions** (all 4 images): added `/etc/udev/rules.d/90-arrow-silver-backlight.rules` so `video` group users can adjust screen brightness (e.g., ThinkPad Fn+F8 / Fn+F9).
- Bumped `/etc/os-release` to `VERSION="1.1"` / `VERSION_ID="1.1"`.

## Version 1.0 (2026-12-21)

- First formally versioned release (`VERSION_ID="1.0"`) across all four active images: Base x64, Base ARM64, PineTab2 (Pine64), and Gaming x64 (Daily Driver images retired).
- Added `firmware-mediatek`, out-of-the-box libinput trackpad gestures, sysctl security hardening, and Btrfs + Snapper + bootable GRUB rollback snapshots (Base x64, Base ARM64, Gaming x64).
- Gaming x64: fixed Steam dock installer (Zenity 4 `--icon` shim) and added Heroic Games Launcher defaulting to GE-Proton.

## v2026.11.04 — PineTab2 image (2026-11-04)

- zram swap via zram-tools: zstd, 50% of RAM, priority 100 (`overlay/etc/default/zramswap`)
- power-profiles-daemon installed and enabled
- ModemManager and NetworkManager-wait-online masked (faster boot; USB cell modems won't work out of the box)
- Firefox ESR: WebRender forced on and hardware video decoding enabled (`overlay/etc/firefox-esr/arrow-silver-pinetab2.js`)
- Confirmed: bes2600 Wi-Fi powersave off (`wifi.powersave = 2`) and no SD swap partition
- XFCE compositing stays on

## v2026.10.23 — PineTab2 image (2026-10-23)

- First public PineTab2 release.
