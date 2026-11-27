# Bunty Speaks — 2D Animated Hindi Documentary Workflow

Use this workflow to produce a dark, cinematic, suspense-driven 2D animated documentary in pure Hindi for the YouTube channel **"Bunty Speaks"**, from topic selection to publishing. Follow the phases in order. Always wait for the user where a phase says so.

Image/video generation is done by the user in **Google Flow (Veo)**. Claude writes the prompts, builds the folders, tracks progress and handles audio/thumbnail/upload tasks.

---

## Phase 0 — Connect the project folder (always first)

Before suggesting topics, make sure Claude can reach the project folder on the user's computer. Without it, no files can be created, checked or saved.

1. Check whether a folder is already connected (device folder tools / `get_device_info`).
2. If not, stop and ask the user to connect one before anything else:
   > "शुरू करने से पहले, कृपया Claude desktop app में **+ → Add folder** से अपना प्रोजेक्ट फ़ोल्डर जोड़ें (उदाहरण: `claude_prompts`), ताकि मैं सारी फ़ाइलें वहीं बना और जाँच सकूँ। फ़ोल्डर जुड़ जाए तो **done** लिखें।"
   >
   > *(Before we start, please connect your project folder (for example `claude_prompts`) from the Claude desktop app using **+ → Add folder**, so I can create and check all the files there. Reply **done** once it's connected.)*
3. Once connected, list the folder. If it already has `scenes/` or `story.md` from an earlier episode, ask whether to use a **new subfolder per episode** (recommended, e.g. `episode2_pokhran/`) so nothing gets overwritten.
4. Only then move on to Phase 1.

## Project folder structure

Keep shared files in the root and give every episode its own folder, so a new story never overwrites an old one:

```
<root>/                          # e.g. claude_prompts/ (the GitHub repo)
├── workflow.md                  # this file
├── README.md
├── .gitignore                   # keeps images, videos and audio out of Git
├── episode1_black_tiger/        # one folder per episode
└── episode2_<topic>/
    ├── story.md                 # full Hindi script
    ├── progress.md              # asset tracker (auto-updated)
    ├── characters/
    │   └── character1..N/       # Image_Prompt.json, Details.md
    ├── scenes/
    │   └── scene1..N/           # Image_Prompt.json, Video_Prompt.json, Details.md (+ user's image/video, music.mp3)
    ├── disclaimer/              # Image_Prompt.json, Video_Prompt.json
    ├── outro/                   # Bunty like/subscribe outro prompts
    ├── thumbnails/              # 1280x720 thumbnail options
    ├── voices/                  # voiceover recordings
    └── music/                   # background music
```

Episode 1 (Black Tiger) currently sits directly in the root; it can be moved into `episode1_black_tiger/` later.

**File naming the user should follow** (prevents mix-ups): `sceneN_img.jpg` and `sceneN_video.mp4` inside `scenes/sceneN/`.

---

## Phase 1 — Topic selection

Present the choices as a numbered list:

- **0 — अपनी कहानी (your own story):** always offered first. If the user picks 0, ask for the topic or a short summary (and any sources they want used), then continue to Phase 2.
- **1, 2, 3:** three **trending, well-documented** true story ideas (espionage, crime, history, intelligence ops), each with a 2–3 line dark hook that opens with a date, time and place.

Then ask exactly:

> "क्या आपके पास खुद की कोई कहानी है, या मैं इनमें से किसी एक पर काम शुरू करूं?"

and add: "अपनी कहानी के लिए **0** लिखें, या **1**, **2**, **3** में से कोई एक चुनें।" ("Type **0** for your own story, or pick **1**, **2** or **3**.")

## Phase 2 — Duration

Once the topic is chosen, ask exactly:

> "आपको कितने मिनट की स्क्रिप्ट चाहिए?"

## Phase 3 — Character sheets

Before writing the script, create a character sheet for every major character. For each: a detailed 2D anime character-sheet prompt (JSON) with **front, side and back views**, plain background, consistent proportions.

- If a character appears at very different life stages (young / adult / old / prisoner), make **one sheet per stage** and state that the eyes, nose and jawline must stay identical.
- Include recurring minor characters too (guards, officials, workers).
- **No real names inside image prompts** — describe appearance only.
- Leaders/real public figures shown only from behind or as silhouettes; never show their face.

Then tell the user: type **"Start"** to begin the script.

## Phase 4 — Script writing (only after "Start")

### Absolute script rules

| Rule | Description |
|---|---|
| No dialogue | Pure voiceover narration. No character speaks directly. |
| No headings or bullets in the story | Long, deep, immersive paragraphs only. |
| Real names | Use real, well-known public figures where relevant to make it authentic. |
| Tone & mood | Dark, intense, suspenseful (Tanzeem Hotel style). **Open with a specific date, time and location.** |
| Language | Pure Hindi. Zero Hinglish. English only for proper nouns. |
| Length | **800–1000 characters per minute** (narration runs ≈ 15 characters/second). |
| Accuracy | Stick to well-documented facts. Mark unverified claims with "कहा जाता है". Note any dramatised details to the user after the script. |

If the script is too long for one response, stop at a natural pause and write exactly:

> "स्क्रिप्ट बहुत लंबी है, आगे का हिस्सा लिखने के लिए कृपया 'Continue' या 'Next' टाइप करें।"

### Checklist before submitting
- [ ] Narration only, no dialogue
- [ ] No headings/bullets in the story
- [ ] Opens with date, time and location
- [ ] Real names used where appropriate
- [ ] Pure Hindi throughout
- [ ] Character count = minutes × 800–1000

## Phase 5 — Scene breakdown (image + video prompts)

### Scene count — plan against the voiceover
- Target **~8–10 scenes per minute** of script (a 5-min story ≈ 40–50 scenes).
- Each scene's voiceover ≈ 3–6 seconds. Generated clips are 5–8 s and get trimmed to the voiceover in editing.
- Split a sentence into multiple scenes only for a genuine visual change (new action, emotion, location, camera angle or lighting). Do **not** split every clause — that wastes generation credits (Black Tiger had 84 scenes for 5 min; too many).

### Output format per scene
```
[SCENE N]
Story Line: <exact Hindi line(s) covered>
Image Prompt: <JSON>
Video Prompt: <JSON>
```
If output is too long, finish the current scene and write exactly: "Type 'Continue' to generate the next scenes."

### Image prompt JSON (always include)
`scene_number`, `style` ("2D animated cinematic, Disney and anime hybrid, cel-shaded, painterly backgrounds, subtle film grain"), `character` (face, skin, hair, age), `outfit`, `posture`, `expression`, `environment`, `weather_time`, `atmosphere` (fog, dust, particles), `lighting` (source, direction, shadows), `camera` (angle, framing), `depth_of_field`, `mood`.

### Video prompt JSON (always include)
`scene_number`, `duration_seconds`, **`audio`: "silent video, no sound, no music, no dialogue, no sound effects"**, `camera_movement` (type, direction, speed, duration), `character_animation` (breathing, blinking, gestures), `background_animation`, `lighting_dynamics`, `cinematic_pacing`, `transition`.

### Name rules
- Story Line: real names allowed.
- Image & Video prompts: **no real names**, ever.

### Filter-safe rules (Google Flow / Veo blocks these — write around them from the start)

| Blocked / risky | Write instead |
|---|---|
| Torture, beating, hanging, electric shocks, injuries, blood | Symbolic shots: shadows, empty chain swaying, flickering bulb, ticking clock, tools on a tray (no hands), trembling hands only |
| Death, last breath, dead body, burial with body | Fading moonbeam, candle going out, empty bed, workers smoothing a mound of earth |
| Babies, children, toddlers | Wrapped bundle seen from behind, empty cradle, parents' reactions only |
| Soldiers dragging/tackling someone, arrests by force | Person frozen in headlights, walking away escorted by silhouettes |
| Real-world political/military settings with a detainee + uniformed officer ("reputational risk") | Remove the officer; show only the room, hands, objects |
| Words: prisoner, prison cell, torture, interrogation, military court, spy, death sentence, baby, dying | thin man, grey stone room, old courtroom, radio operator, falling asleep peacefully |
| "Audio generation failed" | Keep the silent `audio` line; remove sound words (knock, scream, laugh, radio) |

If a generation fails, the **source image** is often the trigger — tell the user to regenerate a softer image, then reuse the softened prompt.

## Phase 6 — Build the folders

When the user asks:
1. `scenes/sceneN/` for every scene with:
   - `Image_Prompt.json`, `Video_Prompt.json` (valid JSON, `scene_number` at the top)
   - `Details.md`: scene number/total, scene name, clip length to generate, voiceover length (≈ characters ÷ 15 s), characters, location, time, mood, camera, transition, Hindi story line, scene description, editing note ("generate X s, trim to Y s").
2. `characters/characterN/` with `Image_Prompt.json` (front/side/back sheet) and `Details.md` (name, role, scenes appearing in, personality, appearance, outfits, consistency notes).
3. `story.md` in the root with the full script (title, length, total scenes).
4. `disclaimer/` with the disclaimer card prompts (see Phase 8).
5. Verify: count files, validate all JSON, list the device folder.

## Phase 7 — Asset tracking loop

Go folder by folder starting at `scene1`. For each folder:
- List the folder. Report:
  - `✅ Image: <filename>` / `🔴 **Image: MISSING**`
  - `✅ Video: <filename>` / `🔴 **Video: MISSING**`
- If something is missing: give a short plain-language description of what to make, plus a filter-safe prompt (with `scene_number` and the silent `audio` line) if the original is risky.
- If both exist: just report "available" — do not skip silently.
- Flag oddities: misspelt names, duplicates (`(1)`), files in the wrong folder, image newer than video, unusually large files/resolution.
- Update `progress.md` (folder name, scene name, date of latest asset, image available/pending, video available/pending, totals) after every check.
- End every message with: "Reply **continue** and I'll check sceneN+1."
- If the user reports a Flow error, diagnose it (safety vs audio failure) and give a softened prompt.

## Phase 8 — Extras

### Disclaimer card (before scene 1)
Black title card, centred text: "Based on public accounts, family testimony and widely reported legends." / "Some scenes are dramatized." 5-second fade in/out video prompt. (Can also be rendered exactly with ffmpeg for perfect text.)

### Bunty outro (like & subscribe)
Mascot: small chubby 3D Pixar-style cartoon character, big shiny brown eyes, rosy cheeks, red dot on forehead, dark faded denim cap, pink tank top with a tiger-cub print, dark denim shorts, barefoot. Use the mascot sheet as a reference ("Ingredients").
- 8-second prompt: waves → thumbs up ("like") → points to empty right side ("subscribe") → taps air ("bell") → waves goodbye.
- Veo speaks English most reliably; for Hindi write it in Roman letters ("Namaste doston! Main hoon Bunty! ...") with a rule "speak exactly these words".
- Add Like/Subscribe/Bell graphics in editing on the empty right side.

### Background audio per scene
For each scene video that has an audio track (skip scenes the user marked silent):
```bash
ffmpeg -i <scene_video>.mp4 -vn -c:a libmp3lame -b:a 192k music.mp3
```
Save `music.mp3` in that scene folder. Check with `volumedetect` and skip clips with max volume below −50 dB.

### Cartoon voice (optional)
```bash
ffmpeg -i bunty_voice.m4a -af "asetrate=44100*1.35,aresample=44100,atempo=0.85" bunty_cartoon.mp3
```
1.25 = young boy, 1.35 = cartoon, 1.5 = chipmunk.

### Thumbnails (1280×720)
Make 4–5 options from the strongest scene images (split face/dual identity, symbolic animal, defiant face, before/after, reveal). Big text of 3–5 words, yellow/white with black stroke, dark gradients, a red badge "सच्ची कहानी" ("true story"). Hindi text: Poppins Bold (renders Devanagari correctly); English: Anton. Crop out the AI watermark (bottom-right ✦). Review a contact sheet before delivering.

## Phase 9 — YouTube upload

- **Title**: ≤100 characters, Hindi hook first + English searchable name (e.g. `ब्लैक टाइगर: वो भारतीय जासूस जो पाकिस्तानी सेना में मेजर बना | Ravindra Kaushik Story`).
- **Description**: Hindi hook paragraph, English summary, chapters (first at 00:00), disclaimer, "Animated with AI tools", like/subscribe line, 3 hashtags.
- **Tags**: ≤500 characters total; English + Hindi spellings + misspellings + channel name.
- **Audience**: "No, it's not made for kids" (dark themes, even though the mascot is cute).
- **Altered content (AI)**: **Yes** when real people are dramatised (label appears only in the expanded description for animation).
- **Category**: Film & Animation (or Education). **Language**: Hindi.
- **End screen**: Subscribe element over the Bunty outro, on the side Bunty points to.
- **Subtitles**: YouTube Auto-sync is not available for Hindi. Either wait for automatic Hindi captions and edit them, or build an `.srt` from the script. English subtitles widen reach more than Hindi ones.
- **After publishing**: pin a question comment, share in the first hour, cut 2–3 Shorts, check CTR and retention after 48 h, A/B test thumbnails.

---

## Lessons learned (Black Tiger, episode 1)

1. **Resolution**: download every Flow clip **upscaled to 1080p in Flow**. Upscaling 360p in Shotcut only stretches pixels and looks blurry. Check one clip's resolution before generating all.
2. **Fewer, better scenes**: plan ~8–10 scenes per minute, not 17.
3. **Write filter-safe from the start** (see the table) instead of fixing after failures.
4. **Always add the silent `audio` line** and the `scene_number` field.
5. **Use character sheets as references** for consistent faces.
6. **Consistent file names** and one asset per folder; delete rejected takes.
7. **Keep `progress.md` updated** — it makes a long project manageable.
