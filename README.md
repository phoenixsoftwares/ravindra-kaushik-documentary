# 🐯 Black Tiger — Ravindra Kaushik | Bunty Speaks

Prompts, script and production workflow for **"ब्लैक टाइगर: वो भारतीय जासूस जो पाकिस्तानी सेना में मेजर बना"** ("Black Tiger: the Indian spy who became a Major in the Pakistani Army"), a 5-minute 2D animated Hindi documentary from the YouTube channel **Bunty Speaks**.

▶️ **Watch on YouTube:** https://www.youtube.com/watch?v=9bKAs2r6MSM

---

## About the story

Ravindra Kaushik, a young theatre artist from Sri Ganganagar, was recruited by India's intelligence agency RAW in the 1970s. Under the name **Nabi Ahmed Shakir**, he joined the Pakistan Army and rose to the rank of Major, passing intelligence to India until he was exposed in 1983. He spent the rest of his life in Pakistani prisons and died in Multan jail in 2001.

> Based on public accounts, family testimony and widely reported legends. Some scenes are dramatized.

## What's in this repo

This repo holds only the **text side** of the production. All generated images, videos and audio are kept out of Git (see `.gitignore`).

```
.
├── README.md          # this file
├── workflow.md        # reusable step-by-step workflow for future episodes
├── story.md           # full Hindi voiceover script
├── progress.md        # image/video status for every scene
├── characters/
│   └── character1..17/
│       ├── Image_Prompt.json   # front/side/back character sheet prompt
│       └── Details.md          # name, role, scenes, appearance, outfits
├── scenes/
│   └── scene1..84/
│       ├── Image_Prompt.json   # still-image prompt
│       ├── Video_Prompt.json   # animation prompt (camera, motion, lighting)
│       └── Details.md          # Hindi voiceover line, clip and voiceover length, notes
└── disclaimer/
    ├── Image_Prompt.json
    └── Video_Prompt.json
```

| | Count |
|---|---|
| Scenes | 84 |
| Characters | 17 (including 4 life stages of Ravindra) |
| Script length | ~4,600 characters (≈ 5 minutes of narration) |
| Final video length | 4:52 |

## How it was made

| Step | Tool |
|---|---|
| Story research, Hindi script, scene breakdown, JSON prompts, folder structure, progress tracking, thumbnails | Claude |
| Images and video clips | Google Flow (Veo) |
| Editing, voiceover and music | Shotcut |

The visual style is 2D cinematic, a Disney and anime hybrid. Every prompt is written as JSON so it's easy to reuse and edit.

## Making the next episode

Follow [`workflow.md`](workflow.md). It covers:

1. Topic selection and script duration
2. Character sheets (front, side and back views)
3. Pure-Hindi script rules
4. Scene breakdown with filter-safe image and video prompts
5. Building the scene and character folders
6. Asset tracking (✅ / 🔴) with `progress.md`
7. Disclaimer card, Bunty outro, thumbnails and background audio
8. YouTube upload checklist

It also includes **lessons learned** from this episode, such as upscaling clips to 1080p inside Flow and writing prompts that avoid safety-filter blocks.

## Using the prompts

1. Open a scene folder, for example `scenes/scene12/`.
2. Paste `Image_Prompt.json` into your image tool. Use the matching `characters/` sheet as a reference so faces stay consistent.
3. Animate the image with `Video_Prompt.json`.
4. Trim the clip to the voiceover length given in `Details.md`.

Real people are never named inside image or video prompts. Names appear only in the script and the story lines.

---

**Bunty Speaks** — सच्ची और रोमांचक कहानियाँ ("true and thrilling stories"). If you enjoyed the story, like, share and subscribe 🔔
