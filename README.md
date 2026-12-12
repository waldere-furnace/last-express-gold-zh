# The Last Express Gold Edition 简体中文补丁

**Windows Steam 版 · v1.0.0 · AI 汉化 + 人工校验**

## [点这里下载简体中文补丁（ZIP，约 74 MB）](https://github.com/waldere-furnace/last-express-gold-zh/releases/download/v1.0.0/LastExpress-Gold-ZH-v1.0.0.zip)

只需下载 `LastExpress-Gold-ZH-v1.0.0.zip` 这一个文件。右键点击压缩包，选择「全部解压」，再按下面的步骤安装。

如果在下载页看到 `SHA256SUMS.txt` 和 `Source code`，都可以跳过。前者用来检查文件是否下载完整，后者是源码包。

[查看游戏内截图和版本说明](https://github.com/waldere-furnace/last-express-gold-zh/releases/tag/v1.0.0)

## 怎么安装

先退出游戏，预留约 3 GB 空间。安装时会用到两个文件夹，建议都开着。

1. **打开游戏文件夹。** 在 Steam 库里右键点击游戏，选择「管理 → 浏览本地文件」。看到 `TheLastExpressSteam.exe` 就找对了。先别关这个窗口，等会儿要复制它的地址。
2. **打开解压后的补丁文件夹。** 找到 `Install.ps1`，按 `Ctrl + L` 选中窗口顶部的地址栏，输入 `powershell`，按回车。会弹出一个命令窗口。
3. **复制下面这一整行**，粘贴到命令窗口里，按回车。整行照抄就行，无需修改。

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\Install.ps1 -GameRoot (Read-Host '请粘贴游戏文件夹路径，然后按回车')
```

4. **粘贴游戏文件夹的地址。** 看到提示后，切回第 1 步打开的游戏文件夹，按 `Ctrl + L` 选中地址，再按 `Ctrl + C` 复制。回到命令窗口，按 `Ctrl + V` 粘贴，按回车。
5. **从 Steam 正常启动游戏。** 等窗口显示 `Chinese patch v1.0.0 installed`，就可以关掉窗口了。进入游戏后，语言选 **English**，并**开启字幕**。汉化使用英文选项，菜单里不会多出「简体中文」。

安装前会自动检查游戏版本并备份原文件。请保留解压后的补丁文件夹和游戏目录里的 `.tle-zh-pilot-backup`，恢复原版时会用到。

## 怎么恢复原版

退出游戏，按上面第 2 步在补丁文件夹里打开 PowerShell。这次复制下面这行，按回车后，再按第 4 步粘贴游戏文件夹的地址。

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\Restore.ps1 -GameRoot (Read-Host '请粘贴游戏文件夹路径，然后按回车')
```

看到 `Restore finished` 就恢复好了。安装和恢复都不会改动游戏存档。

## 汉化了哪些内容

- 菜单、教程、人物档案、游戏提示、剧情字幕、报纸、信件等可阅读道具，以及片尾文字卡。界面和字幕用宋体，纸面正文主要用仿宋。
- 补上了许多原版没有字幕的英语对白。新增字幕保留了卡思的语言限制，只覆盖英、法、俄、德语。遇到卡思听不懂的语言时，仍可能没有字幕。
- AI 协助转写、初译和排版。人工润色了道具正文、校对了关键段落，也通关检查过实际显示效果。少量对白和支线还没逐句听校。

## 常见问题

**安装时出现红字，怎么办？**  
先确认游戏已经关闭，并检查两个位置。打开 PowerShell 的文件夹里应该有 `Install.ps1`，按提示粘贴的地址里应该有 `TheLastExpressSteam.exe`。如果仍提示文件不兼容，可能是游戏更新过或装过其他补丁。装过旧测试版的玩家，请先用旧版自带的恢复脚本还原游戏。

**画面超出屏幕怎么办？**  
右键点击 `TheLastExpressSteam.exe`，打开「属性 → 兼容性 → 更改高 DPI 设置」，尝试调整高 DPI 缩放选项。纸面小字放大后可能仍有锯齿。

**遇到错译或漏字幕，去哪里反馈？**  
可以在[这里反馈](https://github.com/waldere-furnace/last-express-gold-zh/issues)，请附上章节、人物或前后几句台词，方便定位。

<details>
<summary>如何检查下载是否完整（可选）</summary>

如果担心压缩包损坏，可以下载[校验文件 SHA256SUMS.txt](https://github.com/waldere-furnace/last-express-gold-zh/releases/download/v1.0.0/SHA256SUMS.txt)，用记事本打开。然后打开存放原始 ZIP 压缩包的文件夹，在地址栏输入 `powershell`，按回车，再运行下面这行。

```powershell
Get-FileHash .\LastExpress-Gold-ZH-v1.0.0.zip -Algorithm SHA256
```

把结果中 `Hash` 一栏的长串字母和数字，与记事本里文件名前的那一串对照。大小写可以忽略。如果内容不同，请先别安装，重新下载补丁。

</details>

## 版本与致谢

适用于 Windows Steam 版（App ID 252710，已验证 build 911634）。v1.0.0 修复了章节标题逐字出现时可能乱码的问题，修复已通过离线测试，动画效果仍待游戏内复核。

英语对白转写与时间轴参考了 egrechnikov 的[社区英文字幕补完](https://steamcommunity.com/app/252710/discussions/0/487877107137426043/)，在此致谢。

本补丁为非官方同人项目，需要自备 Steam 版游戏。游戏与美术版权归原权利方。
