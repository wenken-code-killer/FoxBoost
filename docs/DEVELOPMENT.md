# FoxBoost 开发文档

> 对应版本：**v1.1.1** · 平台：Windows 10 / 11 (x64) · 语言：Rust 2021
> English version: [DEVELOPMENT_EN.md](DEVELOPMENT_EN.md)

---

## 1. 项目定位

FoxBoost 是一个**单文件、绿色便携、可回滚**的 Windows 游戏启动优化器（首发适配 NBA 2K27），核心原则：

1. **只走 Windows 官方接口**：只读文件预热、进程优先级、注册表 / 服务 / 计划任务 / Defender 排除；
2. **不注入、不加载 DLL、不改游戏文件、不 hook、不碰反作弊**；
3. **轻量**：单 exe 约 3.06 MB，空闲 1 fps 重绘；首页仪表台实时展示自身占用；
4. **一切可回滚**：系统项应用前先写 `system_backup.json`；
5. **体验现代**：中英双语、浅色 / 深色跟随系统、弹簧动效、检查更新。

### 仓库拆分（两次提交）

| 仓库 | 内容 |
|---|---|
| **开源库** `wenken-code-killer/FoxBoost`（本仓库） | `README.md` / `README_EN.md`（中英阅读文档，含 Mermaid 流程图）、`FoxBoost.exe`（构建产物）、`docs/DEVELOPMENT*.md`（开发文档） |
| **开发库**（完整源码仓库） | 整个工程：`src/`、`assets/`、`Cargo.toml`、`Cargo.lock`、`build.rs`、`构建.bat`、`guard.ps1`（运行期生成，可 `.gitignore`）、双语文档与开发文档 |

> 源码仓库提交时忽略：`target/`、`config.json`、`games.json`、`system_backup.json`、`foxboost.log`、`guard.ps1`、`*.exe`（产物放开源库或 Release）。

---

## 2. 源码结构

```text
FoxBoost/
├── Cargo.toml / Cargo.lock        版本 1.1.1；依赖仅 eframe(glow)/egui/serde/serde_json/image(png)
├── build.rs                       windres 把 assets/logo.ico 编进 exe 资源（可选，失败仅告警）
├── 构建.bat                        一键 release 构建（E 盘工具链）
├── assets/
│   ├── logo_128.png               编译期内嵌（窗口图标 + 侧栏/关于页 Logo）
│   ├── logo.ico                   exe 资源图标
│   └── app.rc
└── src/
    ├── main.rs        43 行        入口：ensure_dirs、窗口选项、内嵌图标解码
    ├── app.rs         2847 行      egui 界面：6 页 + 固定底栏 + 自绘控件 + 双语 + 主题 + 更新弹窗
    ├── core.rs        1011 行      核心引擎：路径/配置/发现/预热/系统项/回滚/守护/采样/系统外观
    ├── update.rs      417 行       检查更新与自动升级：WinHTTP + GitHub Releases + 下载校验 + 替换重启
    ├── spring.rs      139 行       阻尼弹簧物理插值 Motion / SpringMap
    └── icons.rs       149 行       16 个按需内嵌的 Lucide 图标 path
```

源码合计约 **4600 行**；运行期自动生成：`config.json`、`games.json`、`guard.ps1`、`foxboost.log`、`system_backup.json`，自动更新时另有 `FoxBoost.new.exe`（下载临时文件）与 `update.log`（更新结果）。

---

## 3. 架构

```mermaid
flowchart TB
  subgraph UI["app.rs · egui 界面层"]
    A1["侧边栏：仅头像 + 名称 / 6 页导航 / 语言切换 / 版本徽标"]
    A2["顶栏：标题 + 状态胶囊 + 不确定进度条"]
    A3["固定底栏 dock_bar：页面级按钮按 Tab 绑定"]
    A4["页面：overview / games / system / custom / about / privacy"]
    A5["自绘控件：按钮 / 开关 / 滑块 / 选择 / chip / 仪表块 / 骨架屏 / Toast"]
  end
  subgraph CORE["core.rs · 核心引擎"]
    C1["动态路径 base_dir = exe 目录"]
    C2["Config / GameEntry 读写"]
    C3["discover_games · running_games · preload_game"]
    C4["apply_system_opt · rollback_system_opt · set_auto_run"]
    C5["system_status · perf_sample · system_dark · system_lang_zh"]
  end
  subgraph AUX["辅助模块"]
    U["update.rs · check_update / download_update / install_and_restart"]
    S["spring.rs · Motion / SpringMap"]
    I["icons.rs · 矢量 path 绘制"]
  end
  OS["Windows 官方接口<br/>PowerShell · Toolhelp32 · GDI/User · advapi32 · winhttp"]
  UI -->|"channel: BgMsg"| CORE
  UI --> U
  UI --> S
  UI --> I
  CORE --> OS
  U --> OS
```

### 模块职责

| 模块 | 职责 |
|---|---|
| `main.rs` | 设置 `windows_subsystem`（release 无控制台）、创建 980×660 窗口（最小 860×560），从内嵌 PNG 生成窗口/任务栏图标 |
| `app.rs` | 全部界面与交互状态 `FoxApp`；后台线程通过 `mpsc::channel<BgMsg>` 回传结果并 `request_repaint` |
| `core.rs` | 无 UI 依赖的核心能力；所有脚本模板用 `__BASE__` 占位符在运行时替换为 exe 目录 |
| `update.rs` | WinHTTP FFI 通用 `get_stream`：调用 GitHub API 解析 `tag_name` 与 `assets[0].browser_download_url`；流式下载附件、校验 exe、生成并启动隐藏 PowerShell 替换重启脚本 |
| `spring.rs` | 半隐式欧拉 + 0.008s 子步长的弹簧；`any_active()` 驱动空闲降帧 |
| `icons.rs` | 24×24 坐标系 stroke 矢量图标，`draw(painter, rect, kind, color, width)` |

---

## 4. 关键机制

### 4.1 动态根目录与便携化

```rust
static BASE: OnceLock<PathBuf> = OnceLock::new();
pub fn base_dir() -> &'static Path { /* current_exe().parent() */ }
fn script(src: &str) -> String { src.replace("__BASE__", &base_dir().to_string_lossy()) }
```

- 旧版 v1.0.0 硬编码 `E:\NBA2K27-Opt\FoxBoost\...`，v1.1.0 全部改为 **exe 同目录**：`config.json`、`games.json`、`guard.ps1`、`foxboost.log`、`system_backup.json` 与所有 PowerShell 脚本内路径都由 `base_dir()` 注入，放任意目录（含中文路径）都能运行。
- `ensure_dirs()`：创建目录；缺失时写入默认配置 / 游戏列表；`guard.ps1` 内容与 `guard_script()` 不一致时自动覆盖为新版。

### 4.2 配置模型 `Config`（`#[serde(default)]`，缺字段自动补默认值）

| 字段 | 默认 | 说明 |
|---|---|---|
| `poll_sec` | 2 | 守护轮询间隔（1–6s） |
| `exit_grace_sec` | 6 | 游戏退出后延迟还原（2–20s） |
| `game_priority` | High | 游戏进程优先级：High / AboveNormal / Normal |
| `background_priority` | BelowNormal | 后台进程优先级：BelowNormal / Idle / Normal |
| `background_targets` | chrome, msedge, BaiduNetdisk, Quark, OneDrive, Thunder | 后台降权名单 |
| `whitelist` | Steam, EasyAntiCheat_EOS, explorer, dwm, WeGame, SGuard64, ACE-Guard, TenProtect | 永不降权（UI 可增删；guard.ps1 另有硬编码 never 名单兜底） |
| `preload` / `priority` / `background_throttle` | true | 游戏运行时模块开关 |
| `disable_vbs` / `defender_exclusion` / `trim_startup` / `nahimic_manual` | true | 系统环境项开关 |
| `auto_run` | false | 登录自启守护（对应计划任务 `FoxBoost-Guard`） |
| `accent` | 0 | 6 套主题强调色索引（0 橙 1 紫 2 青 3 绿 4 粉 5 琥珀） |
| `lang` | 首次按系统语言：`zh` / `en` | 界面语言 |
| `theme` | `auto` | `auto` 跟随系统 / `light` / `dark` |
| `hidden` | `[]` | 隐藏且停用的运行时模块 id（仅 preload / priority / bg） |

`Config::shows(id)` / `on(id)` / `set_shows(id, show)` 统一管理「是否显示」与「是否生效」；`guard.ps1` 也读取 `config.hidden` 做同样判断。

### 4.3 游戏配置 `GameEntry`（`games.json`）

`id`、`name`、`app_id`、`exe_name`、`process_names[]`、`preload[]`（相对游戏目录或 `%ENV%` 绝对路径）、`defender_dirs[]`、`enabled`、`found_dir`、`installed`、`anti_cheat`。内置 NBA 2K27（AppID `4356430`，预热 `NBA2K27.exe` 与 `%LOCALAPPDATA%\2K Sports\NBA 2K27\pso.bin`）。

### 4.4 游戏发现 `discover_games`

```mermaid
flowchart LR
  A["读取 Steam 注册表<br/>HKCU/HKLM SteamPath"] --> C["合并常见 Steam 根目录"]
  C --> D["解析每个库的 steamapps/libraryfolders.vdf<br/>提取 path"]
  D --> E["按 game.app_id 读取 appmanifest_*.acf<br/>解析 installdir"]
  E --> F{"<lib>/steamapps/common/<dir>/<exe> 存在?"}
  F -->|是| G["installed = true, found_dir = 路径"]
  F -->|否| H["回退 common/<name> 再找"]
  H -->|仍无| I["installed = false"]
```

- 启动时后台线程执行一次；点「重新扫描」或添加新配置后再次执行。
- 只读访问，不修改任何 Steam 文件。

### 4.5 只读预热 `preload_game`

- 生成 PowerShell 脚本，对每个预热文件以 `[IO.File]::Open($f,'Open','Read','ReadWrite')` 共享只读打开，用 4 MB 缓冲区读完整文件，输出 `ok|文件名|GB` 或 `skip|文件名|0`。
- 不写入游戏文件、不占用额外内存（缓冲仅 4 MB）。
- 输出解析为 `Vec<PreloadItem>`；界面按当前语言拼 Toast：`预热完成 · NBA2K27.exe 0.98 GB + pso.bin 1.91 GB`；日志写 ASCII：`preload NBA 2K27: NBA2K27.exe 0.98GB, pso.bin 1.91GB`。
- `preload_total_bytes` 只用 `fs::metadata` 统计预热文件总大小，用于首页「着色器缓存 冷读 2.9 GB → 预读 2.9 GB」。

### 4.6 游戏运行检测与自证仪表台

- `running_games`：`CreateToolhelp32Snapshot` + `Process32FirstW/NextW` 枚举进程，与 `process_names`（小写比较）匹配；**不启动 tasklist 子进程**。
- 后台轮询线程每 1.2 s 执行一次，仅当结果变化才发 `BgMsg::Running` 并请求重绘。
- `perf_sample`（仅概览页每秒一次）：`GetSystemTimes`（CPU%）、`GlobalMemoryStatusEx`（内存% / 已用 / 总量）、`GetProcessTimes` + `K32GetProcessMemoryInfo`（自身 CPU% / 工作集 MB）；用 `Mutex<Option<...>>` 保存上次读数做差值，不保存历史、不写盘。

### 4.7 系统优化 `apply_system_opt` 与回滚

```mermaid
flowchart TD
  P["用户点击 一键优化 / 应用勾选"] --> Q{"勾选了至少一项?"}
  Q -->|否| Z["Toast 本地化提示并返回"]
  Q -->|是| B["管理员 PowerShell：备份当前状态<br/>RunItems / HVCI / VBS / Nahimic / DefPaths / DefProcs<br/>→ system_backup.json"]
  B --> S1["VBS：HVCI.Enabled = 0, EnableVirtualizationBasedSecurity = 0"]
  B --> S2["Defender：Add-MpPreference 排除目录 + 3 个进程名"]
  B --> S3["启动项：移除 OneDrive / BaiduYunDetect / QuarkUpdater / rustyfiles"]
  B --> S4["Nahimic：停止服务并设为 Manual"]
  S1 --> R["全部成功 → 日志 sysopt applied 并刷新状态"]
  R --> U["回滚：读取备份逐个恢复原值<br/>→ 日志 sysopt rolled back"]
```

- **提权执行 `ps_admin`**：把脚本包进 `$ErrorActionPreference='Stop'; try { ...; exit 0 } catch { 写 stderr; exit 1 }`，以 **UTF-16LE Base64** 编码；外层 `Start-Process powershell -Verb RunAs -WindowStyle Hidden -Wait -PassThru` 并对外层 `exit $p.ExitCode` 透传失败，取消 UAC / 脚本异常都能反馈到界面。
- 任一步失败立即停止并返回错误文本，界面 Toast `应用失败: ...`。
- `rollback_system_opt` 在无备份时返回 `no backup`，界面本地化提示；`set_auto_run` 创建/删除计划任务 `FoxBoost-Guard`（登录时以最高权限运行 `guard.ps1`），失败回滚内存里的 `auto_run` 状态。

### 4.8 登录自启守护 `guard.ps1`

- 由 `core::guard_script()` 每次启动校验并写入 exe 目录；PowerShell 5.1 隐藏窗口循环。
- 检测启用游戏的进程 → 新激活时：
  1. 按 `preload` 且未隐藏 → 只读预热（4 MB 缓冲）；
  2. 按 `priority` 且未隐藏 → 记录原优先级并设为 `game_priority`；
  3. 按 `background_throttle` 且未隐藏 → 对 `background_targets`（跳过 `whitelist` 与硬编码 `never`：`wegame, sguard, sguard64, sguardsvc64, ace-guard, ace-guard client, anticheatexpert, tenprotect, tgp_daemon, easyanticheat, easyanticheat_eos, steam`）记录原优先级并降权。
- 游戏进程消失超过 `exit_grace_sec` → 按记录还原全部进程优先级。
- 日志为 ASCII 行（`game start: ...` / `preload ... GB` / `game exit: priority restored`），避免 PS 5.1 编码问题；界面读取日志时仍过滤历史遗留 `U+FFFD` 乱码行。

### 4.9 中英双语

```rust
enum Lang { Zh, En }
fn t<'a>(l: Lang, zh: &'a str, en: &'a str) -> &'a str
```

- 所有界面文字、按钮、Toast、错误提示、状态行都经由 `t(lang, "...", "...")` 取值，不依赖第三方 i18n 库。
- 侧栏底部 `lang_switch` 分段控件即时切换，写入 `config.json.lang`；首次运行由 `GetUserDefaultUILanguage() & 0x3FF == 0x04` 判断是否中文。
- 自绘按钮宽度按文字实际宽度测量，英文长文案不会截断。
- 核心层返回**结构化数据**（`SysStatus`、`PreloadItem`、`Result<(), String>`），不再让界面解析中文状态字符串。

### 4.10 主题：浅色 / 深色跟随系统

- `Config.theme`：`auto`（默认）/ `light` / `dark`；自定义页「外观 → 主题」可切换。
- `system_dark()`：`RegGetValueW(HKCU, Software\Microsoft\Windows\CurrentVersion\Themes\Personalize, AppsUseLightTheme)`，值为 0 即深色；读取失败默认深色。
- 每 1.5 秒轮询一次（仅在 auto 模式）；`style_key = (accent, dark)` 变化时重建 `Pal` 并 `apply_style(ctx, pal)`（`Visuals::dark/light` + 覆盖填充/描边/选中色）。
- `Pal` 含两套完整配色：`bg / panel / card / card_hi / border / text / muted / good / warn / bad / knob / track_off`；浅色主题额外计算 `ink`（强调色向文字色混合 42%）保证小字号标题、链接、chip 对比度。
- 强调色上文字统一使用 `on_accent` 深色，所有主题色对比一致；所有界面元素（含开关、滑块、骨架屏、Toast、进度条）只引用 `Pal`，不写死颜色。

### 4.11 检查更新与自动升级

```mermaid
sequenceDiagram
  participant U as 用户
  participant A as app.rs
  participant W as update.rs (WinHTTP)
  participant G as GitHub API
  U->>A: 关于页点击「检查更新」
  A->>A: busy("update"), update_dlg=true, UpdateState::Checking（弹窗：正在检查更新）
  A->>W: 后台线程 check_update(VERSION)
  W->>G: GET https://api.github.com/repos/wenken-code-killer/FoxBoost/releases/latest
  alt 200 且远端版本更高
    G-->>W: JSON: tag_name, assets[0].browser_download_url
    W-->>A: Newer { version, url }
    A->>A: UpdateState::Downloading（弹窗：发现新版本 vX + 进度条）
    A->>W: 后台线程 download_update(url, FoxBoost.new.exe)
    W->>G: GET 附件（自动跟随重定向到 objects.githubusercontent.com）
    loop 每 64 KB 或下载完成
      W-->>A: BgMsg::UpdateProgress(got, total)
    end
    W->>W: validate_exe（≥1 MB 且以 MZ 开头）
    W-->>A: BgMsg::UpdateReady(version)
    A->>A: UpdateState::Installing，0.9s 后启动隐藏 PowerShell 并 exit(0)
    Note over A,W: PS 等旧 PID 退出 → 旧 exe 改名 .old → 新包改名到位 → 启动新 exe → 写 update.log
  else 200 且远端版本 ≤ 当前
    W-->>A: Latest(ver) → 弹窗「当前就是最新版本」（确定关闭，卡片保留「当前就是最新版本 vX」）
  else 404
    W-->>A: NoRelease → 弹窗「暂无发布版本」
  else 其他状态 / 网络失败 / 附件缺失
    W-->>A: Failed(reason) → 弹窗「检查更新失败」+ 重试 / 关闭
  else 下载或校验失败
    A->>A: UpdateState::UpdateFailed → 删除残留 .new.exe，弹窗「更新失败」+ 重试 / 关闭
  end
```

- 无第三方 HTTP 依赖：统一用 `get_stream(url, headers, max_bytes, on_chunk)` 发 GET——解析 `https://host[:port]/path` → `WinHttpOpen(AUTOMATIC_PROXY)` → `WinHttpConnect` → `WinHttpOpenRequest(SECURE | REDIRECT_POLICY=2 总是跟随重定向)` → `WinHttpSendRequest` → `WinHttpReceiveResponse` → 查询状态码（0x20000013）与 `Content-Length`（0x20000005，缺失记 0 表示不确定进度）→ 循环 `WinHttpReadData`。检查更新最多读 512 KB；下载不限长度并边读边写入文件。
- 请求头：`Accept: application/vnd.github+json`、`User-Agent: FoxBoost`、`X-GitHub-Api-Version: 2022-11-28`；超时 8/8/10/15 秒。
- URL 白名单：附件地址必须以 `https://github.com/wenken-code-killer/FoxBoost/` 开头。编译期常量 `ALLOW_LOCAL_TEST` 正式构建为 `false`；仅测试构建改为 `true` 时才允许 `127.0.0.1` 明文回环与 `FOXBOOST_UPDATE_API` 覆盖（用于本地模拟更新服务器验证全流程）。
- 替换脚本：`install_and_restart` 生成 PowerShell（路径单引号转义，UTF-16LE Base64 `-EncodedCommand` 传入，`CREATE_NO_WINDOW`）：最多等旧 PID 20 秒（超时强杀）→ 最多 30 次重试「旧 exe 改名 `.old` → 新 exe 改名到位 → 删 `.old`」，失败则把 `.old` 改回原名 → 写 `update.log`（`update ok` / `update failed`）→ `Start-Process` 启动新 exe。
- 弹窗：`update_dialog` 用两层 `Area`（全屏半透明遮罩吞掉点击 + 居中 Tooltip 层卡片）；结果存于 `UpdateState`，`update_dlg` 只控制弹窗开关，关闭后关于页卡片保留最近结果，点「重试」再次调用 `start_update`。
- 发布新版本时在 GitHub 创建 **Release**，tag 使用 `vX.Y.Z`（例如 `v1.1.1`）并上传 `FoxBoost.exe` 附件；若只有 tag 没有 Release，API 返回 404 → 弹窗「暂无发布版本」。

### 4.12 界面与动效

- **布局**：左侧固定 216px 侧栏（品牌区、6 项导航 + 弹簧药丸指示条、底部语言切换 + 版本徽标）；右侧主区 `TopBottomPanel::bottom("page_dock")` 固定操作栏 + 可滚动页面内容。
- **固定底栏**：每个 Tab 绑定一组右对齐按钮（主按钮在最右），左侧为状态提示；有后台任务时按钮显示 loading 态、顶部状态胶囊出现旋转指示与不确定进度条。
- **自绘控件**：`chip`、`ui_button`、`ui_button_loading`、`ui_switch`、`ui_toggle_row`、`ui_slider`、`ui_choice`、`removable_chip`、`ui_slider`、`setting_row`、`loading_row`、`skeleton_bar`、`metric_tile`、`policy_card`、`lang_switch`。
- **动画**：`Motion{nav_indicator, page_fade, card_enter}` + `SpringMap{toggles, hovers}`；切页时页面淡入并上移 10px。
- **空闲降帧**：无动画 / 无后台任务 / 无 Toast 时 `request_repaint_after(1000ms)`，否则 16ms；这 1 秒节拍同时驱动主题轮询与首页采样。
- **字体**：`setup_fonts` 清空默认字体集，仅加载系统 `Deng.ttf`（常规）与 `simhei.ttf`（粗体族 `bold`），缺失时自动回退。

### 4.13 内嵌资源与瘦身

- Logo 以 `include_bytes!("../assets/logo_128.png")` 内嵌，运行时不读取图片文件；窗口图标与界面 Logo 同一份 128px PNG。
- 图标只保留实际使用的 16 个：`activity, gamepad, shield, sliders, bolt, check, refresh, folder, download, info, search, plus, lock, trash`（加默认回退 `activity`）。
- v1.1.0 清理：删除 6 张多余 Logo、`make_ico.py`、`使用说明.html`、`PRIVACY.md`、空目录；移除 `GameEntry.notes` 与动画速率等未暴露配置字段；核心返回结构化状态；`update.rs` 精简到 198 行（v1.1.1 扩展为 417 行，加入自动下载、校验与替换重启）。

---

## 5. 安全边界清单

| 条目 | 状态 |
|---|---|
| 注入游戏进程 / 加载 DLL / hook | ❌ 不做 |
| 读写游戏内存、修改游戏文件、改游戏设置 | ❌ 不做 |
| 绕过/禁用 EAC 及其他反作弊 | ❌ 不做 |
| 修改 WeGame / ACE / EAC 进程优先级 | ❌ 永不（白名单 + guard 硬编码 never 名单） |
| 文件预热 | ✅ 只读共享流 |
| 进程优先级 | ✅ 只改优先级，退出还原 |
| 系统项 | ✅ 先备份后修改，支持回滚；VBS 需重启生效 |
| 管理员权限 | ✅ 仅应用/回滚/守护开关时 UAC 提权 |
| 联网 | ✅ 仅手动点击检查更新（HTTPS GET GitHub 公开 API；有新版本时从同一 Release 下载附件；不带本机数据） |

---

## 6. 构建

### 工具链（参考本机环境，可按实际调整）

- Rust `stable-x86_64-pc-windows-gnu`（rustup），`Cargo.toml` 关闭 eframe/egui 默认特性，仅启用 `glow`。
- 需要 `windres`（把 `assets/logo.ico` 编入 exe 资源）；`build.rs` 中 windres 路径为 `E:\Rust\mingw-binutils\mingw64\bin\windres.exe`，换机器请改成本机路径或删除 build.rs 中图标资源步骤（程序仍可运行，只是 exe 文件图标为默认）。
- 环境变量（`构建.bat` 已配置）：

```bat
set RUSTUP_HOME=E:\Rust\rustup
set CARGO_HOME=E:\Rust\cargo
set RUSTFLAGS=-C dlltool=E:/Rust/mingw-binutils/mingw64/bin/dlltool.exe
cargo build --release
```

### 命令

```bash
cargo build --release
cp target/release/foxboost.exe FoxBoost.exe
```

- 产物：`target/release/foxboost.exe`（约 3.06 MB，strip + lto=thin + panic=abort）。
- 依赖：eframe 0.29 / egui 0.29 / serde / serde_json / image 0.25(png)；Win32 与 WinHTTP 均为系统 DLL 直接 FFI，无额外 crate。

### 发布流程

1. 修改 `Cargo.toml` 的 `version`（如 `1.2.0`），`core::VERSION` 自动取 `CARGO_PKG_VERSION`。
2. `cargo build --release`，按第 7 节回归验证。
3. 复制 exe 到开源库根目录，更新 `README*.md` / `docs/DEVELOPMENT*.md` 的版本与更新记录。
4. 在 GitHub 仓库创建 Release，tag 为 `v1.2.0` 并上传 `FoxBoost.exe`（客户端「检查更新」依赖 `releases/latest`）。
5. 开源库提交：只包含双语文档、`FoxBoost.exe`、开发文档；完整源码单独提交到开发仓库。

---

## 7. 测试与验证清单

| 项目 | 方法 | v1.1.1 结果 |
|---|---|---|
| 编译 | `cargo build --release` | ✅ 0 warning，3,240,960 bytes |
| 中文深色 6 页 | 1080×760 窗口逐页截图（125% DPI） | ✅ 无截断 / 重叠 |
| 英文浅色 6 页 | `theme=light, lang=en` 截图 | ✅ 对比度正常（ink 加深） |
| 跟随系统 | 读取 `AppsUseLightTheme=0` + `theme=auto` | ✅ 渲染深色（平均亮度 31 vs 浅色 249） |
| 语言切换 | 点击侧栏底部 EN / 中文 | ✅ 即时切换并写入 `config.json.lang`（切到 EN 后重启仍为英文） |
| 高级设置 | 游戏优化页点击「高级设置」 | ✅ 调度卡片展开，底栏出现「恢复默认 / 收起高级」 |
| 检查更新：同版本 | 本地模拟 API 返回 `v1.1.1` | ✅ 弹窗「当前就是最新版本 / 已安装 v1.1.1。」；关闭后卡片保留「当前就是最新版本 v1.1.1」 |
| 检查更新：新版本自动升级 | 模拟 API 返回 `v9.9.9` + 3.3 MB 附件 | ✅ 弹窗下载进度（75% · 2.4 / 3.2 MB）→ 校验 → 退出替换 → 新 exe 自动重启；目录内 exe 体积变为新包、`update.log` 记 `update ok`、新窗口正常渲染 |
| 检查更新：无 Release / 失败 | 模拟 404 / 中断下载 / 缺附件 | ✅ 弹窗「暂无发布版本」/「更新失败 + 重试」；恢复后点「重试」更新成功 |
| 英文弹窗 | 切 EN 后检查更新 | ✅ `You're on the latest version` / `New version v9.9.9` + `Downloading update…` / `Updating…` |
| 空闲占用 | 启动 2s / 5s 两次读取进程 | 工作集 ~154–156 MB；3 秒内 CPU 增量 0.0156s ≈ 0.5%（单核） |
| 系统优化 / 回滚 / UAC | 真实桌面执行 | ✅ 见 §10 安装记录（如未执行则 ⚠️ 待真机确认） |
| 自启守护 guard.ps1 | 开启「登录自启守护」后重启登录、启动游戏 | ⚠️ 待真机确认 |

---

## 8. 性能预算

| 指标 | 目标 | 实测 / 设计 |
|---|---|---|
| exe 体积 | ≤ 3.5 MB | 3.06 MB |
| 空闲 CPU | ≤ 1% 单核 | ~0.5%（1 fps 重绘） |
| 空闲工作集 | ≤ 200 MB | ~154 MB（egui + 系统字体） |
| 后台线程 | 仅 1 个 1.2s 轮询 | 状态不变不重绘、不弹窗、不写盘 |
| 首页采样 | 1 次/秒，只读 API | 不保存历史 |
| 网络 | 默认 0 | 仅手动检查更新 |

---

## 9. 扩展指南

- **新增游戏**：界面「游戏优化 → 新建配置」，或编辑 `games.json` 添加 `GameEntry`；`preload` 支持相对路径与 `%LOCALAPPDATA%` 等环境变量。
- **新增图标**：`src/icons.rs` 定义 `static NAME: &[&[Pos2]]` 并加入 `draw` 的 `match`。
- **新增语言**：在 `app.rs` 扩展 `Lang` 与 `t()` 的三元文案；核心层返回结构化结果无需改动。
- **新增系统项**：在 `Config` 增加开关字段 → `core::Config::on` 映射 → `apply_system_opt` 增加步骤、备份脚本记录原值、`rollback_system_opt` 恢复 → 界面在系统优化页加 `ui_toggle_row` 与概览 chip。
- **新增主题色**：`ACCENTS` 数组追加 RGB 即可。

---

## 10. 版本记录

### v1.1.1

- 新增：检查更新结果弹窗——线上版本与当前一致时提示「当前就是最新版本」；有新版本时不再跳浏览器，直接下载 `FoxBoost.exe` 附件、校验 MZ 头与体积，由隐藏 PowerShell 脚本在退出后替换并自动重启。
- 新增：下载进度弹窗（进度条 + 百分比 / MB）；失败可「重试」；无 Release 弹窗「暂无发布版本」；关闭弹窗后关于页卡片保留最近结果。
- 改进：`update.rs` 重写为通用 `get_stream`（HTTPS 通用 URL、跟随 GitHub 附件重定向、流式回调），白名单限定本仓库附件地址；新增 `update.log`。
- 改进：关于页隐私摘要与隐私条款补充「有新版本才下载更新包」「update.log」。

### v1.1.0

- 新增：中英双语界面（`Config.lang`，首次按系统语言自动选择，侧栏底部切换）。
- 新增：浅色 / 深色主题跟随系统（`Config.theme = auto`，1.5s 轮询 `AppsUseLightTheme`；自定义页可手动指定）。
- 新增：检查更新（WinHTTP 读取 GitHub Releases 最新版本、语义版本比较、前往下载）。
- 新增：开发文档（中 / 英）与 Mermaid 流程图版阅读文档。
- 改进：侧栏顶部只保留头像与项目名；全站文案精简重写；底栏状态提示与按钮本地化。
- 改进：根目录由硬编码改为 exe 同目录（绿色便携）；Logo 编译期内嵌。
- 改进：核心改为返回结构化状态 / `Result`；提权脚本改用 UTF-16LE Base64 并透传退出码；日志统一 ASCII。
- 改进：清理 6 张冗余 Logo、旧说明文档、空目录与未使用图标 / 字段；exe 3.13 MB → 3.06 MB。

### v1.0.0

- 初版：6 页界面、只读预热 / 进程优先级 / 后台降权、VBS / Defender / 启动项 / Nahimic 系统项与回滚、登录自启守护、首页性能仪表台、固定右下角操作栏、弹簧动效、按需 Lucide 图标。

---

## 11. 第三方许可

| 组件 | 许可 |
|---|---|
| egui / eframe | MIT OR Apache-2.0 |
| Lucide Icons（仅内嵌所需 path） | ISC License |
| serde / serde_json / image 等 Rust crates | MIT / Apache-2.0 |
| ZeroHook（参考合规设计方法论，未复制代码） | GPL-3.0 |
