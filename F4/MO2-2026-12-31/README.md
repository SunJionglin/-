# Fallout 4（MO2 整合包）存档快照

- 备份日期：2026-12-31
- 原安装位置：`D:\Study\Fallout4RadBasePack`
- 当前使用配置：`Author-Ultra-Clean`（来自 `FALLOUT4 DADI\ModOrganizer.ini` 的 `selected_profile`）
- 归档内容：仅 `.fos` 本体存档及同名 `.f4se` 协同存档，不含游戏本体、Mod、可执行文件或日志。
- 数量与体积：50 个文件，166,290,643 字节。所有文件均保留原相对路径，并已逐一与源文件做 SHA-256 比对，50/50 一致。

## 内容清单

| 原相对位置（均在 `D:\Study\Fallout4RadBasePack` 下） | 文件数 | 字节数 | 内容 |
| --- | ---: | ---: | --- |
| `FALLOUT4 DADI\profiles\Author-Ultra-Clean\saves` | 10 | 34,936,078 | 当前存档配置；含 12 月 27 日与 12 月 30 日进度，最新为 `Autosave1`（2026-12-30 21:09:24） |
| `FALLOUT4 DADI\profiles\Author-High-Clean\saves` | 10 | 36,334,171 | 高配作者配置下的 12 月 27 日进度 |
| `FALLOUT4 DADI\profiles\Default-2K\saves` | 2 | 5,248,322 | 仅整合包自带的起始 `Save1` |
| `FALLOUT4 DADI\profiles\低配选项-1K-低配置电脑究极救星\saves` | 2 | 5,248,322 | 同上，仅整合包自带起始存档 |
| `FALLOUT4 DADI\profiles\超低配选项-1K-核显电脑畅玩\saves` | 2 | 5,248,322 | 同上，仅整合包自带起始存档 |
| `FALLOUT4 DADI\profiles\超高配画质-2K-（环境全开）\saves` | 2 | 5,248,322 | 同上，仅整合包自带起始存档 |
| `FALLOUT4 DADI\profiles\高配画质-2k（只开放部分环境）\saves` | 2 | 5,248,322 | 同上，仅整合包自带起始存档 |
| `备份\存档-用户退出后-20261227-171658` | 10 | 34,304,721 | 12 月 27 日退出后的历史存档备份（含早期进度及起始档） |
| `备份\旧版Default存档-已弃用-20261227-1756` | 10 | 34,474,063 | 12 月 27 日切换配置前的历史存档（含早期进度及起始档） |

`.fos` 是角色进度，同名 `.f4se` 是 F4SE 协同存档，必须成对保留。`Save1_66E49487_..._20260102054242_1_2` 是整合包自带的起始档，在多个配置目录中内容重复，为保持目录原貌一并保留。

## 恢复

1. 先完全退出 Fallout 4 和 Mod Organizer 2。
2. 若恢复到 MO2 整合包，把 `FALLOUT4 DADI\profiles\Author-Ultra-Clean\saves\` 下的存档成对复制回对应配置的 `saves` 目录，再在 MO2 选择该配置；若恢复到普通安装，则复制到 `%USERPROFILE%\Documents\My Games\Fallout4\Saves`。历史进度可从另外两个带时间戳的目录中取用。
3. 尽量使用与原存档匹配的整合包、Mod 列表、游戏版本和 F4SE；缺少 Mod 可能导致读档失败或脚本数据异常。

本快照是 `F4\` 顶层 2026-12-24 旧存档（角色 ID `D0EB601B`）之外新增的 MO2 存档（角色 ID `66E49487`）。两套文件名不同，已分目录保留，恢复时不要混用。

## 校验

`SHA256SUMS.txt` 记录本快照全部 50 个存档文件的 SHA-256，路径相对于本目录。可在本目录用 `sha256sum -c SHA256SUMS.txt`，或用 PowerShell 读取清单后逐个执行 `Get-FileHash -Algorithm SHA256` 对照。
