# 剑星 / Stellar Blade（SBE）存档快照

本目录保存的是从 `D:\Study\SBE` 配套运行环境中取出的游戏存档，仅包含玩家存档及其伴生文件，不含游戏本体、Mod 二进制或启动器。

## 来源与时间

- 快照日期：2026-12-31（UTC+8），在删除游戏之前复制并完成校验。
- 原存档根目录：`%LOCALAPPDATA%\SB\Saved\SaveGames\76561197960285355`（本机即 `C:\Users\Sunset\AppData\Local\SB\Saved\SaveGames\76561197960285355`）。
- 存档账号 ID：`76561197960285355`（与游戏内 `configs.user.ini` 的 `account_steamid` 一致）。
- 游戏 Steam AppID：`3489700`。
- 本快照归档了 `SaveGames\76561197960285355` 的完整内容：**17 个文件、6,079,210 字节**。校验清单见同目录 `SHA256SUMS.txt`（17 行，路径相对于本目录）。

## 内容说明

| 类别 | 相对路径 / 文件 | 说明 |
| --- | --- | --- |
| 主进度 | `SaveGames/76561197960285355/StellarBladeSave01.sav` | 2,276,042 字节，最后写入 **2026-12-31 19:55:42**；最新主存档。 |
| 早期进度 | `SaveGames/76561197960285355/StellarBladeSave00.sav` | 615,304 字节，最后写入 2026-12-28 19:11:02。 |
| 设置存档 | `SaveGames/76561197960285355/StellarBladeSetting.sav` | 127,027 字节，最后写入 2026-12-31 19:32:39。 |
| 游戏自动备份 | `SaveGames/76561197960285355/Backup/` | `StellarBladeSave00_Old.sav`、`StellarBladeSave01_Old.sav`、`StellarBladeSetting_Old.sav` 三个文件，原样保留。 |
| Mod 生成的 `.sav` | 同一账号目录下其余 11 个 `.sav` | 包括 `CNSWeaponCarry`、`DefSlot`、`LA Skills`、`LEMI21_*`、`LemiMenu2_Body`、`LM2_BodyPreset_*`、`ModSettingV4.19`、`yequmod_*` 等，全部随目录保留。 |

`D:\Study\杂\Mod` 中的三个流川剑星整合包/可替换模组是 Mod，不是存档，未纳入本仓库；存档中带 Mod 名称的 `.sav` 只是对应 Mod 的槽位或设置数据，恢复后仍需自行准备匹配版本的 Mod 环境。

## 恢复

1. 完全退出游戏。
2. 备份当前 `%LOCALAPPDATA%\SB\Saved\SaveGames\76561197960285355`。
3. 将本仓库 `StellarBlade\SaveGames\76561197960285355` 整个文件夹复制回 `%LOCALAPPDATA%\SB\Saved\SaveGames\`，保持目录结构不变，尤其不要漏掉 `Backup` 子目录。
4. 启动游戏检查存档列表。旧版游戏、不同整合包或不同账号 ID 可能不兼容；先确认目标环境使用的 ID。

## 校验

在本目录通过清单逐个核对存档（路径分隔符按 Windows 处理）：

```powershell
Get-Content .\SHA256SUMS.txt -Encoding UTF8 | ForEach-Object {
    $hash, $rel = $_ -split '  ', 2
    $actual = (Get-FileHash -Algorithm SHA256 -LiteralPath ($rel -replace '/', '\')).Hash.ToLower()
    "{0}  {1}" -f ($(if ($actual -eq $hash) {'OK'} else {'FAIL'}), $rel)
}
```
