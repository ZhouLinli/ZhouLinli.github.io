---
title: "Turning Scripts Into My Own Voice With Local AI on a Mac"
date: 2026-11-28
permalink: /posts/2026/11/local-ai-narration-on-mac/
excerpt: "Generate English, Mandarin Chinese, and Japanese narration locally on an Apple Silicon Mac, then edit the WAV in iMovie."
related: false
tags:
  - AI
  - Text-to-Speech
  - Video Production
---

I make videos about institutional research methods, AI, and professional development. I sometimes record the same topic in English, Mandarin Chinese, and Japanese. Even when the scripts cover the same material, each language has its own pacing. An explanation of who responded to a campus survey might need an extra pause in one version and a shorter transition in another.

I wanted to save my voice once, paste a new script whenever I had one, and get an audio track I could edit in iMovie. I built Narration Studio, a browser interface that runs locally on an Apple Silicon Mac.

## Download and start Narration Studio

1. On an Apple Silicon Mac, install [Homebrew](https://brew.sh/) if needed. Open Terminal and run `brew install uv ffmpeg`.
2. Open the [GitHub repository](https://github.com/ZhouLinli/narration-studio), choose **Code → Download ZIP**, or use the [direct ZIP download](https://github.com/ZhouLinli/narration-studio/archive/refs/heads/main.zip). Unzip the project in Finder.
3. If you extracted it to Downloads, run the following in Terminal:

```bash
cd ~/Downloads/narration-studio-main
bash StartNarrationStudio.command
```

If the folder is elsewhere, type `cd ` with a trailing space, drag the extracted folder into Terminal, and press Return. Then run the startup command. Keep Terminal open. If the browser does not open automatically, open the local URL printed in Terminal. See the [full setup guide](https://github.com/ZhouLinli/narration-studio#1-download-and-install).

## Set up a voice sample once

Narration Studio uses Qwen3-TTS Base through MLX Audio. The first launch downloads the dependencies, and the first generation downloads the model. The browser interface runs on your Mac, and generating narration does not require a ChatGPT or HeyGen subscription.

Start with five to ten seconds of clear speech in your own voice. Choose a clip without music or overlapping voices, and write down exactly what you said. You can record a new sample or select a short clip from an existing video.

My first reference came from a six-second HeyGen video I had already downloaded. That was convenient for testing the setup. If you want the closest match to your own delivery, start with a recording of yourself. A synthesized sample may also carry over the cadence and pronunciation of the service that generated it.

## Paste a script and generate a WAV

1. From the project folder, run `bash StartNarrationStudio.command` to open the local browser interface.
2. On the first run, upload the sample, enter the words spoken in it, and click **Save voice sample**.
3. Whenever the page says **Voice sample saved**, paste your new script, choose a language, and click **Generate WAV**. The app accepts the whole script and splits long passages automatically. You only need to open the voice setup section again if you want to replace the sample.
4. Preview the audio and click **Download WAV** when it sounds right. The app also saves a copy in `~/Library/Application Support/NarrationStudio/exports`.

The first generation may take a while while the model downloads and loads. The progress bar can stay at **0%** temporarily. Leave the browser and Terminal open while it works.

I start with a sentence that includes the terms I expect to use in the video. For a survey methods video, I might try this:

> The response rate went up this year. Before we interpret that change, let’s look at who answered the survey.

A short test makes it easier to hear whether the model gets the terminology and pauses right. I listen to each language separately because voice similarity and natural pronunciation can vary across languages.

## Edit the narration in iMovie

I keep the exported PCM WAV as my editing copy. I import it into iMovie and place it beneath the visuals in the timeline. Each language version gets its own pacing for charts, titles, and transitions. A short, silent digital-avatar clip can be reused across versions while the narration changes.

## Code and setup

The [Narration Studio repository](https://github.com/ZhouLinli/narration-studio) includes the source code and Mac setup instructions. Use your own locally saved recording as the voice sample.

- [Qwen3-TTS](https://github.com/QwenLM/Qwen3-TTS)
- [MLX Audio](https://github.com/Neywa-Labs/mlx-audio)
- [Apple's guide to importing media into iMovie](https://support.apple.com/guide/imovie/mov6fa10197d/mac)

## You May Also Enjoy

[Building a LinkedIn Data Pipeline for Alumni Outcomes](/Research/Data-Collection/linkedin-alumni-pipeline/)

A practical Python workflow for collecting alumni outcomes when survey responses are sparse.
