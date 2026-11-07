# Google Flow AI Video Production Skill

A Claude Code skill that takes a video from concept to delivery using AI-generated clips. It was distilled from a 30-cut music video made with Google Flow and edited with Python and FFmpeg. It pairs with [google-flow-browser-mcp](https://github.com/yong6330/google-flow-browser-mcp) but works with any clip generator.

## What it does

The skill gives Claude a working pipeline and the rules that keep it honest. Claude writes a cut sheet first and gets your approval. It then builds reference and base images and generates one clip per cut. Every clip is checked frame by frame before it counts as done. After that comes finishing, a beat-synced edit with subtitles and grading, and delivery.

| Stage | Output | Gate |
|---|---|---|
| Brief | concept, length, aspect ratio, deliverables | you confirm |
| Cut sheet | one row per cut with intent and continuity in and out | you confirm |
| References and characters | uploaded and named in the generation tool | all attached |
| Base images | one start frame per cut | you approve the look first |
| Video | one clip per cut at preview resolution | frame-sequence QA passes |
| Finalise | renamed and upscaled to 1080p | probe and similarity check |
| Edit | beat-synced cut with subtitles and grade | frame-by-frame check |
| Deliver | FHD master and then 4K | your approval at each step |

## Rules the skill enforces

- Intent comes before pixels. Every cut has a stated intent you can judge.
- Continuity is designed in the cut sheet and not left to luck.
- Paid steps start only after the settings and cost are known.
- Nothing is reported as good until frames from the final file have been viewed.
- FHD is approved before 4K and the two are never chained.
- Rejected files are deleted right away.
- AI watermarks are never removed or covered.

## Install

Clone the repository and copy the skill folder into your Claude Code skills directory.

```sh
git clone https://github.com/yong6330/google-flow-ai-video-production-skill.git
mkdir -p ~/.claude/skills
cp -R google-flow-ai-video-production-skill/ai-video-production ~/.claude/skills/
```

Restart Claude Code. The skill loads when you ask to make a music video or short film or ad from AI footage. It also loads when you ask to regenerate a shot or review AI clips or edit them together.

## Layout

```
ai-video-production/
  SKILL.md                    rules and pipeline
  references/
    generation.md             cut sheet, base images, end frames, failure catalogue
    qa.md                     frame-sequence review method and checklist
    editing.md                beat snapping, subtitles, grading, delivery
    orchestration.md          delegating to operators, parallel jobs, cleanup
```

Claude reads each reference file only when it reaches that stage.

## Pair it with the Flow MCP server

The generation stage assumes a tool that can drive Google Flow. [google-flow-browser-mcp](https://github.com/yong6330/google-flow-browser-mcp) does this with your own Google account in a dedicated Chrome profile.

```sh
claude mcp add google-flow -- npx -y github:yong6330/google-flow-browser-mcp
```

## Requirements

Python with numpy and Pillow and OpenCV is used for checks and edits. FFmpeg and ffprobe handle rendering. Another CLI agent such as Codex can act as an operator for repetitive work (see `references/orchestration.md`).

## License

MIT
