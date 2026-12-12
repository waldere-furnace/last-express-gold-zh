# The Last Express Gold Edition 简体中文补丁

**v1.0.0 · AI 汉化 + 人工校验**

面向 Windows Steam 版《The Last Express Gold Edition》（App ID 252710，已验证 build 911634）。涵盖界面、教程、人物档案、提示、剧情字幕、可阅读文书、报纸和片尾文字卡。界面与字幕使用宋体，纸面正文主要使用仿宋。

AI 协助转写、初译和排版。人工润色道具正文、校对关键段落，并通关验收了实际显示。少量对白和支线未逐句人工听校。新增字幕保留原作的语言限制，补英、法、俄、德语对白。游戏语言仍须选 **English**，字幕须开启。

英语对白转写与时间轴参考了 egrechnikov 的社区补完。 [原帖 Unofficial English subtitles](https://steamcommunity.com/app/252710/discussions/0/487877107137426043/)

## 下载与校验

从本仓库的 **Releases** 下载 `LastExpress-Gold-ZH-v1.0.0.zip` 和 `SHA256SUMS.txt`。在 PowerShell 中核对下载包的 SHA-256：

```powershell
Get-FileHash .\LastExpress-Gold-ZH-v1.0.0.zip -Algorithm SHA256
```

输出应与 `SHA256SUMS.txt` 第一项一致。安装脚本会再校验游戏原件和重建后的文件。安装包使用本机 Steam 游戏文件生成修改后的游戏资源，并保留原件备份。补丁为非官方同人项目，游戏与美术版权归原权利方。

## 安装

1. 在 Steam 库中右键游戏，选择 **管理 → 浏览本地文件**。记下包含 `TheLastExpressSteam.exe` 的 `LastExpress` 目录，然后退出游戏。
2. 完整解压补丁。在解压目录打开 PowerShell，把下列例子中的路径换成自己的游戏目录。建议预留约 3 GB 可用空间。

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\Install.ps1 -GameRoot 'X:\SteamLibrary\steamapps\common\LastExpress' -CheckOnly
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\Install.ps1 -GameRoot 'X:\SteamLibrary\steamapps\common\LastExpress'
```

第一条命令仅检查兼容性。第二条在同一进程级执行策略下安装，原始文件备份到游戏目录的 `.tle-zh-pilot-backup`。角色档案的文本合并会保留解锁状态，安装器不读写存档。

## 恢复

退出游戏，在解压目录运行下列命令，并换成自己的游戏目录：

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\Restore.ps1 -GameRoot 'X:\SteamLibrary\steamapps\common\LastExpress'
```

如果游戏版本更新、Steam 校验文件或其他补丁改变了目标文件，安装器会检查差异并报告不兼容。旧测试版可以先用原安装包的恢复脚本回到原版，再安装此包。

## 已知显示问题

- 游戏内受原始素材分辨率限制，放大后的纸面小字可能出现锯齿。
- 本版修复了章节线路标题逐字出现时的 UTF-8 截断。修复通过离线校验，游戏内动画待复核。
- 全屏超出屏幕时，可以检查游戏 EXE 的 **属性 → 兼容性 → 更改高 DPI 设置**。显示结果取决于系统缩放设置。

发现错译、缺字或漏字幕时，可在 Issues 提交场景、章节或台词片段。
