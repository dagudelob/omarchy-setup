# Auto-prune old mise versions on omarchy update

- **Date:** 2026-11-29
- **Branch:** `feature/mise-auto-prune-hook`
- **Type:** `feature`

---

## 1. Issue / Requirement
The Linux root partition (`/`, 96 GB) reached 92% usage (8 GB free). Investigation showed `~/.local/share/mise` alone consumed **22 GB** due to dozens of outdated tool versions left behind across updates, plus user caches and 810 MB in Trash. Needed immediate cleanup and an automatic rule to prune old `mise` versions on every `omarchy update`.

## 2. Root Cause
`omarchy-update-mise` runs `MISE_MINIMUM_RELEASE_AGE=0 mise up` without running `mise prune`, so every update of `mise`-managed CLIs (`antigravity-cli`, `codex`, `claude`, `cursor-agent`, `opencode`, `node`, `amp`, `npm:cf`, etc.) kept all previous versions indefinitely on disk (99 installed versions total, 67 unused).

## 3. Applied Solution
1. Cleaned safe user caches (`google-chrome`, `BraveSoftware`, `zen`, `chromium`, `yay`, `mise`, `npm`, `pip`, `debuginfod_client`, `node-gyp`, `electron`, `thumbnails`) and emptied `~/.local/share/Trash`.
2. Created an executable Omarchy `post-update.d` hook (`prune-mise.hook`) that runs automatically during `omarchy update`:
   ```bash
   #!/bin/bash

   # Clean up old unused mise tool versions and download cache during `omarchy update`
   if command -v mise >/dev/null 2>&1; then
     echo -e "\e[32m\nPrune old mise tool versions\e[0m"
     mise prune --tools --yes || true
     mise cache clear || true
   fi
   ```
3. Executed the hook immediately to prune all 67 unused `mise` tool versions and clear the download cache.
4. Updated `~/.config/git/config` credential helpers for GitHub/Gist from the hardcoded old `gh@2.102.0` binary path to the stable shim `!/home/dagudelo/.local/share/mise/shims/gh auth git-credential` so future `mise prune` runs never break `git push`.

## 4. Modified Files
- `/home/dagudelo/.config/omarchy/hooks/post-update.d/prune-mise.hook`
- `/home/dagudelo/Code/omarchy-setup/config/omarchy/hooks/post-update.d/prune-mise.hook`
- `/home/dagudelo/.config/git/config`

## 5. Validation
- Ran `~/.config/omarchy/hooks/post-update.d/prune-mise.hook`: removed **67 unused tool versions** in 1.3s and cleared `mise` cache.
- Verified `mise ls --prunable` returns `0` and `~/.local/share/mise` dropped from **22 GB → 3.3 GB**.
- Verified `~/.local/share/Trash` dropped from **810 MB → 12 KB**.
- Verified `df -h /` improved from **8.0 GB free (92% used) → 33 GB free (64% used)**.
