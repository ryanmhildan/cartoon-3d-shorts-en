---
name: generate-vidio
description: Turn one script from /generate-naskah into a finished animated Short (2D cartoon cast in a 3D world, free Kokoro American English narrator, word-by-word captions, music and sound effects). Use when the user types /generate-vidio followed by an option number or title, e.g. "/generate-vidio 2" or "/generate-vidio The Storm That Stopped Every Car".
argument-hint: "<option number or title from topics/naskah_latest.md>"
---

# Generate vidio (channel 3, US)

Chosen script: $ARGUMENTS

Result: `out/<slug>/<slug>.mp4` (1080x1920, 30 fps, 45–55 s, voice + captions + music + SFX) and `out/<slug>/upload.txt`.
Talk to the user in short, plain Indonesian; everything in the video and in `upload.txt` is American English.

## 0. Read first (required, every time)
1. `CLAUDE.md` (channel rules, language, cast, commands).
2. `.claude/skills/cartoon-3d-short/SKILL.md`: the 3D pipeline, **final look values** (light, ink, lens, grade, characters, camera) and the list of fixes. DON'T change those values; per video only the story, world layout, cast and camera change.
3. `.claude/skills/cartoon-3d-short/references/STYLE_BIBLE.md` and, for details, `references/reports/*.md` (motion, depth, characters, lighting...). The frames in `references/frames/` are for comparison only; never publish them.
4. **Default look = "dunia hidup"**: realistic PBR world + the same 2D cartoon cast; see section 5b. The ink-line toon look (`src/videos/bridge/`, comp `BridgeShort`) only when the user asks for it.

## 1. Get the script
- Number → that option in `topics/naskah_latest.md`. Title → match (loosely) against the option titles. Empty → ask the user, then stop.
- Not in the file: treat the text as a new story; research first (≥2 sources) and write the script following the formula in `.claude/skills/generate-naskah/SKILL.md`.
- Take the slug from the option (`[slug: ...]`). Create `projects/<slug>/`:
  - `script.txt`: final script, **one sentence per line**, numbers written as words;
  - `facts.md`: facts, sources, notes on what is simplified/fictional.
- Show the final script to the user in one short message and **carry on** (no need to wait), unless the user asked to review it first.

## 2. Voice (Kokoro, free)
```
.venv/Scripts/python.exe tools/voice.py projects/<slug>/script.txt projects/<slug> --kokoro am_fenrir
```
→ `voice.wav` (48 kHz) + `words.json`. Kokoro is free and offline; Whisper gives the timings and `voice.py` maps them onto the script's own words, so captions show the script's spelling ("nineteen thirty-five", names).
- Target 45–55 s (≈2.65 words/s). Too long/short: edit the script (add/cut a sentence) or pass a speed after the voice (`--kokoro am_fenrir 0.95`, range 0.9–1.1), then make it again. Remakes are free.
- You can't listen, so check `words.json`: every script word present, no odd gap > 0.8 s, and run a quick Whisper check of `voice.wav` if a name or odd word might be mispronounced (Kokoro reads unusual names letter by letter or wrongly; respell them phonetically in `script.txt` and note the real spelling in `facts.md`).
- Paid upgrade (only if the user asks): ElevenLabs, same command without `--kokoro`, after an English voice ID is in `.env`.

## 3. Sound bed (music + SFX), free audio only
This channel uses **no ElevenLabs music or SFX** (user decision 2026-11-27, to save credits). `tools/sound.py` refuses ElevenLabs prompts unless `.env` has `ELEVENLABS_SOUND=on`; never turn that on without the user's OK.
See what's in the library first:
```
.venv/Scripts/python.exe tools/audio_lib.py music        # or: sfx impact, sfx door, music mystery ...
```
Write `projects/<slug>/sound.json` (full format in the `tools/sound.py` docstring):
- `music`: `{"file": "assets_src/audio/music/<track>.mp3", "gain_db": -11}`, a track from the YouTube Audio Library that the user downloaded (moods and credit lines in `assets_src/audio/CREDITS.md`). Pick by mood and era: mystery/curious for most stories, ragtime/1920s for Prohibition, banjo/country for the frontier and Dust Bowl, tense for disasters. Short tracks loop with a crossfade. Don't reuse the same track in two videos in a row. Library empty: `{"local": "mystery", "bpm": 100}` (or `"playful"`) from the built-in synth, and tell the user the library needs tracks.
- `sfx`: **8–15 effects** right on their keywords (`at_word`, `nth`): whoosh on the hook, impacts, laughs, crowd, footsteps, doors, water, "ding" on the twist. Use `{"file": "assets_src/audio/sfx/<pack>/<name>.ogg", "dur": 1.0}` from the Kenney CC0 packs, or the built-ins `{"local": "pop"}` (whoosh pop splash sting squish chime thunder crash rumble tick coins ding boing laugh).
```
.venv/Scripts/python.exe tools/sound.py projects/<slug>
```
→ `mix.wav` (-14 LUFS) and `length.json` (`frames` = video length). Costs nothing.
- If the music track has a credit line in `CREDITS.md`, copy it exactly into `upload.txt` (step 8).

## 4. Shot plan
Write `projects/<slug>/shots.md` first, before code:
- **One sentence = one shot** (a long sentence may get 2 framings in one shot). Frame = `round(start_seconds * 30)` from `words.json`; a shot ends at the start of the next sentence; total frames = `length.json`.
- Per shot: place, who is on screen + expression/action, camera framing (wide / medium / close-up / low / high), movement, light (`day`, `golden`; the science explanation may switch light), 2D effects (burst, puff, stars, splash, signs), foreground prop.
- Style rules (from the reference): every sentence **illustrated literally**; camera mostly still with a slow push-in, moves as 18–40 frame glides; hard cuts only for big jumps; 6–8 frame crossfade when the place changes; 4-frame white flash after the hook; 4–5° dutch tilt for drama; depth of field in close-ups/mediums; characters have contact shadows.
- **Second 0–1 (TikTok viewers leave at second 1):** frame 0 already shows the strangest object/action of the hook, close-up or medium, with motion already running (not an establishing view, not a character standing still, not a fade from black). The narrator's first word starts ≤0.3 s: trim leading silence in `voice.wav` if needed. The first shot is at most ~2.5 s, then cut.
- **Della and Jojo** (the channel's recurring cast, when the script has them): import `DELLA`/`JOJO` from `src/common/cast.ts`; never change their colours or outfits. Della's antiques shop is their home base: build it once (shelves, counter, old objects, a front window onto a small-town main street) in `src/common/shop.ts` after the first video that needs it, then import it.
- Other characters: give the lead a **signature colour/accessory** and keep it in every shot. Own designs only (never copy another channel's characters). Period-correct but simple outfits (overalls, flat caps, aprons, cowboy hats via the existing hat options).

## 5. Build the video (code)
**Default: follow section 5b (dunia hidup).** Steps 1–4 below are for the ink-line toon look, used only when the user asks; step 5 (register in `Root.tsx`) applies to both.
1. Copy the example: `cp -r src/videos/bridge src/videos/<slug>` (folder name = slug). Delete `words_test.json` in the copy.
2. **Fixed (don't change the values)**: `ink.ts`, `lensblur.ts`, `grade.ts`, `shade.ts`, `cardshade.ts`, `lights.ts`, `Bridge.tsx` (post pipeline), the look parts of `paint.ts` and `toon.ts`.
3. **Rewrite for this story**: `story.ts` (`FPS`, `TOTAL` = `length.json.frames`, `SHOTS`, `XFADE`, `FLASH_AT`, `CAMS`, `KICKS`, `DOF`/`dofAt`, `FOREGROUND`, story physics), `build.ts` (world layout), `world.ts` (`KENNEY` list, `World.update()`), `cast.ts` + `toon.ts` (cast, expressions, poses, crowds, 2D effects). Rename the `BridgeShort`/`BRIDGE_FRAMES` exports and the `"bridge kit"` string for this slug.
4. 3D models: Kenney models in `public/bridge/kenney/` (and `assets_src/` for hundreds more). Need another CC0 kit (vehicles, trains, interiors, western town)? Kenney.nl: open the kit page in the built-in browser, get the signed download URL via `fetch('https://kenney.nl/download-link/' + hex('assets/<kit-name>'))` on that page, download with curl into a new `assets_src/<kit>/`, extract, copy the `.glb` files used. Note extra kits in `CLAUDE.md`.
5. Register in `src/Root.tsx` with captions:
   ```tsx
   import { <Name>Short, <NAME>_FRAMES } from "./videos/<slug>/<File>";
   import <slug>Words from "../projects/<slug>/words.json";
   <Composition id="<CompId>" component={withCaptions(<Name>Short, <slug>Words as Word[])} durationInFrames={<NAME>_FRAMES} {...V} />
   ```
   `CompId` = slug in CamelCase without underscores (e.g. `DustCars`). Make sure `<NAME>_FRAMES` = `length.json.frames`.

## 5b. Default look "dunia hidup"
Start from the closest "dunia hidup" example (`src/videos/kolam_subuh/KolamSubuh.tsx` + `kfx.ts` for HUD cards, day/night tint and effects; `src/videos/looktest/LookTest.tsx` for an American farm road) copied to `src/videos/<slug>/`, rename the exports, then rewrite `build()` (world), shots, cameras and cast for this story. The Indonesian examples are code references only: replace every kampung/palm/banana/paddy prop and every Indonesian label with American ones. Register in `Root.tsx` as in step 5 above.
The cast stays the same 2D cartoon style, but the world is realistic PBR: photo HDRI sky, photo textures, soft shadows, AO, distance haze, crops and grass swaying in the wind. No ink lines in the world. Labels, speech bubbles and explanation cards are drawn on a 2D canvas over the 3D (`drawHud` in `KolamSubuh.tsx`); all on-screen text in American English.
- Shared kit in `src/common/hidup/` (don't copy per video, import):
  - `Stage.tsx`: `<HidupScene make={build} />`. `build(H)` returns `{ root, update(f, cam) => Shot, look? }`. The stage sets sky, sun + shadows (90 m box following the camera), fog, and post (N8AO, bloom, AgX, saturation, vignette). Preset `DAY`; change via `look` (`sun` direction, `fogDensity`, `sat`...). Time of day changing between shots: `lookAt(f)` returns the look per frame plus `bgI` (sky brightness); add a `mixBlendMode: multiply` tint over the canvas for dawn/night (example: `KolamSubuh.tsx`). A Dust Bowl sky: high `fogDensity`, brown `fog`, low `sunI` and a brown multiply tint.
  - `kit.ts`: `pbr(H, texture, { size })` + `worldUV(geo)` (textures at true size in metres), `M()`, `scatter()` (whole trees), `scatterPick()` (grass/ferns/shrubs per clump), `instanced()`, `addSway()`, `rng()`, `canvasTex()`.
  - `usa.ts` (American props): `farmhouse()`, `barn()`, `windpump()` (turn `userData.wheel`), `waterTower()`, `railFence(a, b)`, `poleLine(x, z0, z1)`, `wheatField({ x0, x1, z0, z1, dry })`.
  - `plants.ts`: use `verge()` (roadside grass) only; the palms, bananas and paddies are Indonesian.
  - `card.ts`: `Card` = a cast member from `toon.ts` (`bodyFront`/`bodySide`) as a camera-facing card with a real sun shadow + contact shadow.
- Assets in `public/hidup/` (Poly Haven, CC0): `sky_4k.hdr`, `tex/<id>_diff|nor|rough.jpg` (2k), `models/<id>/<id>.glb` + `textures/<id>_alpha_1k.jpg`. Lists in `TEX` and `MODELS` (kit.ts). New assets: `tools/polyhaven.py tex|model <id>...` (API `https://api.polyhaven.com/files/<id>`). Models must be packed as **.glb**, and leaf alpha comes from the separate alpha file. Useful US textures to fetch when needed: brick, cobblestone, rusty metal, wood floors.
- Poly Haven has no American houses, barns or vehicles: build them procedurally like `usa.ts`, and add reusable ones to `usa.ts`.
- Size: a world to the horizon needs thousands of instances. Poly Haven trees are heavy (island_tree ≈ 1.3 M vertices): only a few near the camera; far tree lines with few, large instances. Still ≈ 10 s (scale 0.5), render ≈ 0.8 s/frame.
- Avoid: a tree trunk right in front of the lens (check each shot's sight line), mountains without haze (fog colour, `fog: false`), and `Object.assign` to a mesh's `position` (read-only).

## 6. Check the look (repeat until clean, usually 3–5 rounds)
```
node scripts/stills.mjs <CompId> out/<slug>/s_ <middle frame of each shot, comma-separated> 0.5
```
(≈10 s per still.) Open **every** still with Read and check:
- the shot's sentence is really visible (the key object on screen, not cropped);
- characters not cut by the frame edge, not overlapping, faces not covered by the caption (caption at y≈1330 of 1920);
- nothing blocking the camera, no holes/black sky/floating objects;
- colour and light match the look values (compare with `references/frames/` if unsure);
- consecutive shots look different (framing/place/size);
- captions readable and matching the spoken words; on-screen text in American English;
- nothing Indonesian left in the world (palms, kampung houses, Indonesian signs).
Fix the code, repeat. For motion, render a short clip of the doubtful part:
`.venv/Scripts/python.exe tools/finish.py <slug> <CompId> --frames=<a>-<b>` then grab 2–3 frames with `tools/ffmpeg/bin/ffmpeg.exe -ss <seconds> -i out/<slug>/<slug>.mp4 -frames:v 1 x.jpg`.

## 7. Final render
Run in the background (≈0.6–0.8 s/frame; a 55 s video ≈ 20 min):
```
.venv/Scripts/python.exe tools/finish.py <slug> <CompId>
```
(add `--scale=1.3333` for 1440x2560 / 2K; ~1.8x longer). Result: `out/<slug>/<slug>.mp4`.
QA afterwards: duration = `length.json.duration` (±0.1 s); grab frames at start, middle, end and check them; no black/white frames outside the flash.

## 8. Hand over
- Send the video to the user with SendUserFile.
- Write `out/<slug>/upload.txt` (American English):
  - 3 title ideas (≤45 characters, ideally 4–7 words, Title Case; never give away the answer or the twist keyword; see the title rules in `generate-naskah/SKILL.md`);
  - a 2–3 sentence description that doesn't spoil the twist, with the searchable keyword (e.g. "Dust Bowl") in the first sentence;
  - sources (the links from `facts.md`);
  - the music credit line from `assets_src/audio/CREDITS.md`, word for word, when the track has one;
  - 5 hashtags: `#shorts #history #americanhistory` + 2 for the topic (e.g. `#dustbowl #science`);
  - the suggested posting slot: 12:00 or 19:00 ET, with the WIB time next to it (see `CLAUDE.md`).
- Add slug + title to `topics/used.txt`.
- Report briefly (in Indonesian): file location, duration, number of shots, the 3 titles, and that the user can ask for changes ("Jojo pakai topi merah", "musiknya lebih misterius", "hook-nya diganti"). After a change: redo from the affected step (script → voice → sound → stills → render).
- Uploading happens through the open YouTube Studio tab in the browser (not the API). Before publishing anything, ask the user. If a platform limit is hit, stop and continue the next day.

## If stuck
| Problem | Fix |
|---|---|
| `ERROR: ElevenLabs error 401/403` | Wrong/expired API key, or a feature not in the plan (`output_format` must be `mp3_44100_128`). |
| ElevenLabs credits gone (music/SFX) | Music: `{"local": "playful"}`. SFX: `{"local": ...}`. The narrator is already free (Kokoro). |
| Render stops silently mid-way (exit 1, no message) | First read the Remotion log for an error at that frame. If the GPU ran out of memory: `tools/finish.py <slug> <CompId> --concurrency=2`, or render in 400-frame chunks and join them with ffmpeg concat. |
| Final video blurry in some shots while stills are sharp | `cam.near` changes between shots. A canvas reused after a crossfade computes blur depth with the old value. Keep `cam.near` constant (e.g. 0.1) in all shots. |
| Black still / WebGL error | Chrome installed at `C:/Program Files/Google/Chrome/...`, `--gl angle`. Close other renders running at the same time. |
| Disk full | Delete `D:/remotion_tmp/*` (Remotion's temporary bundles, large). |
| `at_word '...' is not in words.json` | The word is spelled differently in `words.json` (check hyphens/capitals), or use `"at": seconds`. |
