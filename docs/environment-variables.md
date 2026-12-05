# CLI Commands & Environment Variables Reference

---

## 1. CLI Subcommands (`cnf.exe`)

| Command | Description |
|---|---|
| `cnf.exe run "<game_exe>" --execute [--console series-x\|series-s] [--stream-budget <MB>]` | Runs the title (normally invoked via `series-s.cmd` / `series-x.cmd`). |
| `cnf.exe nv-profile` | Shows the current NVIDIA driver shader heap (`0x001ABC0F`) setting for `cnf.exe` (no Admin needed). |
| `cnf.exe nv-profile --mb 2048` *(or `1024`)* | Creates/updates the `"CNF (shader heap)"` NVIDIA driver profile (run from **Administrator** PowerShell/CMD). |
| `cnf.exe nv-profile --remove` | Removes the `"CNF (shader heap)"` NVIDIA profile (requires Administrator). |
| `cnf.exe zip-logs` | Bundles `logs/*.log`, `options.ini`, `controls.ini`, `crashes.log`, and `settings.ini` into `CNF\logs\cnf-logs-<timestamp>.zip` with your Windows username stripped out. |
| `cnf.exe config` | Displays active `CNF_GAME_DIR`, `CNF_CACHE_DIR`, and `CNF_DATA_DIR` paths. |

---

## 2. Environment Variables (`CNF_*`)

Set these in `CNF\bin\launch.ps1` (or in your shell before running `cnf.exe run`):

### Input, Mouse & DualSense
| Variable | Values | Default | Description |
|---|---|---|---|
| `CNF_CONTROLS` | `auto`, `mnk`, `pad` | `auto` | `mnk` forces PC Mouse & Keyboard mode; `pad` disables Raw Input mouse capture; `auto` uses KB+M until a gamepad is used. |
| `CNF_MOUSE_SENS` | float (e.g. `1.0`, `1.5`) | `1.0` | Mouse look sensitivity multiplier (can also be set in `controls.ini`). |
| `CNF_MOUSE_INVERT_Y` | `0`, `1` | `0` | Inverts vertical mouse look when `1`. |
| `CNF_WHEEL_SCROLL_INVERT` | `0`, `1` | `0` | Inverts scroll-wheel weapon/radio cycling direction. |
| `CNF_VEHICLE_AUTO_CENTER` | `0`, `1` | `1` | Set `0` to disable camera auto-center nudge behavior. |
| `CNF_PROMPTS` | `auto`, `playstation`, `keys`, `xbox` | `auto` | In-game button icon style (`auto` = PlayStation symbols if DualSense/DS4 connected; `keys` = PC keyboard key caps). |
| `CNF_DS_TRIGGERS` | `0`, `1` | `0` (`1` in `launch.ps1`) | Enables DualSense adaptive triggers over USB & Bluetooth. |
| `CNF_DS_TRIGGER_RUMBLE` | `0`, `1` | `0` | Mirrors controller rumble onto DualSense triggers. |
| `CNF_DS_LIGHTBAR` | `RRGGBB` hex or `off` | blue | Custom DualSense LED lightbar color (e.g. `FF0080`) or `off`. |

### Display, HDR, Upscaling & Frame Generation
| Variable | Values | Default | Description |
|---|---|---|---|
| `CNF_DISPLAY_MODE` | `windowed`, `borderless`, `fullscreen` | `windowed` | Automatically enters Borderless or Exclusive Fullscreen at startup. |
| `CNF_DISPLAY_REFRESH` | `<Hz>` (`24..500`) | desktop | Target refresh rate when `CNF_DISPLAY_MODE=fullscreen`. |
| `CNF_DARK_TITLE` | `auto`, `1`, `0` | `auto` | Applies Windows 10/11 dark title bar (`auto` follows system theme). |
| `CNF_EXPOSURE` | `-2.0` .. `+2.0` | `0.0` | Live brightness offset in EV (also adjustable live in the `F10` menu). |
| `CNF_HDR` | `0`, `1` | `0` | Enables native HDR10 (`DXGI_COLOR_SPACE_RGB_FULL_G2084_NONE_P2020`) when Windows HDR is on. |
| `CNF_HDR_MAX_NITS` | `200..10000` | EDID | Overrides display peak luminance reported to the title in HDR10 mode. |
| `CNF_HDR_PAPER_WHITE` | `80..500` | `150` | SDR HUD / UI brightness in nits when `CNF_HDR=1`. |
| `CNF_MFG_UNLOCKER` | `0`, `1` | `0` | Loads `winmm.dll` from `mfg\` before D3D12/NGX init to unlock DLSS Frame Gen on RTX 30-series GPUs. |
| `CNF_MFG_UNLOCKER_DLL` | `<path>` | unset | Explicit path to MFGUnlocker `winmm.dll`. |

### Mods, AMD Workarounds, Performance & Diagnostics
| Variable | Values | Default | Description |
|---|---|---|---|
| `CNF_NO_MODS` | `0`, `1` | `0` | Skips loading `.dll`/`.asi` files from `mods\` when `1`. |
| `CNF_TRAINER` | `0`, `1` | `0` | Maps Z-ROX shared controller-hold page at `0x5A52_4F58_0000`. |
| `CNF_AMD_GLASS_PREPASS` | `0`, `1` | `0` | Keeps breakable-glass shader `cad3ecfdcdcf2a7d` on AMD GPUs when `1` (skipped by default on AMD to prevent `amdxc64` crash). |
| `CNF_LEAVE_OUT` | `<hash1>,<hash2>` | unset | Comma-separated 16-hex-char shader hashes whose pipelines should be skipped. |
| `CNF_PRELOAD_THREADS` | `low`, `medium`, `high`, `max`, `<1..32>` | `high` (75%) | Worker thread count for background shader/pipeline compilation. |
| `CNF_PIPELINE_WAIT_MS` | `<ms>` (e.g. `8`) | `0` (off) | Opt-in per-frame wait budget (ms) for non-lasting graphics pipelines to eliminate shader-compilation hitches while driving. |
| `CNF_LANGUAGE` | `auto`, `en`, `de`, `fr`, `pl`, `tr`, `zh-CN`, `zh-TW` | `auto` (OS UI) | UI/overlay/CLI language (also switchable live in the `F10` menu or via `--lang`). |
| `CNF_DSTORAGE_WORKERS` | `<1..64>` | logical cores | Worker thread count for DirectStorage decompression. |
| `CNF_DSTORAGE_STAGING_MB` | `<16..512>` | `32` | DirectStorage staging buffer size in MiB for fast NVMe drives. |
| `CNF_NO_ADVISOR` | `0`, `1` | `0` | Silences startup NVIDIA shader heap and XMP/EXPO RAM speed warnings. |
| `CNF_D3D12_DEBUG` | `0`, `1` | `0` | Enables the Windows D3D12 debug layer (requires Graphics Tools optional feature). |
