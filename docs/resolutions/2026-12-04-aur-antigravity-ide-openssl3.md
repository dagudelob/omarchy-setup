# Fix AUR `antigravity-ide` 2.9.0-1 `openssl-3` dependency error during `omarchy update`

- **Date:** 2026-12-04
- **Branch:** `fix/aur-antigravity-ide-openssl3`
- **Type:** `fix`
- **Public Gist Report:** https://gist.github.com/dagudelob/9e1a9defe311f07d00594c3b44ee68c5

---

## 1. Issue / Requirement
Running `omarchy update` failed in the AUR upgrade phase (`yay`) when updating `antigravity-ide` from `2.8.0-1` to `2.9.0-1` with:
`-> No AUR package found for openssl-3 (required by: antigravity-ide)`
`-> could not find all required packages: openssl-3`

## 2. Root Cause
The AUR `PKGBUILD` for `antigravity-ide 2.9.0-1` listed `openssl-3` in `depends`, which does not exist in Arch Linux repositories or AUR (`core/openssl` `3.6.5-1` already provides OpenSSL 3).

## 3. Applied Solution
Cloned the AUR repository, replaced `openssl-3` with `openssl` in `PKGBUILD`, built the package locally with `makepkg`, and installed it:

```bash
git clone https://aur.archlinux.org/antigravity-ide.git /tmp/antigravity-ide-build
cd /tmp/antigravity-ide-build
sed -i 's/\bopenssl-3\b/openssl/' PKGBUILD
makepkg -sf --noconfirm
sudo pacman -U --noconfirm antigravity-ide-2.9.0-1-x86_64.pkg.tar.zst
```

## 4. Modified Files
- `/home/dagudelo/Code/omarchy-setup/docs/resolutions/2026-12-04-aur-antigravity-ide-openssl3.md`

## 5. Validation
- `pacman -Qi antigravity-ide` confirmed `antigravity-ide 2.9.0-1` installed with `Depends On: ... openssl ...`.
- `yay -Qua` returned no pending AUR errors.
