# 中登快剪

把一段口播稿和几份录屏，剪成带配音、字幕和动效的教程。可以一键成片，也可以先挑镜头，再进剪辑台微调。

## [v19.0.0 · 100 人内测版](https://github.com/ZDStudio/zhongdengPC/releases/tag/v19.0.0-beta.1)

**需要个人内测码。** 本批内测码有效期至 2027 年 3 月 26 日 18:58（北京时间）。没有内测码请下载下方的个人免费版。请勿在公开反馈里填写激活码。

新增七类 22 个横屏动效、实时预览、90% 录屏聚焦和线 1 质检，导出时可查看进度和处理建议。

**[Mac 内测版 · Apple 芯片](https://github.com/ZDStudio/zhongdengPC/releases/download/v19.0.0-beta.1/Zhongdeng-QuickCut-19.0.0-macOS-arm64.dmg)**　｜　**[Windows 内测版 · x64](https://github.com/ZDStudio/zhongdengPC/releases/download/v19.0.0-beta.1/Zhongdeng-QuickCut-19.0.0-win32-x64.zip)**　｜　[校验文件](https://github.com/ZDStudio/zhongdengPC/releases/download/v19.0.0-beta.1/SHA256SUMS.txt)　｜　[启动说明与验证范围](https://github.com/ZDStudio/zhongdengPC/releases/tag/v19.0.0-beta.1)

Mac 版要求 macOS 15 或更高版本，采用本地签名，尚未通过 Apple 公证。Windows 版请完整解压，尚待实机验证。首次使用请运行包内的「启动与自检」脚本。

## 个人免费版

**[下载 Windows x64 免安装包 · v18.3.0 · 958 MiB](https://github.com/ZDStudio/zhongdengPC/releases/download/v18.3.0/Zhongdeng-QuickCut-18.3.0-win32-x64.zip)**　｜　[Windows 校验文件](https://github.com/ZDStudio/zhongdengPC/releases/download/v18.3.0/SHA256SUMS.txt)

**[下载 Mac 安装包 · v17.0.0 · 911 MiB](https://github.com/ZDStudio/zhongdengPC/releases/download/v17.0.0/Zhongdeng-QuickCut-17.0.0-macOS-arm64.dmg)**　｜　[Mac 版本与校验文件](https://github.com/ZDStudio/zhongdengPC/releases/tag/v17.0.0)　｜　[反馈问题](https://github.com/ZDStudio/zhongdengPC/issues)

个人免费下载使用。支持 Windows 10（22H2）或 Windows 11（x64），以及 Apple 芯片 Mac（M 系列，macOS 15 或更高版本）。

![中登快剪首页，已载入内置示例稿](./home.jpg)

## 先试做一条短视频

### Windows

1. 下载上方个人免费版的 Windows ZIP 文件，按下方[核对下载文件](#核对下载文件)的说明验证后完整解压。建议预留 4 GB 磁盘空间。
2. 打开解压后的「中登快剪」文件夹，双击 `中登快剪.exe`。如需桌面图标，运行 `创建桌面快捷方式.cmd`。
3. 点「试用示例稿 → 一键成片」。如需中文配音，请先在 Windows 设置中安装简体中文语音包。

### Mac

1. 下载上方个人免费版的 `.dmg` 文件。GitHub 自动生成的 Source code 压缩包只含本页资料。
2. 打开安装盘，把「中登快剪」拖到 **Applications（应用程序）**，等复制完成后推出安装盘。
3. 从「应用程序」启动。点「试用示例稿」，保留「自动配音 · 系统语音」，点「一键成片」。
4. 看完预览，选择「另存为 MP4」。需要单独的字幕文件时点「导出字幕」。

> **首次打开**　当前是本地签名版，尚未经 Apple 公证。若 macOS 提示无法验证开发者，请先核对发布账号及下方的 SHA-256。只有在确认来源且信任该版本时，才按 [Apple 官方说明](https://support.apple.com/zh-cn/guide/mac-help/mh40616/mac) 在「系统设置 → 隐私与安全性」中选择「仍要打开」。如系统报告恶意软件或文件损坏，请停止安装。

## 用自己的素材

| 想做什么 | 在哪里操作 |
| --- | --- |
| 做软件教程 | 选择「软件教程」，粘贴口播稿或导入 SRT，添加 MP4、MOV 或 Oil Studio 录屏。 |
| 先看每句话配什么画面 | 点击「先看分镜」，逐镜替换录屏片段、调整取景和隐私遮挡，或换动效。 |
| 参考喜欢的剪辑节奏 | 点击「拆解参考视频」，导入自己有权使用的视频，再把配方用于新稿。 |
| 使用自己录制的配音 | 选择「自带配音」，添加音频。也可以只导出字幕和无配音视频。 |
| 继续精修 | 在成片页进入剪辑台，调整时间线和字幕样式，再导出新版。 |

<details>
<summary>展开查看示例稿导出界面</summary>

![中登快剪 · 示例稿导出完成](./complete.jpg)

</details>

默认项目目录为「文稿 / 中登快剪」。左下角「设置」可修改存储位置、检查运行环境。安装包已包含渲染所需的主要运行组件，试用示例稿无需额外安装开发工具或配置私人音色。发布视频前，请复查录屏中的账号、聊天和其他私人信息。

## 核对下载文件

### Windows v18.3.0

在下载目录打开 PowerShell，运行以下命令，并与下方 SHA-256 比对。若不一致，请勿运行。

```powershell
Get-FileHash .\Zhongdeng-QuickCut-18.3.0-win32-x64.zip -Algorithm SHA256
```

`e44921249708367d5f703abc4d9e4f6eb6b6ca821aedb5daa73c6ec21276638f`

### Mac v17.0.0

本版安装包 `Zhongdeng-QuickCut-17.0.0-macOS-arm64.dmg` 的 SHA-256 为

```text
7da19147f3363eafcec7c12d24111e064c3d3ae9d2d9820b0f380f7dc8b77981
```

可以在「终端」输入 `shasum -a 256 `，留一个空格，将下载的 DMG 拖进窗口后按回车。输出的第一串数字和字母应与上方完全一致。

## 常见问题 FAQ

**视频里的「逐句审稿」在哪？**

出片前点「先看分镜」，逐句检查画面。出片后从成片页进入剪辑台，在时间轴选中要改的那一句，就能改字幕、换动效或调配音。

**怎么用自己的克隆音色或录音？**

已有克隆配置文件的，在左下角「设置」中找到「本机语音克隆配置」，选好文件，再回到配音选项选择「本机语音克隆」。已有录音的，直接选「自带配音（上传音频）」，拖入音频即可。

**Mac 首次打开提示「无法验证开发者」怎么办？**

先确认安装包来自 ZDStudio，按上方[核对下载文件](#核对下载文件)的步骤比对 SHA-256。只有结果完全一致且信任来源时，才按 [Apple 官方说明](https://support.apple.com/zh-cn/guide/mac-help/mh40616/mac) 在「系统设置 → 隐私与安全性」中选择「仍要打开」。校验不符、提示损坏或恶意软件时，请停止安装。

**支持 Windows 或 Intel Mac 吗？**

支持 Windows 10（22H2）和 Windows 11 的 x64 设备。Mac 版仅支持 Apple 芯片（M 系列），暂不支持 Intel Mac。

## 使用与反馈

本仓库用于分发 Windows 和 Mac 客户端、使用说明和校验信息。第三方软件、字体和示例素材沿用各自许可，详见 [组件与授权](./NOTICES.md) 及软件内「关于与授权」。组织使用前请核对 [Remotion 的许可条件](https://www.remotion.dev/docs/license/faq)。

[提交问题](https://github.com/ZDStudio/zhongdengPC/issues/new?template=feedback.md) 时，请写明 设备型号、系统版本、客户端版本和复现步骤。公开截图请先遮挡个人信息。

