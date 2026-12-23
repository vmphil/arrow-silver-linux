# Changelog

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
