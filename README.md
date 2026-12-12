# The Last Express Gold Edition 简体中文补丁

| 存档管理 | 游戏提示 |
| :---: | :---: |
| ![存档管理](https://raw.githubusercontent.com/waldere-furnace/last-express-gold-zh/1bd2b539be9b919a03b90ad095d58d906c299e85/screenshots/save-management.jpg) | ![游戏提示](https://raw.githubusercontent.com/waldere-furnace/last-express-gold-zh/1bd2b539be9b919a03b90ad095d58d906c299e85/screenshots/in-game-hint.jpg) |
| **剧情对白** | **走廊对白** |
| ![剧情对白字幕](https://raw.githubusercontent.com/waldere-furnace/last-express-gold-zh/1bd2b539be9b919a03b90ad095d58d906c299e85/screenshots/dialogue-subtitles.jpg) | ![走廊对白字幕](https://raw.githubusercontent.com/waldere-furnace/last-express-gold-zh/1bd2b539be9b919a03b90ad095d58d906c299e85/screenshots/ambient-subtitles.jpg) |
| **人物档案** | **《火鸟》手稿** |
| ![马克斯的人物档案](https://raw.githubusercontent.com/waldere-furnace/last-express-gold-zh/1bd2b539be9b919a03b90ad095d58d906c299e85/screenshots/character-biography.jpg) | ![《火鸟》手稿](https://raw.githubusercontent.com/waldere-furnace/last-express-gold-zh/1bd2b539be9b919a03b90ad095d58d906c299e85/screenshots/firebird-manuscript.jpg) |
**Windows Steam 版 · v1.0.1 · AI 汉化 + 人工校验**

## [点这里下载一键安装版（ZIP，约 74 MB）](https://github.com/waldere-furnace/last-express-gold-zh/releases/download/v1.0.1/LastExpress-Gold-ZH-v1.0.1.zip)


## 怎么安装

1. 退出游戏，预留约 3 GB 空间。右键点击下载好的压缩包，选择 **全部解压**。
2. 打开解压后的文件夹，双击 **一键安装汉化.cmd**。安装程序会自动查找 Steam 游戏目录，检查文件并备份原版。请等到窗口显示 **安装成功** 再关闭。
3. 从 Steam 正常启动游戏。语言选 **English**，并**打开字幕**。汉化使用英文选项，语言列表里不会多出「简体中文」。

如果 Windows 隐藏了扩展名，双击「一键安装汉化」即可。请保留解压后的文件夹和游戏目录里的 `.tle-zh-pilot-backup` 备份。

**弹出文件夹选择框怎么办？** 自动查找没有找到游戏，或者找到了多个副本。在 Steam 库里右键游戏，选择「管理 → 浏览本地文件」，再在选择框里选中包含 `TheLastExpressSteam.exe` 的文件夹。

**怎么恢复原版？** 退出游戏，双击 **恢复原版.cmd**，按 **Y** 再按回车确认。安装和恢复都保留游戏存档与已解锁的人物档案。

**已装过 v1.0.0？** 汉化内容相同，能正常玩的朋友不用重装。这一版简化了安装和恢复流程，免去手动输入命令和修改路径的步骤。

[查看游戏内截图和版本说明](https://github.com/waldere-furnace/last-express-gold-zh/releases/latest)

## 汉化了哪些内容

- 菜单、教程、人物档案、游戏提示、剧情字幕、报纸、信件等可阅读道具，以及片尾文字卡。界面和字幕用宋体，纸面正文主要用仿宋。
- 补上了许多原版没有字幕的英语对白。新增字幕保留了卡思的语言限制，只覆盖英、法、俄、德语。遇到卡思听不懂的语言时，仍可能没有字幕。
- AI 协助转写、初译和排版。人工润色了道具正文、校对了关键段落，也通关检查过实际显示效果。少量对白和支线还没逐句听校。

## 常见问题

**安装提示未完成，怎么办？**  
先确认游戏已退出，补丁已完整解压，游戏所在磁盘空间足够。若提示游戏文件或备份与预期不符，请保留备份，记下报错并反馈。若装过早期测试版，请先用对应的恢复脚本还原。

**画面超出屏幕怎么办？**  
右键点击 `TheLastExpressSteam.exe`，打开「属性 → 兼容性 → 更改高 DPI 设置」，尝试调整高 DPI 缩放选项。纸面小字放大后可能仍有锯齿。

**遇到错译或漏字幕，去哪里反馈？**  
可以在[这里反馈](https://github.com/waldere-furnace/last-express-gold-zh/issues)，请附上章节、人物或前后几句台词，方便定位。

<details>
<summary>如何检查下载是否完整（可选）</summary>

如果担心压缩包损坏，可以下载[校验文件 SHA256SUMS.txt](https://github.com/waldere-furnace/last-express-gold-zh/releases/download/v1.0.1/SHA256SUMS.txt)，用记事本打开。然后打开存放原始 ZIP 压缩包的文件夹，在地址栏输入 `powershell`，按回车，再运行下面这行。

```powershell
Get-FileHash .\LastExpress-Gold-ZH-v1.0.1.zip -Algorithm SHA256
```

把结果中 `Hash` 一栏的长串字母和数字，与记事本里文件名前的那一串对照。大小写可以忽略。如果内容不同，请先别安装，重新下载补丁。

</details>

## 版本与致谢

适用于 Windows Steam 版（App ID 252710，已验证 build 911634）。章节标题乱码的修复通过了离线测试，游戏内动画仍待复核。

英语对白转写与时间轴参考了 egrechnikov 的[社区英文字幕补完](https://steamcommunity.com/app/252710/discussions/0/487877107137426043/)，在此致谢。

本补丁为非官方同人项目，需要自备 Steam 版游戏。游戏与美术版权归原权利方。
