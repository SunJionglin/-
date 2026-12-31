# 游戏存档仓库 / Save Archive

这是 `SunJionglin` 的跨游戏存档离线仓库。本 README 是仓库的总说明书；各游戏文件夹中原有的 `说明.txt`、`README.md` 和 `SHA256SUMS.txt` 保留作历史记录。

- 仓库地址：`git@github.com:SunJionglin/-.git`
- HTTPS 等价地址：`https://github.com/SunJionglin/-.git`
- 本机工作副本：`D:\Study\杂\存档`
- 默认分支：`main`
- 维护原则：**只归档存档、运行所必需的存档伴生文件和说明书；不归档游戏本体、Mod 二进制、启动器或登录凭据。**

> 安全提示：该仓库可为公开仓库，游戏存档可能包含角色名、平台账号或存档 ID。不要往仓库写入密码、Token、私钥、浏览器数据或 Mod 管理器登录状态。恢复存档前先退出对应游戏，并备份当时的现档。

## 一、仓库内容速查

| 目录 | 游戏 | 归档内容 | Git 收录 | 主要恢复目标 |
| --- | --- | --- | --- | --- |
| `Crimson Desert/` | 红色沙漠 | 多个时间点的角色存档快照 | 是（仅存档快照） | `%LOCALAPPDATA%\Pearl Abyss\CD\save` |
| `HSSM/` | 红色沙漠（旧版原始归档） | 2026-09-18 前后的旧版存档及输入/引擎设置 | 是 | 同上；新版/旧版根 ID 见下文 |
| `DD2/` | 龙之信条 2 | RUNE 模拟器存档目录的完整镜像 | 是 | `C:\Users\Public\Documents\Steam\RUNE\2054970` |
| `DL2/` | 消逝的光芒 2 | Goldberg 版 `remote`、`stats`、成就和配置 | 是 | `%APPDATA%\Goldberg SteamEmu Saves\534380` |
| `F4/` | 辐射 4 | 2026-12-24 普通安装旧档 4 槽位；2026-12-31 新增 MO2 整合包 50 个 `.fos` + `.f4se` 成对存档（位于 `F4/MO2-2026-12-31/`） | 是（仅存档） | 旧档：`%USERPROFILE%\Documents\My Games\Fallout4\Saves`；MO2：对应配置的 `saves` 目录 |
| `StellarBlade/` | 剑星（Stellar Blade / SBE） | 2026-12-31 账号 `76561197960285355` 的完整 `SaveGames` 存档目录，17 个 `.sav` | 是（仅存档） | `%LOCALAPPDATA%\SB\Saved\SaveGames\76561197960285355` |
| `最后生还者/` | 最后生还者 | `savedata/SAVEFILE*` 共 10 组 | 是 | 对应安装版本的 `savedata` 目录（先确认版本与路径） |
| `MC/` | Minecraft | **最新可玩世界**：Closing Song 1.6.8 的 `OnePeace`（91.21 MiB）；另有三个版本的旧世界仅本地保留 | **最新世界：是**；大型/旧世界：否 | 对应启动器版本的 `saves` 目录 |

根目录的 `SHA256SUMS.txt` 记录 Git 已收录文件的 SHA-256；`F4/SHA256SUMS.txt` 是原 F4 文件夹自带的局部清单，两者可以互相复核。

## 二、新电脑 / 新目录取回仓库

优先用 SSH（本机已配置 GitHub SSH Key 时）：

```powershell
git clone git@github.com:SunJionglin/-.git "D:\Study\杂\存档"
```

若当前网络拒绝 SSH 22 端口，可改用 HTTPS（浏览器登录或 Git Credential Manager 认证）：

```powershell
git clone https://github.com/SunJionglin/-.git "D:\Study\杂\存档"
```

仓库只是存档副本，不会自动安装游戏。恢复前请先确认游戏版本、账号/模拟器 ID、整合包与 Mod 列表匹配。

## 三、各游戏归档与恢复说明

### 1. Crimson Desert（红色沙漠）

游戏运行存档根目录：

```text
C:\Users\Sunset\AppData\Local\Pearl Abyss\CD\save\
```

新版（当前 2.07.x）在 `save\19627` 下读写；早期版本/早期拷贝曾使用 `save\764150310`。**恢复时先看当前游戏实际使用的是哪个账号根目录，不要把两套根 ID 混在一起。**

#### 已归档的快照

| 本仓库路径 | 内容 | 说明 |
| --- | --- | --- |
| `HSSM/` | `save\19627`、`initialize_input.save`、`inputPresetA.save`、`user_engine_config.xml`、`user_input.save` 等 | 原始旧版归档；18 个文件，约 11.0 MiB，角色数据最后写入约 2026-09-18。 |
| `Crimson Desert/save/` | `764150310/` + 顶层输入/引擎设置文件 | 早期运行根的完整存档快照（约 12.9 MiB）；不要误当作当前 19627 进度。 |
| `Crimson Desert/save-764150310-December-20261226/` | `764150310/` 的 12 月进度快照，目录内含 `slot*`、`lobby.save`、`save.save` 等 | 2026-12-26 备份的 12 月进度（角色槽最后写入约 2026-12-24）。 |
| `Crimson Desert/save-19627-before-HSSM-20261226-234737/` | `19627/` | 切换到新版后、覆盖为 HSSM 旧档之前的 12 月现档安全备份；若要恢复 12 月进度，通常选这一份。 |
| `Crimson Desert/save-19627-HSSM-state-before-Dec-restore-20261227-000006/` | `19627/` | 2026-12-27 00:00 覆盖恢复前，对当时 `19627` 状态留存的备份。 |

说明：

- 2026-12-27 实际恢复时，`D:\Study\杂\存档\HSSM` 的旧档被覆盖到本机运行目录 `...\CD\save\19627`。本仓库提交的是离线存档副本，**不会在你启动游戏时自动同步**；游戏新产生的进度需要手动复制回本仓库并提交。
- `Crimson Desert/mod-backups/`（干净的 `bin64`、DMM 运行备份）和 `Crimson Desert/modpack-2.07.03-staging/`（第三方整合包暂存）约 2 GiB，不是游戏存档，且可能含 Mod 管理器登录态，已由 `.gitignore` 排除，只在原电脑保留。
- 不要恢复 `bin64\userdata\...\94021892990` 那类十六进制 token 到 `slot*`；它不是角色存档。

#### 恢复某个 Crimson Desert 快照

1. 完全退出 Crimson Desert，并确认 DMM/游戏进程已结束。
2. 备份当前运行目录 `...\CD\save\19627`（或旧版本的 `764150310`）。
3. 清空目标账号目录内旧的 `slot*` 等角色文件（**不要删除整个 `save` 顶层**，除非该快照原本就包含顶层配置）。
4. 选定一个快照目录，把其中的 `19627\*` 复制到 `...\CD\save\19627\`；若恢复 `764150310` 快照，则对应复制到 `...\CD\save\764150310\`。
5. 若快照顶层还带 `initialize_input.save`、`inputPresetA.save`、`user_engine_config.xml`、`user_input.save`，按原相对位置放回 `save\` 顶层（这些是控制/引擎设置，不属于任何角色槽）。
6. 启动游戏检查存档列表与角色进度。不同游戏版本/Mod 环境不保证完全兼容。

### 2. HSSM（红色沙漠旧档）

`HSSM/save/` 是 2026-09-18 前后的旧进度包。`HSSM` 下 `19627` 与 Crimson Desert 新版当前账号 ID 相同；这也是 2026-12-27 用来覆盖 `...\CD\save\19627` 的来源。若想回滚到覆盖前的新档，请改用上一节的 `save-19627-before-HSSM-20261226-234737`。

### 3. DD2（龙之信条 2）

- 原位置：`C:\Users\Public\Documents\Steam\RUNE\2054970`
- 归档：`DD2/2054970`，是原位置的完整镜像（含 `remote`、`local`、`achievements.ini`、`filemappings.ini` 和原有 `_backup_*` 子目录）。
- 快照时间：2026-12-26 20:55（UTC+8）；最新主存档写入约 20:54。
- 恢复：退出游戏 → 备份现有 `2054970` 目录 → 将本仓库 `DD2/2054970` 的内容复制回原路径 → 启动游戏。
- 定向说明见 `DD2/存档说明.txt`。

### 4. DL2（消逝的光芒 2 / Goldberg 存档）

- 模拟器存档来源：`%APPDATA%\Goldberg SteamEmu Saves\534380`
- 归档要点：`remote/out/save/save_main_0.sav` 是主存档，`save_main_0_chp000.sbk` 是检查点备份，`remote/out/profiles/default.pro` 是玩家档案；`achievements.json`、`stats/` 是模拟器成就记录。
- 迁移到 Steam 正版：原安装中有 `D:\Study\Dying Light 2\QuickSaveTool\迁移存档到Steam.bat`；手动可用 `migrate_to_steam.py --source "D:\Study\存档\DL2\remote\out"`（路径以实际脚本/目录为准）。
- 这份副本是 2026-12-11 12:15 在游戏未运行时复制的，详见 `DL2/存档说明.txt`。

### 5. F4（辐射 4）

- 原位置：`%USERPROFILE%\Documents\My Games\Fallout4\Saves`
- 2026-12-24 旧档归档在 `F4/` 顶层：4 个槽位、8 个文件（`Autosave1`、`Autosave2`、`Autosave3`、`Save1`），约 22.9 MB。
- 2026-12-31 新增 `F4/MO2-2026-12-31/`：来自 `D:\Study\Fallout4RadBasePack` 的 MO2 配置存档及历史存档备份，共 50 个文件、166,290,643 字节。当前使用配置为 `Author-Ultra-Clean`，最新进度为 2026-12-30 21:09:24 的 `Autosave1`；同时保留 `Author-High-Clean` 与 12 月 27 日历史备份。
- `.fos` 是本体的角色进度，同名 `.f4se` 是 F4SE 协同数据；**必须成对保留、成对恢复**。
- 恢复：退出游戏和 MO2 → 备份当前存档 → 旧档把 `.fos` 与 `.f4se` 复制到 `%USERPROFILE%\Documents\My Games\Fallout4\Saves`；MO2 快照则按 `F4/MO2-2026-12-31/README.md` 复制回对应配置的 `saves` 目录 → 用匹配的整合包/F4SE 版本启动。两套存档角色 ID 不同，不要混用。
- 旧档清单见 `F4/README.md` 和 `F4/SHA256SUMS.txt`；新快照清单见 `F4/MO2-2026-12-31/SHA256SUMS.txt`。

### 6. StellarBlade（剑星 / SBE）

- 原位置：`%LOCALAPPDATA%\SB\Saved\SaveGames\76561197960285355`；账号 ID 为 `76561197960285355`，游戏 Steam AppID 为 `3489700`。
- 归档：`StellarBlade/SaveGames/76561197960285355/`，是原账号目录的完整镜像，共 17 个 `.sav`、6,079,210 字节。包含 `StellarBladeSave00.sav`、最新的 `StellarBladeSave01.sav`（最后写入 2026-12-31 19:55:42）、`StellarBladeSetting.sav`、`Backup/` 下三个自动备份，以及 11 个 Mod 槽位/设置存档。
- 恢复：退出游戏 → 备份现有账号目录 → 将 `StellarBlade/SaveGames/76561197960285355` 整个复制回 `%LOCALAPPDATA%\SB\Saved\SaveGames\` → 启动检查。带 Mod 名称的 `.sav` 需要匹配的 Mod 环境，Mod 二进制未归档。
- 说明与校验方法见 `StellarBlade/README.md` 和 `StellarBlade/SHA256SUMS.txt`。

### 7. 最后生还者

- 归档：`最后生还者/savedata/SAVEFILE00` … `SAVEFILE06`、`SAVEFILE0A`、`SAVEFILE0P`、`SAVEFILE5A`，共 10 组、30 个文件，约 38.2 MiB。
- 最后写入：2026-07-01。
- 原说明没有记录源路径；恢复前先确认本机游戏版本对应的 `savedata` 路径。操作时先备份现有目录，再整体复制相应 `SAVEFILE*` 文件夹，不要只挑其中一个文件。

### 8. MC（Minecraft 最新存档已上传；旧世界本地保留）

来源：`D:\Study\.minecraft\versions\<版本>\saves`，在清理旧 `.minecraft` 前按版本完整复制并做过哈希比对；详见 `MC/说明.txt`。

| 版本目录 | 下含世界 | 约大小 |
| --- | --- | ---: |
| `All the Mods 10 - ATM10` | `My` | 5270.97 MiB |
| `Closing Song1.6.8` | `OnePeace` | 91.21 MiB |
| `neoforge-21.1.265` | `新的世界`、`维度` | 715.11 MiB |
| `neoforge-26.3.0.64-beta` | `Demo_World`、`新的世界`、`新的世界 (1)` | 172.45 MiB |

**已上传的最新世界：** 读取各世界 `level.dat` 的 `Data.LastPlayed` 后比对，`Closing Song1.6.8\saves\OnePeace` 的最后游玩时间是 **2026-12-04 13:33:26**，晚于 ATM10 的 `My`（2026-12-03 17:22:01）及其他旧世界，是四个版本里最新的可玩存档。它共 177 个文件、91.21 MiB，单文件最大约 8.34 MiB，直接用普通 Git 完整入库（未使用 LFS）。

**大型/旧世界为什么不全部进 Git：** 四个版本的 MC 世界合计约 6.1 GiB，其中 ATM10 的 `My` 单独就约 5.2 GiB，远超 GitHub 普通仓库推荐容量及单文件限制，LFS 免费额度也不足以承载。因此仓库只上传了最新的 `MC/Closing Song1.6.8/saves/OnePeace/`；`All the Mods 10 - ATM10`、`neoforge-21.1.265`、`neoforge-26.3.0.64-beta` 三个本地目录被 `.gitignore` 排除，只留在原电脑 `D:\Study\杂\存档\MC\`。换电脑时若需要这些旧世界，请单独用移动硬盘/网盘复制对应版本的 `saves`。

**恢复 OnePeace：** 退出 Minecraft/PCL → 备份目标版本现有 `saves` → 将仓库中的 `MC/Closing Song1.6.8/saves/OnePeace/` 整个文件夹放回 PCL 使用的 `.minecraft\versions\Closing Song1.6.8\saves\` → 用该版本启动器配置进入存档。`session.lock` 与 `level.dat` 都在完整备份中；若恢复时游戏提示世界被占用，先确认已完全退出该游戏版本。

## 四、完整性校验

在仓库根目录，任选其一：

```powershell
# Git Bash / WSL
sha256sum -c SHA256SUMS.txt
```

```powershell
# PowerShell（校验已跟踪的普通文件；跳过被忽略的本地大文件）
Get-Content .\SHA256SUMS.txt -Encoding UTF8 | ForEach-Object {
    $hash, $rel = $_ -split '  ', 2
    $actual = (Get-FileHash -Algorithm SHA256 -LiteralPath $rel).Hash.ToLower()
    "{0}  {1}" -f ($(if ($actual -eq $hash) {'OK'} else {'FAIL'}), $rel)
}
```

根清单由 Git 已跟踪文件生成；它不校验被忽略的 MC 世界目录或本机 `Crimson Desert/mod-backups`。若移动设备/同步盘导致存档损坏，优先用清单定位。

## 五、更新与同步流程（维护者）

本机已经初始化 Git，`origin` 指向 GitHub HTTPS（这台机器 SSH 22 端口被拒），`github-ssh` 保留用户给出的 SSH 地址备将来使用。

```powershell
cd "D:\Study\杂\存档"
git status --short --branch
git add -A
git diff --cached --stat
git commit -m "backup: 说明本次新增/更新的游戏存档"
git push origin main
```

若要用 SSH：`git push github-ssh main`。

只提交实际变化的存档和说明。上传前务必用 `git status` 确认没有被 `.gitignore` 漏掉的缓存、Token、日志或大体积 Mod 文件。若 `SHA256SUMS.txt` 之外新增/修改了存档，请同步刷新清单后再提交。
