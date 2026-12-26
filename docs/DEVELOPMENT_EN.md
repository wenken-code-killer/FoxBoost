# FoxBoost Development Guide

> Version: **v1.1.1** · Platform: Windows 10 / 11 (x64) · Language: Rust 2021
> 中文版：[DEVELOPMENT.md](DEVELOPMENT.md)

---

## 1. Project Positioning

FoxBoost is a **single-file, portable, reversible** Windows game launch optimizer (first target: NBA 2K27). Core principles:

1. **Official Windows interfaces only**: read-only file preloading, process priority, registry / services / scheduled tasks / Defender exclusions;
2. **No injection, no DLL loading, no game-file edits, no hooking, no anti-cheat interaction**;
3. **Lightweight**: ~3.06 MB exe, 1 fps idle repaint; the dashboard proves its own footprint live;
4. **Everything reversible**: system tweaks are backed up to `system_backup.json` before applying;
5. **Modern UX**: Chinese / English UI, light/dark theme following Windows, spring motion, update check.

### Repository split (two commits)

| Repository | Contents |
|---|---|
| **Open-source repo** `wenken-code-killer/FoxBoost` (this repo) | `README.md` / `README_EN.md` (bilingual reading docs with Mermaid flowcharts), `FoxBoost.exe` (build artifact), `docs/DEVELOPMENT*.md` (dev docs) |
| **Dev repo** (full source) | Entire project: `src/`, `assets/`, `Cargo.toml`, `Cargo.lock`, `build.rs`, `构建.bat`, plus docs. Ignore `target/`, runtime files (`config.json`, `games.json`, `system_backup.json`, `foxboost.log`, `guard.ps1`) and optionally `*.exe`. |

---

## 2. Source Layout

```text
FoxBoost/
├── Cargo.toml / Cargo.lock    v1.1.1; only eframe(glow) / egui / serde / serde_json / image(png)
├── build.rs                   optional windres step embedding assets/logo.ico
├── 构建.bat                    one-click release build
├── assets/
│   ├── logo_128.png           compiled in via include_bytes! (window icon + UI logo)
│   ├── logo.ico               exe resource icon
│   └── app.rc
└── src/
    ├── main.rs       43 lines   entry: ensure_dirs, viewport, embedded icon decode
    ├── app.rs      2847 lines   egui UI: 6 pages, dock bar, custom widgets, i18n, themes, update dialog
    ├── core.rs     1011 lines   engine: paths, config, discovery, preload, sys tweaks, guard, sampling
    ├── update.rs    417 lines   update check & auto-upgrade: WinHTTP + GitHub Releases + download, verify, swap
    ├── spring.rs    139 lines   damped spring physics (Motion / SpringMap)
    └── icons.rs     149 lines   16 embedded Lucide icon paths
```

Total ≈ **4,600 lines of Rust**. Runtime-generated next to the exe: `config.json`, `games.json`, `guard.ps1`, `foxboost.log`, `system_backup.json`; auto-update additionally creates `FoxBoost.new.exe` (temporary download) and `update.log`.

---

## 3. Architecture

```mermaid
flowchart TB
  subgraph UI["app.rs · egui UI"]
    A1["Sidebar: avatar + name only, 6 nav items, language switch, version badge"]
    A2["Header: page title + status pill + indeterminate progress bar"]
    A3["Fixed dock bar: page-level actions bound per tab"]
    A4["Pages: overview / games / system / custom / about / privacy"]
    A5["Custom-drawn widgets: buttons, switches, sliders, chips, tiles, skeleton, toast"]
  end
  subgraph CORE["core.rs · engine"]
    C1["Dynamic base_dir = folder of exe"]
    C2["Config / GameEntry load & save"]
    C3["discover_games · running_games · preload_game"]
    C4["apply_system_opt · rollback_system_opt · set_auto_run"]
    C5["system_status · perf_sample · system_dark · system_lang_zh"]
  end
  subgraph AUX["Helpers"]
    U["update.rs · check_update / download_update / install_and_restart"]
    S["spring.rs · Motion / SpringMap"]
    I["icons.rs · vector path drawing"]
  end
  OS["Official Windows APIs<br/>PowerShell · Toolhelp32 · User/GDI · advapi32 · winhttp"]
  UI -->|"channel: BgMsg"| CORE
  UI --> U
  UI --> S
  UI --> I
  CORE --> OS
  U --> OS
```

| Module | Responsibility |
|---|---|
| `main.rs` | `windows_subsystem` in release, 980×660 window (min 860×560), icon from embedded PNG |
| `app.rs` | All UI and state (`FoxApp`); background threads reply over `mpsc::channel<BgMsg>` and call `request_repaint` |
| `core.rs` | UI-free engine; PowerShell templates use `__BASE__` placeholder replaced by the exe folder at runtime |
| `update.rs` | Generic WinHTTP `get_stream`: calls the GitHub API for `tag_name` and `assets[0].browser_download_url`; streams the asset, verifies the exe, writes `update.log` and launches the hidden PowerShell swap-and-restart helper |
| `spring.rs` | Semi-implicit Euler spring with 0.008 s sub-steps; `any_active()` drives idle down-clocking |
| `icons.rs` | 24×24 stroke icons; `draw(painter, rect, kind, color, width)` |

---

## 4. Key Mechanics

### 4.1 Dynamic root & portability

All paths (`config.json`, `games.json`, `guard.ps1`, `foxboost.log`, `system_backup.json`) live in `base_dir()` = the folder containing the exe (`std::env::current_exe()`). `script()` replaces `__BASE__` in every PowerShell template, so the app runs from any folder (paths with spaces or CJK characters included). `ensure_dirs()` creates defaults and rewrites `guard.ps1` whenever `guard_script()` changes.

### 4.2 `Config` (`#[serde(default)]`, missing fields fall back to defaults)

| Field | Default | Meaning |
|---|---|---|
| `poll_sec` | 2 | Guard polling interval (1–6 s) |
| `exit_grace_sec` | 6 | Delay before restoring priorities after exit (2–20 s) |
| `game_priority` | High | Game process priority: High / AboveNormal / Normal |
| `background_priority` | BelowNormal | Background priority: BelowNormal / Idle / Normal |
| `background_targets` | chrome, msedge, BaiduNetdisk, Quark, OneDrive, Thunder | Throttled processes |
| `whitelist` | Steam, EasyAntiCheat_EOS, explorer, dwm, WeGame, SGuard64, ACE-Guard, TenProtect | Never throttled (editable; `guard.ps1` adds a hardcoded `never` list) |
| `preload` / `priority` / `background_throttle` | true | Runtime module switches |
| `disable_vbs` / `defender_exclusion` / `trim_startup` / `nahimic_manual` | true | System tweak switches |
| `auto_run` | false | Logon guard (scheduled task `FoxBoost-Guard`) |
| `accent` | 0 | Accent color index (0 orange, 1 purple, 2 blue, 3 green, 4 pink, 5 amber) |
| `lang` | first run: OS language (`zh` / `en`) | UI language |
| `theme` | `auto` | `auto` follows Windows; or `light` / `dark` |
| `hidden` | `[]` | Hidden + disabled runtime modules (`preload` / `priority` / `bg`) |

`shows(id)` / `on(id)` / `set_shows(id, show)` unify visibility vs. activation; `guard.ps1` applies the same `hidden` logic.

### 4.3 `GameEntry` (`games.json`)

`id`, `name`, `app_id`, `exe_name`, `process_names[]`, `preload[]` (relative to the game folder or `%ENV%` absolute), `defender_dirs[]`, `enabled`, `found_dir`, `installed`, `anti_cheat`. Built-in: NBA 2K27 (AppID `4356430`, preload `NBA2K27.exe` + `%LOCALAPPDATA%\2K Sports\NBA 2K27\pso.bin`).

### 4.4 Game discovery

Reads Steam registry keys (`HKCU` / `HKLM` `SteamPath`), merges common install roots, parses every library's `steamapps/libraryfolders.vdf` for `"path"` entries, reads `appmanifest_<app_id>.acf` for `installdir`, checks `<lib>/steamapps/common/<dir>/<exe>`, then falls back to `common/<name>`. Read-only; runs on a background thread at startup, on **Rescan**, and after adding a profile.

### 4.5 Read-only preload

PowerShell opens each preload file with `[IO.File]::Open($f,'Open','Read','ReadWrite')` (shared read), reads it with a 4 MB buffer, and prints `ok|name|GB` or `skip|name|0`. Parsed into `Vec<PreloadItem>`; the UI builds a localized toast (`Preloaded · NBA2K27.exe 0.98 GB + pso.bin 1.91 GB`) and the log records ASCII `preload NBA 2K27: ...`. `preload_total_bytes` only calls `fs::metadata` for the Before/After “Cold 2.9 GB → Preloaded 2.9 GB” row.

### 4.6 Running detection & self-proof dashboard

- `running_games`: `CreateToolhelp32Snapshot` + `Process32FirstW/NextW`, case-insensitive match against `process_names`; never spawns `tasklist`.
- Polling thread: every 1.2 s, sends `BgMsg::Running` and repaints only when the result changes.
- `perf_sample` (once per second on Overview): `GetSystemTimes` (CPU %), `GlobalMemoryStatusEx` (memory % / used / total), `GetProcessTimes` + `K32GetProcessMemoryInfo` (self CPU % / working set MB). Previous sample is kept in a `Mutex<Option<...>>` for delta math; nothing is stored to disk.

### 4.7 System tweaks & rollback

1. **Backup first** (elevated): current `RunItems`, `HVCI`, `VBS`, `Nahimic`, `DefPaths`, `DefProcs` → `system_backup.json`.
2. Apply selected steps:
   - VBS: `HVCI.Enabled = 0`, `DeviceGuard.EnableVirtualizationBasedSecurity = 0`;
   - Defender: `Add-MpPreference -ExclusionPath` for game folder / `EasyAntiCheat` / `%LOCALAPPDATA%\2K Sports\NBA 2K27`, and 3 process names (`NBA2K27.exe`, `start_protected_game.exe`, `EasyAntiCheat_EOS.exe`);
   - Startup: remove `OneDrive`, `BaiduYunDetect`, `QuarkUpdaterTaskUser1.0.0.23`, `rustyfiles` from `HKCU\...\Run`;
   - Nahimic: stop `NahimicService` and set `StartupType Manual`.
3. Stop at the first error; log `sysopt applied: ...`; UI shows localized toast and refreshes status.
4. Rollback restores every backed-up value; returns `no backup` when no backup exists.

**Elevation (`ps_admin`)**: wraps the script in `$ErrorActionPreference='Stop'; try { ...; exit 0 } catch { write stderr; exit 1 }`, encodes it as **UTF-16LE Base64**, launches `Start-Process powershell -Verb RunAs -WindowStyle Hidden -Wait -PassThru`, and propagates `$p.ExitCode`. UAC cancel or script failure becomes `Err(String)` shown in the toast.

**Auto-run (`set_auto_run`)**: creates/deletes scheduled task `FoxBoost-Guard` (logon trigger, highest privileges, runs `guard.ps1`); after deletion it also stops matching guard PowerShell processes. Failures revert `Config.auto_run` in UI.

### 4.8 Logon guard `guard.ps1`

Regenerated from `core::guard_script()` on each launch. Loop: scan enabled games' processes → on first activation:

1. `preload` (if enabled & not hidden) → read-only preload with 4 MB buffer;
2. `priority` (if enabled & not hidden) → save original priority, set `game_priority`;
3. `background_throttle` (if enabled & not hidden) → for each `background_targets` entry not in `whitelist` and not in the hardcoded `never` list (`wegame, sguard, sguard64, sguardsvc64, ace-guard, ace-guard client, anticheatexpert, tenprotect, tgp_daemon, easyanticheat, easyanticheat_eos, steam`), save original priority and lower it.

When no game process is seen for `exit_grace_sec`, restore all saved priorities. Log lines are plain ASCII (`game start: ...`, `preload ... GB`, `game exit: priority restored`); the UI filters legacy `U+FFFD` lines.

### 4.9 Bilingual UI

`enum Lang { Zh, En }` + `fn t(lang, zh, en) -> &str`; every label, button, toast, error and status goes through it (no i18n crate). First-run language comes from `GetUserDefaultUILanguage() & 0x3FF == 0x04` (Chinese). The sidebar bottom segmented control switches instantly and saves `config.json.lang`. Custom-drawn button widths measure text, so longer English strings never clip. Core returns structured data (`SysStatus`, `PreloadItem`, `Result<(), String>`) instead of localized strings.

### 4.10 Light / dark theme following Windows

- `Config.theme`: `auto` (default) / `light` / `dark`, selectable in Customize → Appearance.
- `system_dark()` reads `HKCU\Software\Microsoft\Windows\CurrentVersion\Themes\Personalize\AppsUseLightTheme` via `RegGetValueW`; `0` = dark. Failure defaults to dark.
- Auto mode polls every 1.5 s; when `(accent, dark)` changes, `apply_style()` rebuilds `Visuals::dark()/light()` with palette overrides and the frame is repainted.
- `Pal` holds full dark/light palettes (`bg, panel, card, card_hi, border, text, muted, good, warn, bad, knob, track_off`). Light mode adds `ink` = accent mixed 42% toward text for readable small accent text and icons. Text on accents uses `on_accent` (dark) for consistent contrast. Every widget reads only `Pal` — no hardcoded colors.

### 4.11 Update check & auto-upgrade

```mermaid
sequenceDiagram
  participant U as User
  participant A as app.rs
  participant W as update.rs (WinHTTP)
  participant G as GitHub API
  U->>A: Click Check for updates in About
  A->>A: busy("update"), update_dlg=true, UpdateState::Checking (dialog: checking)
  A->>W: background thread check_update(VERSION)
  W->>G: GET https://api.github.com/repos/wenken-code-killer/FoxBoost/releases/latest
  alt 200 and remote version is newer
    G-->>W: JSON: tag_name, assets[0].browser_download_url
    W-->>A: Newer { version, url }
    A->>A: UpdateState::Downloading (dialog: new version + progress bar)
    A->>W: background thread download_update(url, FoxBoost.new.exe)
    W->>G: GET asset (follows redirect to objects.githubusercontent.com)
    loop every 64 KB or on completion
      W-->>A: BgMsg::UpdateProgress(got, total)
    end
    W->>W: validate_exe (>= 1 MB and starts with MZ)
    W-->>A: BgMsg::UpdateReady(version)
    A->>A: UpdateState::Installing, after 0.9 s spawn hidden PowerShell and exit(0)
    Note over A,W: PS waits for old PID → renames old exe to .old → moves new exe in → starts it → writes update.log
  else 200 and remote version <= current
    W-->>A: Latest(ver) → dialog "You're on the latest version" (OK closes; card keeps "Up to date · vX")
  else 404
    W-->>A: NoRelease → dialog "No releases yet"
  else other status / network error / missing asset
    W-->>A: Failed(reason) → dialog "Update check failed" + Retry / Close
  else download or verify failed
    A->>A: UpdateState::UpdateFailed → delete partial .new.exe, dialog "Update failed" + Retry / Close
  end
```

- No third-party HTTP crate: a single `get_stream(url, headers, max_bytes, on_chunk)` parses `https://host[:port]/path` → `WinHttpOpen(AUTOMATIC_PROXY)` → `WinHttpConnect` → `WinHttpOpenRequest(SECURE | redirect policy 2 = always follow)` → `WinHttpSendRequest` → `WinHttpReceiveResponse` → status query (0x20000013) and `Content-Length` (0x20000005; 0 means unknown → indeterminate bar) → loop `WinHttpReadData`. The check reads up to 512 KB; downloads stream straight to disk.
- Headers: `Accept: application/vnd.github+json`, `User-Agent: FoxBoost`, `X-GitHub-Api-Version: 2022-11-28`; timeouts 8/8/10/15 s.
- URL allow-list: the asset URL must start with `https://github.com/wenken-code-killer/FoxBoost/`. The compile-time constant `ALLOW_LOCAL_TEST` is `false` in release builds; only a test build that flips it to `true` may use plain-HTTP loopback `127.0.0.1` and the `FOXBOOST_UPDATE_API` override (a local mock server used to verify the full flow).
- Swap script: `install_and_restart` builds a PowerShell command (paths single-quote-escaped, passed as UTF-16LE Base64 `-EncodedCommand`, `CREATE_NO_WINDOW`): wait up to 20 s for the old PID (force-kill afterwards) → up to 30 attempts of "rename old exe to `.old` → move new exe in → delete `.old`", restoring `.old` on failure → append `update.log` (`update ok` / `update failed`) → `Start-Process` the new exe.
- Dialog: `update_dialog` uses two `Area`s (full-screen dim overlay that swallows clicks + centered Tooltip card); the result lives in `UpdateState`, `update_dlg` only toggles visibility, closing keeps the result on the About card, and Retry calls `start_update` again.
- Publishing: create a GitHub **Release** tagged `vX.Y.Z` (e.g. `v1.1.1`) with `FoxBoost.exe` attached; tags without a Release return 404 → "No releases yet" dialog.

### 4.12 UI & motion

- Layout: fixed 216 px sidebar (brand, 6 nav items + spring pill, language switch, version badge); main area = bottom `TopBottomPanel("page_dock")` + scrollable page. Page-level actions sit right-aligned in the dock (primary button rightmost) with a status hint on the left; busy states swap buttons to loading variants and show the pulsing status pill + indeterminate progress bar.
- Custom widgets: `chip`, `ui_button`, `ui_button_loading`, `ui_switch`, `ui_toggle_row`, `ui_slider`, `ui_choice`, `removable_chip`, `setting_row`, `loading_row`, `skeleton_bar`, `metric_tile`, `policy_card`, `lang_switch`.
- Motion: `Motion{nav_indicator, page_fade, card_enter}` + `SpringMap{toggles, hovers}`; page transitions fade in and slide up 10 px.
- Idle down-clock: without active springs, background tasks or toasts, repaint drops to `1000 ms`; otherwise `16 ms`. The 1 s tick also drives theme polling and overview sampling.
- Fonts: `setup_fonts` clears egui's bundled fonts and loads only system `Deng.ttf` (regular) and `simhei.ttf` (bold family `"bold"`), with graceful fallbacks.

### 4.13 Embedded assets & slimming

- `include_bytes!("../assets/logo_128.png")` serves both the window icon and the UI logo — no image file is read at runtime.
- Only 16 Lucide paths are embedded: `activity, gamepad, shield, sliders, bolt, check, refresh, folder, download, info, search, plus, lock, trash`.
- v1.1.0 cleanup: removed 6 extra logos, `make_ico.py`, the old HTML manual, `PRIVACY.md`, empty folders, unused `GameEntry.notes` and hidden animation config; core now returns structured results; `update.rs` is a compact 198-line module (grew to 417 lines in v1.1.1 with auto-download, verification and swap).

---

## 5. Safety Boundaries

| Item | Status |
|---|---|
| Inject into game / load DLL / hook | ❌ Never |
| Read or write game memory, edit game files or settings | ❌ Never |
| Bypass or disable EAC or any anti-cheat | ❌ Never |
| Change priority of WeGame / ACE / EAC processes | ❌ Never (whitelist + hardcoded `never` list) |
| File preload | ✅ Read-only shared stream |
| Process priority | ✅ Priority only; restored on exit |
| System tweaks | ✅ Backup first, reversible; VBS needs reboot |
| Admin rights | ✅ UAC only on apply / rollback / guard toggle |
| Network | ✅ Only manual update check (HTTPS GET public GitHub API; if newer, the asset is downloaded from the same Release; no local data sent) |

---

## 6. Build

- Toolchain: Rust `stable-x86_64-pc-windows-gnu`, eframe/egui 0.29 with only the `glow` feature, `image` 0.25 with only `png`.
- `build.rs` runs `windres` (path configured for the author's machine at `E:\Rust\mingw-binutils\mingw64\bin\windres.exe`; adjust or remove on other machines — failure only emits a warning) to embed `assets/logo.ico` into the exe resource.
- Environment (see `构建.bat`):

```bat
set RUSTUP_HOME=E:\Rust\rustup
set CARGO_HOME=E:\Rust\cargo
set RUSTFLAGS=-C dlltool=E:/Rust/mingw-binutils/mingw64/bin/dlltool.exe
cargo build --release
```

- Output: `target/release/foxboost.exe` (~3.06 MB, `lto="thin"`, `codegen-units=1`, `strip=true`, `panic="abort"`).
- No HTTP crate: WinHTTP and Win32 APIs are declared with `extern "system"` + `#[link(name = "winhttp")]` / `advapi32`; kernel32 is linked automatically.

### Release checklist

1. Bump `Cargo.toml` `version` (e.g. `1.2.0`); `core::VERSION` uses `CARGO_PKG_VERSION`.
2. `cargo build --release` and run the matrix in §7.
3. Copy the exe to the open-source repo root; update `README*.md` and `docs/DEVELOPMENT*.md`.
4. Create a GitHub Release tagged `vX.Y.Z` and upload `FoxBoost.exe`.
5. Commit the open-source repo (bilingual docs + exe + dev docs only); commit the full source separately to the dev repo.

---

## 7. Test & Verification Matrix

| Item | Method | v1.1.1 result |
|---|---|---|
| Build | `cargo build --release` | ✅ 0 warnings, 3,240,960 bytes |
| Chinese dark, 6 pages | Screenshots at 1080×760 (125% DPI) | ✅ No clipping / overlap |
| English light, 6 pages | `theme=light, lang=en` screenshots | ✅ Readable (ink-adjusted accents) |
| Follow system | Read `AppsUseLightTheme=0` with `theme=auto` | ✅ Rendered dark (mean brightness 31 vs 249) |
| Language switch | Click sidebar EN / 中文 | ✅ Instant switch, saved to `config.json.lang` (still English after restart) |
| Advanced panel | Click Advanced on Game Boost | ✅ Scheduling cards expand; dock shows Reset defaults / Hide advanced |
| Update check: same version | Local mock API returns `v1.1.1` | ✅ Dialog “You're on the latest version / Version 1.1.1 is installed.”; card keeps “Up to date · v1.1.1” |
| Update check: newer auto-upgrade | Mock API returns `v9.9.9` + 3.3 MB asset | ✅ Progress dialog (75% · 2.4 / 3.2 MB) → verify → exit & swap → new exe restarts by itself; exe size becomes the new asset, `update.log` records `update ok`, new window renders normally |
| Update check: no release / failure | Mock 404 / interrupted download / missing asset | ✅ Dialogs “No releases yet” / “Update failed + Retry”; Retry succeeds after recovery |
| English dialogs | Switch to EN and check | ✅ `You're on the latest version` / `New version v9.9.9` + `Downloading update…` / `Updating…` |
| Idle footprint | Read process twice after launch | Working set ~154–156 MB; CPU delta 0.0156 s over 3 s ≈ 0.5% of one core |
| System apply / rollback / UAC | Real desktop run | ✅ See §10 install log (⚠️ if not executed yet) |
| Logon guard | Enable guard, reboot, launch game | ⚠️ Verify on real machine |

---

## 8. Performance Budget

| Metric | Target | Measured / Design |
|---|---|---|
| exe size | ≤ 3.5 MB | 3.06 MB |
| Idle CPU | ≤ 1% of one core | ~0.5% (1 fps repaint) |
| Idle working set | ≤ 200 MB | ~154 MB (egui + system fonts) |
| Background threads | One 1.2 s poller | No repaint / popup / disk write unless state changes |
| Overview sampling | 1×/s read-only syscalls | No history stored |
| Network | 0 by default | Only manual update check |

---

## 9. Extending

- **Add a game**: UI New profile, or append a `GameEntry` to `games.json`; `preload` accepts relative paths and `%LOCALAPPDATA%` style variables.
- **Add an icon**: define a `static` path array in `icons.rs` and register it in `draw`'s `match`.
- **Add a language**: extend `Lang` and the `t(...)` triples; core already returns structured results.
- **Add a system tweak**: add a `Config` bool → map it in `Config::on` → add an apply step, backup field and rollback restoration in `core.rs` → add `ui_toggle_row` and an overview chip.
- **Add an accent color**: append an RGB triple to `ACCENTS`.

---

## 10. Changelog

### v1.1.1

- Added: update result dialogs — identical online version shows "You're on the latest version"; a newer version is no longer sent to the browser: the `FoxBoost.exe` asset is downloaded, verified (MZ header + size) and swapped in by a hidden PowerShell helper that restarts the app.
- Added: download progress dialog (progress bar + percent / MB); Retry on failure; "No releases yet" dialog; the About card keeps the last result after closing the dialog.
- Changed: `update.rs` rewritten around a generic `get_stream` (any HTTPS URL, follows GitHub asset redirects, streaming callback) with an allow-list restricted to this repository's assets; added `update.log`.
- Changed: About privacy summary and Privacy policy now mention that a new build is downloaded only when an update exists, plus `update.log`.

### v1.1.0

- Added: Chinese / English UI (`Config.lang`, OS-language detection on first run, sidebar switch).
- Added: light / dark theme following Windows (`Config.theme = auto`, 1.5 s `AppsUseLightTheme` poll; manual override).
- Added: Check for updates (WinHTTP → GitHub Releases latest, semver comparison, Open download).
- Added: bilingual development docs and Mermaid flowchart reading docs.
- Changed: sidebar top keeps only avatar + name; copy trimmed and rewritten across all pages; dock hint localized.
- Changed: root is the exe folder instead of a hardcoded path; logo compiled in.
- Changed: core returns structured status / `Result`; elevation uses UTF-16LE Base64 and propagates exit codes; logs are ASCII.
- Changed: removed 6 redundant logos, old manual, empty folders and unused icons/fields; exe 3.13 MB → 3.06 MB.

### v1.0.0

- Initial release: 6 pages, read-only preload / priority / background throttle, VBS / Defender / startup / Nahimic tweaks with rollback, logon guard, live dashboard, fixed bottom-right dock, spring motion, on-demand Lucide icons.

---

## 11. Third-party Licenses

| Component | License |
|---|---|
| egui / eframe | MIT OR Apache-2.0 |
| Lucide Icons (embedded paths only) | ISC License |
| serde / serde_json / image and other crates | MIT / Apache-2.0 |
| ZeroHook (design concepts only, no code copied) | GPL-3.0 |
