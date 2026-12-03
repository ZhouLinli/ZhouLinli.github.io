---
# Edit this post’s title, listing summary, and tags in the fields below. The filename follows YYYY-MM-DD-name.md. Keep the permalink to preserve shared links.
title: "Turning Scripts Into My Own Voice With Local AI on a Mac"
date: 2026-11-28
permalink: /posts/2026/11/local-ai-narration-on-mac/
excerpt: "Generate English, Mandarin Chinese, and Japanese narration locally on an Apple Silicon Mac, then edit the WAV in iMovie."
expertise_topic: AI & Workflow Automation
expertise_list: false
related: false
tags:
  - AI
  - Text-to-Speech
  - Video Production
---

I make videos about institutional research methods, AI, and professional development. I sometimes record the same topic in English, Mandarin Chinese, and Japanese. Even when the scripts cover the same material, each language has its own pacing. An explanation of who responded to a campus survey might need an extra pause in one version and a shorter transition in another.

I wanted to save my voice once, paste a new script whenever I had one, and get an audio track I could edit in iMovie. I built Narration Studio, a browser interface that runs locally on an Apple Silicon Mac.

## Why I built this for institutional research and BI teams

Some questions come up every time a report goes out. Which students are counted in this retention rate? Which dashboard filter should a department chair use for program review? How should we read a survey result when the mix of respondents has changed? These are good candidates for a short recorded walkthrough. A team can send the same explanation to multiple departments, use it again when onboarding new dashboard users, and let people pause or replay the section they need.

I’d use a walkthrough for the part everyone needs to hear. In a live program review meeting, I’d spend the time on the questions that vary by department. What might explain this pattern here? What context are we missing? What should we do next? Sending a walkthrough in advance gives everyone a common starting point for that conversation.

I built **Narration Studio** as a free Mac tool to make those videos, slide presentations, and screen recordings easier to produce. I save a short sample of my voice, write the explanation in my own words, and generate a WAV for the editor. If I revise a chart or rethink a sentence, I can regenerate that bit of narration without recording the whole presentation again. I can also make English, Mandarin Chinese, and Japanese versions from the same saved voice sample. For longer videos or a series of tutorials, that means fewer takes and less time speaking into a microphone.

## Watch the walkthrough

This video also marks the debut of my first digital avatar. Narration Studio generates the voiceover, and I put the video together separately. [Watch the Narration Studio walkthrough on YouTube](https://youtu.be/7LcVNV4ceNU).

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

## What I’d try first

Pick one chart and one question you already hear from campus colleagues. If survey participation rose from 30% to 45%, record a short explanation of who was invited, who responded, and what that change tells you about the results. Before sharing, listen with the chart on screen. Check that the audio says *15 percentage points*, that the group names match the chart labels, and that listeners hear any caveat before drawing a conclusion. The analyst still decides what the data can support. A short walkthrough can give everyone a shared starting point for a live discussion about why the results changed or what to do next.

## Code and setup

The [Narration Studio repository](https://github.com/ZhouLinli/narration-studio) includes the source code and Mac setup instructions. Use your own locally saved recording as the voice sample.

- [Qwen3-TTS](https://github.com/QwenLM/Qwen3-TTS)
- [MLX Audio](https://github.com/Neywa-Labs/mlx-audio)
- [Apple's guide to importing media into iMovie](https://support.apple.com/guide/imovie/mov6fa10197d/mac)
