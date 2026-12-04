# Shake-to-Find Cursor (macOS-style) in Hyprland

- **Date:** 2026-12-04
- **Branch:** `feature/shake-to-grow-cursor`
- **Type:** `feature`

---

## 1. Issue / Requirement
Bring the macOS "Shake mouse pointer to locate" behavior to Omarchy/Hyprland so that rapidly shaking the mouse temporarily enlarges the cursor for easy visibility.

## 2. Root Cause
Hyprland does not include a native built-in shake-to-find cursor feature; it requires the third-party `hypr-dynamic-cursors` plugin. Additionally, `hyprpm` failed non-interactively on `sudo` and `hypr-dynamic-cursors` `main` targets a newer Hyprland API than `0.56.2`.

## 3. Applied Solution
1. Installed `hyprpm` from official Arch repos (`pkexec pacman -S --noconfirm --needed hyprpm`).
2. Cloned `https://github.com/VirtCode/hypr-dynamic-cursors` (branch `v0.56.2` matching Hyprland `0.56.2`) into `~/.local/share/hypr-dynamic-cursors` and built `out/dynamic-cursors.so` with `make`.
3. Created `~/.config/hypr/dynamic-cursors.lua` loading the plugin via `hl.plugin.load(...)` with `mode = "none"`, `shake.enabled = true` (`threshold = 6.0`, `base = 3.5`, `limit = 5.0`, `timeout = 1500`), and `hyprcursor` high-res scaling enabled, and required it in `~/.config/hypr/hyprland.lua`.
4. Added `~/.config/omarchy/hooks/post-update.d/rebuild-dynamic-cursors.hook` so `omarchy update` automatically rebuilds the plugin against new Hyprland versions and reloads Hyprland.

## 4. Modified Files
- `/home/dagudelo/.config/hypr/dynamic-cursors.lua`
- `/home/dagudelo/.config/hypr/hyprland.lua`
- `/home/dagudelo/.config/omarchy/hooks/post-update.d/rebuild-dynamic-cursors.hook`

## 5. Validation
- Ran `hyprctl reload` (`ok`) and `hyprctl configerrors` (clean, no errors).
- Verified `hyprctl plugin list` shows `Plugin dynamic-cursors by Virt` (`Version: 0.1`) loaded, with `plugin:dynamic-cursors:shake:enabled` = `true` and `plugin:dynamic-cursors:mode` = `none`.
