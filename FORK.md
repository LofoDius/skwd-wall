# Picker changes on top of v1.0.1

- Start with `SKWD_WALL_SHUFFLE=1 skwd-wall-v2`. With a picker already open use `skwd-helm ui sort shuffle` for a new order. The current wallpaper of the picker output comes first if it passes the filters.
- To separate preset lists, set `pickerPresetPrimary` at the root of `config.json` to your primary connector name (for example `DP-2`). The original list stays on that connector. Other connectors start empty and save to `pickerPresetBanks`. Inspect `skwd-helm ui state` → `layout_presets`. Fractional viewport differences below one logical pixel no longer block layout saves.
- H.264 previews prefer NVIDIA hardware decoding via CUDA when available to avoid grey Vulkan Video frames. This does not transcode the source media.
- Optional companion patch: from the **skwd-deck** directory in the 1.0.1 suite, run `git apply --check /path/to/patches/scene-canvas-1.0.1.patch`, then `git apply` with the same path. Rebuild `skwd-wall-scan` and rescan to use scene canvas dimensions rather than thumbnail orientation. The picker build alone does not apply this patch.

The desktop shortcut and monitor-based `skwd-helm ui orient tall` / `wide` commands are external to this repository.
