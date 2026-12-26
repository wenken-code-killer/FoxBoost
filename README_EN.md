# FoxBoost

> **A lightweight launch optimizer for NBA 2K27** · 3.06 MB single file · No install · No injection · Fully reversible · Bilingual UI · Follows system light / dark theme

[![Version](https://img.shields.io/badge/version-1.1.0-ff7a2f)](#)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011-4cc2ff)](#)
[![Size](https://img.shields.io/badge/exe-3.06%20MB-7ee787)](#)
[![Rust](https://img.shields.io/badge/built%20with-Rust%20%2B%20egui-a78bfa)](#)

[简体中文](README.md) · [Development Guide](docs/DEVELOPMENT_EN.md) · [Download FoxBoost.exe](FoxBoost.exe)

---

## In One Sentence

FoxBoost never touches your game files. It does three things only: **preloads the game executable and the 1.9 GB shader cache into memory before launch**, **raises the game process priority and pushes downloads / cloud drives to the background while playing**, and **optionally turns off Windows settings that slow down startup**. Everything goes through official Windows interfaces — no injection, no anti-cheat interaction — and every system change is backed up and reversible in one click.

---

## What It Improves

### Before / after the launch chain

```mermaid
flowchart LR
  subgraph BEFORE["Before · Cold start"]
    direction TB
    A["Click Play"] --> B["Cold read NBA2K27.exe 0.98 GB<br/>+ pso.bin 1.91 GB"]
    B --> C["Normal priority<br/>Competes with downloads and cloud drives"]
    C --> D["First-match shader compilation stutter<br/>Slower time-to-gameplay"]
  end
  subgraph AFTER["With FoxBoost"]
    direction TB
    A2["Click Play"] --> B2["Read-only preload: exe + pso.bin already cached"]
    B2 --> C2["High priority<br/>Background apps pushed to BelowNormal"]
    C2 --> D2["Smoother launch and first match<br/>Priority restored on exit"]
  end
```

### Where each optimization acts

```mermaid
flowchart TD
  S["Game launch"] --> R1["Read-only preload<br/>Sequential read of NBA2K27.exe + pso.bin"]
  S --> R2["Process priority<br/>Game High · background BelowNormal"]
  S --> R3["Background yield<br/>chrome / cloud drives / downloads lowered"]
  S --> W["Windows environment<br/>One-click boost on first run · takes effect after reboot"]
  W --> W1["Disable Memory Integrity VBS<br/>Less kernel driver verification overhead"]
  W --> W2["Defender exclusions<br/>Game folder + shader cache + anti-cheat processes"]
  W --> W3["Trim startup apps<br/>Remove non-essential logon entries"]
  W --> W4["Nahimic service to Manual<br/>Stop the resident audio service"]
  R1 --> F["Faster time-to-gameplay · steadier frame times"]
  R2 --> F
  R3 --> F
  W1 --> F
  W2 --> F
  W3 --> F
  W4 --> F
```

### Optimization → real benefit

| Item | What it does | Benefit |
|---|---|---|
| **Read-only preload** | On game launch or **Preload now**, sequentially reads `NBA2K27.exe` (~0.98 GB) and `%LOCALAPPDATA%\2K Sports\NBA 2K27\pso.bin` (~1.91 GB) as a read-only stream | Turns random cold reads into sequential prefetch, reducing first-match shader stutter and disk stalls |
| **High game priority** | Sets `NBA2K27.exe` / `start_protected_game.exe` to `High` while playing (AboveNormal / Normal selectable) | Lower scheduling and input latency; restored on exit |
| **Background throttle** | Lowers chrome, msedge, BaiduNetdisk, Quark, OneDrive, Thunder, etc. to `BelowNormal` (or Idle) while playing | Downloads and sync no longer steal CPU or disk I/O |
| **Disable Memory Integrity (VBS)** | Sets the HVCI / VBS registry values to 0; effective after reboot | Less kernel driver verification and virtualization overhead at launch and in game |
| **Defender exclusions** | Excludes the game folder, EasyAntiCheat folder, shader cache folder and 3 process names from Defender | Less real-time scanning interference during the 2.9 GB launch read |
| **Trim startup apps** | Removes non-essential Run entries: OneDrive, BaiduYunDetect, Quark updater, rustyfiles | Cleaner logon with fewer resident background apps |
| **Nahimic service → Manual** | Stops `NahimicService` and sets it to Manual | Removes the resident audio enhancement service overhead |
| **Logon guard** | Scheduled task + `guard.ps1` waits in the background: auto-applies on launch, auto-restores on exit | Works hands-free from logon |
| **WeGame / anti-cheat protection** | Built-in whitelist: Steam, WeGame, SGuard64, ACE-Guard, TenProtect, EasyAntiCheat_EOS; `guard.ps1` also carries a hardcoded `never` list | Platform and anti-cheat processes are **never throttled — no ban risk** |

> Gains depend on hardware, drivers and whether it is a first launch. FoxBoost does not modify game files or in-game settings; it optimizes the launch chain and the Windows environment. Every system change is backed up to `system_backup.json` before being applied.

---

## What Makes It Special

- **3.06 MB single file**: native Rust + egui build, logo embedded, no runtime or installer; runs from any folder (config lives next to the exe).
- **Barely uses resources**: rendering drops to 1 fps when idle; measured idle working set **~154 MB** and sustained CPU **~0.5%** of one core. The overview dashboard shows this live, and closing the window exits fully — nothing stays resident.
- **Zero injection, no EAC interaction**: no DLL loading, no hooking, no memory or game-file edits, no anti-cheat bypass. Only official Windows capabilities: read-only file streams, process priority, registry / services, Defender exclusions, scheduled tasks.
- **Reversible system changes**: `system_backup.json` is written before every apply; **Rollback** restores VBS / Defender / startup items / services to their original values.
- **Automatic game discovery**: reads Steam registry keys, multi-library `libraryfolders.vdf` and `appmanifest_4356430.acf` to locate NBA 2K27 and `pso.bin`; custom profiles can be added for any game.
- **Bilingual UI**: switch 中文 / EN from the bottom of the sidebar; every screen, toast and label switches instantly, and the first run picks the OS language.
- **Light / dark follows Windows**: Auto mode (default) reads `AppsUseLightTheme` every 1.5 seconds and switches palettes on the fly; Light or Dark can also be pinned in Customize → Appearance.
- **Built-in update check with auto-upgrade**: calls the GitHub Releases API through Windows WinHTTP and compares semantic versions; goes online only when you click Check for updates. If the online version matches yours, a dialog says you are on the latest version; if a newer one exists, the new build is downloaded, verified, swapped in and the app restarts automatically — no third-party HTTP crate.
- **Physics-based motion**: damped springs with fixed sub-stepping drive the nav indicator, page fade-ins and switches — smooth and frame-rate independent.
- **On-demand vector icons + system fonts**: only 16 Lucide icon paths are embedded (no icon font or full set); only system-installed CJK fonts are loaded, saving memory and size.
- **Live self-proof dashboard**: CPU / memory / FoxBoost usage / game process in real time, plus a Before vs After table (priority, background scheduling, shader cache, VBS state).

---

## How to Use

```mermaid
flowchart TD
  A["Download FoxBoost.exe"] --> B["Double-click to run<br/>creates config.json / games.json / guard.ps1 on first run"]
  B --> C["Steam library scanned automatically<br/>Overview shows live CPU / memory / app usage / game process"]
  C --> D{"First time?"}
  D -->|Yes| E["System Boost → One-click boost<br/>backs up first, then applies 4 system tweaks (UAC prompt)"]
  E --> F["Reboot once so VBS takes effect"]
  F --> G["Game Boost → confirm NBA 2K27 is Located<br/>optional Preload now / Advanced"]
  D -->|No| G
  G --> H["Start the game<br/>or enable Guard at logon for full automation"]
  H --> I["While playing: High priority + background throttle<br/>Overview comparison updates live"]
  I --> J["Exit game: priority restored automatically"]
  J --> K{"Want to undo system changes?"}
  K -->|Yes| L["System Boost → Rollback"]
  K -->|No| M["Keep using it / close the window to exit fully"]
```

### Step by step

1. Download and double-click **`FoxBoost.exe`** (single file, no installer).
2. The Overview page fills with live metrics; 3 runtime modules and 4 system tweaks are enabled by default.
3. First run: open **System Boost** and click **One-click boost** (bottom-right). It backs up first, then disables VBS, adds Defender exclusions, trims startup apps and sets Nahimic to Manual. Accept the UAC prompt; VBS takes effect after one reboot.
4. Open **Game Boost** and confirm NBA 2K27 shows **Located**. Use **Preload now** to prefetch manually, or **Advanced** to tune priority, poll / exit intervals, throttled processes and the whitelist.
5. Start the game: FoxBoost detects the running process and applies the boost automatically. For hands-free use, enable **Guard at logon**.
6. On exit, priorities are restored automatically. To undo system changes, use **Rollback** in System Boost (click twice to confirm).
7. Extras: switch **中文 / EN** at the sidebar bottom; change theme mode and 6 accent colors in **Customize → Appearance**; click **Check for updates** in **About** — a dialog confirms when you are already on the latest version, and a newer version is downloaded and installed automatically with a restart.

### Auto-update flow

```mermaid
flowchart LR
  A["About → Check for updates"] --> B["Read latest GitHub Release"]
  B --> C{"Compare versions"}
  C -->|Same| D["Dialog: you are on the latest version"]
  C -->|Newer| E["Download the new build<br/>progress shown in dialog"]
  E --> F["Verify exe → exit, swap, restart"]
  D --> G["Click OK to close"]
```

### The six pages

| Page | Responsibility |
|---|---|
| **Overview** | Live metrics dashboard, Before vs After table, active module summary, recent log |
| **Game Boost** | Auto-discovered profiles, read-only preload, priority / background throttle / advanced scheduling, new profile, background guard |
| **System Boost** | Four system tweak switches, One-click boost, Apply selected, Rollback (confirm), Refresh status |
| **Customize** | Show / enable runtime modules, theme (Auto / Light / Dark), 6 accent colors |
| **About** | Version, Check for updates, boundaries, open-source credits, privacy summary |
| **Privacy** | Local reads, local storage, permissions & system changes, third-party components, your control |

---

## Safety Boundaries & No-Ban Policy

- **No injection** into game processes, **no DLL loading**, **no game-file or game-setting edits**, **no hooking**, **no anti-cheat bypass**.
- Only official Windows capabilities: read-only file streams, process priority, registry / services, Defender exclusions, scheduled tasks.
- WeGame / ACE (SGuard, ACE-Guard, AntiCheatExpert) / EasyAntiCheat / TenProtect / Steam are hardcoded as **never throttled**, even if added to the throttle list manually.
- Admin rights (UAC) are requested **only** for One-click boost, Apply selected, Rollback and Guard at logon. Browsing, status checks and read-only preloading need no admin rights.
- Every system apply is backed up to `system_backup.json` first; Rollback restores the original values.

---

## Privacy & Network

- **Offline by default**: no collection, no uploads, no telemetry, no ads, no sign-in.
- **Only network action**: clicking **Check for updates** makes a WinHTTP request to `https://api.github.com/repos/wenken-code-killer/FoxBoost/releases/latest` and reads only the public version tag; if a newer version exists, the new `FoxBoost.exe` is downloaded from that Release's asset URL (this repository only, no local data sent). If the repository has no Release yet, it reports "No releases yet".
- **Local files** (all next to the exe):

| File | Content |
|---|---|
| `config.json` | Language, theme, accent color, module switches and scheduling parameters |
| `games.json` | Game profiles (name, AppID, path, preload files, etc.) |
| `foxboost.log` | Recent operation log |
| `system_backup.json` | Rollback backup of system tweaks |
| `guard.ps1` | Logon guard script (re-synced on every start) |
| `update.log` | Auto-update result log (only created after an update; `FoxBoost.new.exe` is a temporary download that is renamed into place) |

---

## FAQ

**Do I need to install it? Where is the config?**
No installation. Config, logs and backups are created next to the exe; copy the folder to migrate, delete the folder to uninstall completely.

**Can it get me banned?**
No. It only uses read-only prefetch, process priority and Windows settings — no injection and no anti-cheat interaction. Platform and anti-cheat processes are never throttled. Note: do not run other tools with injection / hooks / memory edits / input simulation alongside WeGame games; those risks are unrelated to FoxBoost.

**Why is the working set about 150 MB?**
That is the egui renderer plus system fonts. Idle rendering is already capped at 1 fps and sustained CPU is about 0.5%; closing the window releases everything. The dashboard shows FoxBoost's own usage live.

**Is disabling VBS risky?**
Disabling Memory Integrity lowers kernel-level protection — a performance-versus-security trade-off. FoxBoost backs it up first, lets you roll back anytime, and it only takes effect after a reboot.

**Does it support other games?**
NBA 2K27 is built in. Add any Steam or local game via **Game Boost → New profile** (name, executable, process names, preload files) or edit `games.json`.

**Check for updates failed / shows "No releases yet"?**
The check needs access to GitHub. "No releases yet" means the repository has not published a Release. On "Update failed" you can click Retry in the dialog.

**How does the theme follow the system?**
Auto mode (default) reads the Windows app light/dark preference every 1.5 seconds; you can also pin Light or Dark in Customize → Appearance.

---

## Docs & Version

- Current version: **v1.1.1** (update dialogs: up-to-date prompt, automatic download / swap / restart for new versions; bilingual UI, system light/dark theme)
- Development guide (Chinese): [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md)
- Development guide (English): [docs/DEVELOPMENT_EN.md](docs/DEVELOPMENT_EN.md)
- Chinese README: [README.md](README.md)
- This repository (open-source release repo) contains only: **bilingual docs, the built `FoxBoost.exe`, and development docs**. The full Rust source is committed as a whole in the development repository.

---

## Credits & Third-party

| Component | License |
|---|---|
| egui / eframe | MIT OR Apache-2.0 |
| Lucide Icons (on-demand vector paths) | ISC License |
| Rust crates (serde, serde_json, image, etc.) | MIT / Apache-2.0 |
| ZeroHook (compliance design concepts only, no code copied) | GPL-3.0 |

> FoxBoost v1.1.0 · build artifact and documentation
