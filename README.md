<div align="center">

# 🎞️ Google Flow AI Video Production Skill

**A Claude Code skill that takes an AI video from concept to 4K delivery, with a frame-by-frame check at every gate.**

<p>
  <img src="https://img.shields.io/badge/Claude%20Code-skill-D97757?style=flat-square" alt="Claude Code skill">
  <img src="https://img.shields.io/badge/license-MIT-lightgrey?style=flat-square" alt="License MIT">
  <img src="https://img.shields.io/badge/Google%20Flow-Omni%20%7C%20Veo-4285F4?style=flat-square" alt="Google Flow">
  <img src="https://img.shields.io/badge/edit-Python%20%2B%20FFmpeg-3776AB?style=flat-square" alt="Python and FFmpeg">
  <img src="https://img.shields.io/badge/Adobe-not%20needed-success?style=flat-square" alt="No Adobe needed">
</p>

<br>

[🎯 What It Does](#-what-it-does) •
[🧭 Pipeline](#-pipeline) •
[📏 Rules](#-rules-the-skill-enforces) •
[🚀 Install](#-install) •
[🔌 Flow MCP](#-pair-it-with-the-flow-mcp-server) •
[🇰🇷 한국어](#-한국어-안내)

<br>

</div>

---

## 🎯 What It Does

This skill was distilled from a real **30-cut music video** made with Google Flow and edited with nothing but Python and FFmpeg. It gives Claude a working pipeline and the rules that keep it honest:

- 📝 **Cut sheet first**: every cut gets an intent and its continuity in and out, approved by you
- 🖼️ **Reference and base images**: one start frame per cut, the look approved before any video
- 🎬 **Video generation**: start/end frames, short prompts, prompt variants judged side by side
- 🔍 **Frame-sequence QA**: no clip counts as done until its frames were actually viewed
- ⬆️ **Finishing**: renamed and upscaled to 1080p, then checked by probe and similarity
- ✂️ **Edit**: beat-synced cuts, subtitles, typography, grading
- 📦 **Delivery**: FHD master approved first, 4K after that

It pairs with [google-flow-browser-mcp](https://github.com/yong6330/google-flow-browser-mcp) and also works with any other clip generator.

---

## 🧭 Pipeline

```mermaid
flowchart LR
  A[Brief] --> B[Cut sheet]
  B --> C[References and characters]
  C --> D[Base images]
  D --> E[Video per cut]
  E --> F[Frame QA]
  F -- fails --> E
  F --> G[Rename and 1080p]
  G --> H[Beat-synced edit]
  H --> S[Frame, shake and sound check]
  S -- fails --> H
  S --> I[FHD master]
  I --> J[9:16 versions]
  J --> K[4K]
  K --> M[Thumbnails per platform]
```

| Stage | Output | Gate |
|-------|--------|------|
| 💡 Brief | Concept, length, aspect ratio, deliverables | You confirm |
| 📝 Cut sheet | One row per cut with intent and continuity in and out | You confirm |
| 🧑 References & characters | Uploaded and named in the generation tool | All attached |
| 🖼️ Base images | One start frame per cut | You approve the look first |
| 🎬 Video | One clip per cut at preview resolution | Frame-sequence QA passes |
| ⬆️ Finalise | Renamed and upscaled to 1080p | Probe and similarity check |
| ✂️ Edit | Beat-synced cut with subtitles, grade and audio | Frame-by-frame and sound check |
| 📦 Deliver | FHD master, 9:16 full and under-60 s versions, 4K, a thumbnail per platform | Your approval at each step |

---

## 📏 Rules the Skill Enforces

| | Rule |
|---|------|
| 🎯 | Intent comes before pixels. Every cut has a stated intent you can judge |
| 🔗 | Continuity is designed in the cut sheet, not left to luck |
| 💳 | Paid steps start only after the settings and the cost are known |
| 👀 | Nothing is reported as good until frames from the final file have been viewed |
| 🖥️ | FHD is approved before 4K, and the two are never chained |
| 🔊 | Every render is checked for sound (loudness, true peak, sync) along with its frames, before approval |
| 📳 | The edit never makes the picture shake: camera jitter is measured per clip before use and per cut after every render |
| 🗑️ | Rejected files are deleted right away |
| 💧 | AI watermarks are never removed or covered |

---

## 🚀 Install

```sh
git clone https://github.com/yong6330/google-flow-ai-video-production-skill.git
mkdir -p ~/.claude/skills
cp -R google-flow-ai-video-production-skill/ai-video-production ~/.claude/skills/
```

Restart Claude Code. The skill loads when you ask for things like:

> *"Make a music video for this track from AI footage."*
> *"Regenerate cut 8, the door opens the wrong way."*
> *"Review these clips frame by frame and cut them to the beat."*

---

## 📂 Layout

```
ai-video-production/
├── SKILL.md                 rules and pipeline
└── references/
    ├── generation.md        cut sheet, base images, end frames, failure catalogue
    ├── qa.md                frame-sequence review method and checklist
    ├── editing.md           beat snapping, subtitles, grading, delivery
    └── orchestration.md     delegating to operators, parallel jobs, cleanup
```

Claude reads each reference file only when it reaches that stage.

---

## 🔌 Pair It with the Flow MCP Server

The generation stage assumes a tool that can drive Google Flow. **[google-flow-browser-mcp](https://github.com/yong6330/google-flow-browser-mcp)** does this with your own Google account in a dedicated browser profile. It stages every paid job as a dry run first and works in a background tab.

```sh
claude mcp add google-flow -- npx -y github:yong6330/google-flow-browser-mcp
```

As of November 2026 the skill plans around **Omni 1.2 Flash**, Flow's default video model. Omni 1.1 Flash, Veo 3.1 Fast and Veo 3.1 Quality are marked for retirement on December 5, 2026.

---

## 🧰 Requirements

| Tool | Used for |
|------|----------|
| **Python** with numpy, Pillow and OpenCV | Frame checks, compositing, the edit itself |
| **FFmpeg / ffprobe** | Rendering, probing, upscale checks |
| **A clip generator** | Google Flow through the MCP above, or any other |
| **Codex CLI** *(optional)* | An operator for repetitive work, see `references/orchestration.md` |

---

## 🇰🇷 한국어 안내

AI 영상 한 편을 기획부터 4K 납품까지 끌고 가는 Claude Code 스킬입니다. Google Flow로 만든 30컷 뮤직비디오 작업에서 실제로 겪은 일을 정리했습니다.

1. 컷 구성표를 먼저 쓰고 승인을 받습니다.
2. 컷마다 시작 프레임을 만들고 룩을 먼저 확인받습니다.
3. 영상을 만들고 프레임을 한 장씩 보며 검수합니다.
4. 1080p로 올린 뒤 Python과 FFmpeg로 박자에 맞춰 편집하고, 렌더할 때마다 프레임, 소리(음량, 피크, 싱크), 화면 떨림을 같이 검수합니다. 편집이 떨림을 만들지 않게(줌·늘이기·흔들기 효과 금지) 컷마다 원본과 비교합니다.
5. FHD 승인을 받은 다음에 세로 버전(풀버전, 60초 이하)과 4K로 넘어갑니다.
6. 플랫폼별 썸네일을 만듭니다.

설치는 위 Install 항목의 명령 세 줄이면 됩니다. Flow 자동화는 [google-flow-browser-mcp](https://github.com/yong6330/google-flow-browser-mcp)와 같이 쓰면 됩니다.

---

## 📄 License

[MIT](LICENSE)

---

<div align="center">
  <sub>Distilled from a real AI music video production 🎵</sub>
  <br>
  <sub>
    <a href="https://github.com/yong6330/google-flow-browser-mcp">Flow MCP server</a> ·
    <a href="https://github.com/yong6330/google-flow-ai-video-production-skill/issues">Report an issue</a>
  </sub>
</div>
