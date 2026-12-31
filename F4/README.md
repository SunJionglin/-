# Fallout 4 存档归档（F4）

> 2026-12-31 新增：MO2 整合包 `Author-Ultra-Clean` / `Author-High-Clean` 等配置的存档快照已归档到 [`MO2-2026-12-31/`](MO2-2026-12-31/README.md)，共 50 个 `.fos` / `.f4se` 文件、166,290,643 字节，含当前进度与历史备份。下文描述的是更早的 2026-12-24 普通安装旧档，保持原样未覆盖。

本文件夹保存了本机 Fallout 4（辐射 4）的 4 个存档槽位，共 8 个文件，合计 22,911,666 字节。每个槽位由成对的 `.fos` 与 `.f4se` 文件组成。

- 游戏目录：`D:\Study\F4`
- 存档原位置：`C:\Users\Sunset\Documents\My Games\Fallout4\Saves`
- 归档位置：`D:\Study\杂\存档\F4`
- 备份日期：2026-12-26
- 存档生成日期：2026-12-24（下表为 UTC+8 本地时间）

> 只提取了真正的存档文件（`.fos` 与对应的 `.f4se` 协同存档）；没有复制游戏本体、Mod、个人设置或运行日志。8 个文件均已从原位置移出，原目录中不再保留这些存档。

## 存档清单

| 槽位 | 文件名中的位置标识 | `.fos` 大小 | `.f4se` 大小 | 最后修改时间（UTC+8） |
| --- | --- | ---: | ---: | --- |
| Autosave1（自动存档 1） | Vault111Cryo | 5,857,110 B | 5,915 B | 2026-12-24 17:26:31 |
| Autosave2（自动存档 2） | Commonwealth | 6,065,722 B | 6,016 B | 2026-12-24 17:54:59 |
| Autosave3（自动存档 3） | Commonwealth | 5,999,241 B | 6,016 B | 2026-12-24 18:04:30 |
| Save1（手动存档 1） | Vault111Cryo | 4,965,731 B | 5,915 B | 2026-12-24 17:27:44 |

完整文件名、大小和校验值见 [`SHA256SUMS.txt`](SHA256SUMS.txt)。

## 文件说明

- **`.fos`**：Fallout 4 本体存档，保存角色进度、物品、任务等游戏状态。
- **`.f4se`**：Fallout 4 Script Extender（F4SE）协同存档，保存依赖 F4SE 的 Mod 附加数据。它与同名的 `.fos` 必须成对使用，不要单独改名或删除。

## 如何恢复

1. 退出游戏。
2. 先备份现有的 `%USERPROFILE%\Documents\My Games\Fallout4\Saves` 文件夹。
3. 把本仓库中的全部 `.fos` 和 `.f4se` 文件复制到 `%USERPROFILE%\Documents\My Games\Fallout4\Saves`，保留原文件名。
4. 建议在与存档匹配的游戏版本、整合包/Mod 列表及 F4SE 环境中启动游戏并读档。若缺少对应 Mod，可能出现读档失败、物品丢失或脚本状态异常。
5. 读档前可在游戏内存档菜单中选择对应的 `Autosave1`、`Autosave2`、`Autosave3` 或 `Save1`。

## 完整性校验

- **Windows PowerShell**：把 [`SHA256SUMS.txt`](SHA256SUMS.txt) 中每行的哈希与 `Get-FileHash <文件名> -Algorithm SHA256` 的结果逐一比较。
- **Linux / Git Bash**：在仓库目录执行 `sha256sum -c SHA256SUMS.txt`。

所有归档文件在移出原位置前都与原始存档做过 SHA-256 比对，结果一致。

## 备注

- 存档来自已安装 F4SE 和 Mod 的 Fallout 4，仅备份存档数据不能复原 Mod 内容本身。
- 请勿将本文件夹中的存档用于商业用途；游戏及相关内容的权利归其各自权利人所有。
