# Limine Single Omarchy Entry and 10s Auto-Boot with Post-Hook

- **Date:** 2026-11-28
- **Branch:** `fix/limine-single-entry-10s-autoboot`
- **Type:** `fix`

---

## 1. Issue / Requirement
On Microsoft Surface startup, Limine displayed two Linux entries (`linux-surface` and `linux-surface-fallback`) under `/Omarchy` and did not auto-boot into Omarchy. The user wanted a single top-level Omarchy entry, keeping the fallback option inside the lower `System Recovery Tools` submenu, and automatic boot into Omarchy after a 10-second timeout.

## 2. Root Cause
During a kernel/initramfs update, `limine-entry-tool` matched `comment: machine-id=a2c6df15b500466393a613b2b424f0ef` inside `/Omarchy` and injected `//linux-surface` and `//linux-surface-fallback` sub-entries beneath it. In Limine v12, sub-entries turn `/Omarchy` into a directory, which causes `default_entry: 1` to disable autoboot; the regenerated initramfs images also left stale BLAKE2 hashes in manual entries.

## 3. Applied Solution
1. Created an idempotent `limine-entry-tool` post-hook at `/etc/boot/hooks/post.d/85-omarchy-surface-clean-limine` (runs before `90-limine-enroll-config`) that computes fresh `b2sum` hashes for `vmlinuz`, `initramfs`, and `initramfs-fallback` and writes a clean `/boot/limine.conf`.
2. Configured `timeout: 10`, `default_entry: 1`, and removed `quiet: yes` so the menu and 10-second countdown are visible before booting `/Omarchy` directly.
3. Kept `/Omarchy` as a direct bootable entry (single Linux option at top), `/Windows 11` as entry 2, and `/System Recovery Tools` (collapsed at bottom) containing `Omarchy (Fallback Kernel)`, `Linux Rescue Shell (Maintenance Mode)`, and `Initramfs Emergency Shell (Early RAM Debug)`.
4. Installed and executed the hook:
   ```bash
   sudo install -m 0755 85-omarchy-surface-clean-limine /etc/boot/hooks/post.d/85-omarchy-surface-clean-limine && sudo /etc/boot/hooks/post.d/85-omarchy-surface-clean-limine
   ```

## 4. Modified Files
- `/etc/boot/hooks/post.d/85-omarchy-surface-clean-limine`
- `/boot/limine.conf`
- `/home/dagudelo/Code/omarchy-setup/docs/resolutions/2026-11-28-limine-single-entry-10s-autoboot.md`

## 5. Validation
- Verified `/etc/boot/hooks/post.d/85-omarchy-surface-clean-limine` exists with executable permissions (`0755`).
- Verified `/boot/limine.conf` contains `timeout: 10`, `default_entry: 1`, a single direct `/Omarchy` entry with matching BLAKE2 hashes, `/Windows 11`, and `/System Recovery Tools` with fallback/rescue entries.
- User confirmed on Surface boot that the issue is resolved ("tema solucionaodo").
