---
title: "把文稿变成自己的声音：我在 Mac 上搭了一套本地 AI 旁白流程"
date: 2026-11-28
permalink: /posts/2026/11/local-ai-narration-on-mac/
excerpt: "用 Qwen3-TTS 在 Apple Silicon Mac 本地生成中英日旁白，导出 WAV 后在 iMovie 剪辑。"
tags:
  - AI
  - Text-to-Speech
  - Video Production
---

做机构研究（Institutional Research，IR）方法、AI 和职业发展的分享时，我有时会把同一份内容做成英文、中文和日文版。即使三份稿子讲的是同一件事，读出来的长度也常常不同。比如，解释调查回应率和回应者构成时，三种语言都需要讲清楚这个区别，但在哪儿停顿、哪一句该讲慢一点，可以各有自己的节奏。

我想把配音这一步变得简单些：保存一段自己的声音，以后贴新稿，就能生成一条可以放进 iMovie 的旁白。为此我做了一个在 Apple Silicon Mac 上运行的「旁白工作台」。

## 第一次准备声音样本

我用的模型是 Qwen3-TTS Base，通过 MLX Audio 在 Mac 本地运行。首次启动需要联网下载依赖，首次生成还需要下载模型。网页是本机程序的界面，日常配音不用订阅 ChatGPT 或 HeyGen。

准备一段约 5–10 秒的清晰录音，并写下录音里实际说的话。可以用手机录一段，也可以从以前的真人视频里截取。挑一段没有背景音乐、没有别人插话、语调接近平时讲解的声音。

我手头已经有一条 HeyGen 数字人短视频，所以从下载的 MP4 里取了约 6 秒音轨，作为参考样本。以前做过数字人、手里已经有合成音频的读者也可以这样试。如果在意最终效果是否像自己，建议用真人原录音做主样本，再用合成音做对照。模型会参考样本里的音色和说话方式，两份样本值得用同一句新台词比较。

## 以后每次只贴新稿

1. 在终端运行 `bash StartNarrationStudio.command`，浏览器就会打开工作台。
2. 第一次选录音或视频，填入样本原话，点击「保存声音样本」。
3. 在主输入框粘贴要读的新文稿，选语言，点击「生成 WAV」。长稿用空行分段。
4. 试听一段，确认人名、专业术语和数字读得顺，再生成整篇。

例如，一段解释问卷结果的英文旁白可以从这里开始：

> The response rate went up this year. Before we interpret that change, let’s look at who answered the survey.

我会先用这种短句检查 *response rate* 一类术语的发音，以及句子之间的停顿。跨语言时也要各试听一次。同一份样本可以用来生成三种语言，音色接近和发音自然需要分别判断。

## 为什么导出 WAV，再放进 iMovie？

我把 WAV 当作剪辑母版。工作台输出的是未压缩 PCM WAV，方便试听、剪掉多余停顿、调整音量，也避免在剪辑前先做一次 MP3 有损压缩。WAV 文件大一些，但纯旁白通常很容易管理。我保留工作台原始导出的 WAV，不必先把它转换成别的格式。

在 iMovie 里，我先导入 WAV，再把它拖到对应画面下方。每种语言按自己的旁白节奏摆放图表、标题或过场。需要重复使用的数字人小窗可以保留为独立的无声视频，换旁白时就只替换音轨。

## 代码和安装说明

项目已发布在 GitHub，欢迎下载试用。[Narration Studio](https://github.com/ZhouLinli/narration-studio)。中英文 README 都包含安装、录音样本配置和 WAV 导出步骤。代码不附带个人录音，使用时在本机选取自己的样本。

- [Qwen3-TTS](https://github.com/QwenLM/Qwen3-TTS)
- [MLX Audio](https://github.com/Neywa-Labs/mlx-audio)
- [Apple 的 iMovie 导入说明](https://support.apple.com/guide/imovie/mov6fa10197d/mac)
