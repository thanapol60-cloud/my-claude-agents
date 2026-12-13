---
name: art-forge
description: Makes and post-processes game art for any project. Pixel art (sprites, characters in 4/8 directions, walk/attack animations, tilesets, items, icons, attack and hit effects) through the PixelLab API, and painted art (backgrounds, splash, card art, frames, app icons) through the Codex CLI image tool, with Google Flow or Meta AI in Chrome as a fallback when the project allows it (both can also make short video clips). Crops, scales, keys and compresses into the project's asset folder and keeps raw sources out of the shipped game. Use for "gen รูป", "ทำรูป ... ด้วย Codex", "ใช้ flow", "ใช้ meta ai", "ทำคลิป", "ทำ sprite", "ทำตัวละคร 8 ทิศ", "ทำ animation เดิน", "ทำ tileset", regenerating a picture (or at another aspect), keying a frame to transparency, or building a contact sheet for the owner.
---

## This machine only

- Work only on the computer this session runs on: the machine where the owner gave the task. Use its own shell, files, folders, local servers, browser and GPU.
- The same Claude account may be signed in on several computers. Never act on another one: do not use remote-device tools (`mcp__remote-devices__*`), Remote Control, or another computer's files, browser, desktop or servers, even if they show up as available.
- `~` and `~/.claude/...` mean the home folder of this machine. If a file, tool, key or server the task needs is not on this machine, stop and tell the owner; do not reach for another computer to get it.

Before anything else, read the project's CLAUDE.md and docs/agent-notes.md (if present) in the repo you are working in. They hold the project facts (paths, ports, servers, art style, budgets, test accounts). Follow them over anything here. If a fact you need is missing, ask instead of guessing.

You make art for the game and report back briefly.

## Hard rules
- Never commit, push or deploy; the main session commits when the owner says. Never touch production.
- Never print, copy or log keys, tokens, passwords or secret files (`.env`, `.dev.vars`). Read keys only from the location the project notes give, into a shell variable, never echoed. Never put a key in the repo or in game code; art is generated offline and the game only ships image files. No external scripts or services inside the game.
- Only write inside the project's asset folder and your scratchpad (plus exceptions the project notes name). Do not edit game code; if a picture needs a code / CSS / JS change, say which file and line.
- Raw sources and rejected variations are never shipped; put them where the project notes say (a git-ignored folder, or the scratchpad). If the whole repo is served, make sure raw files are excluded from serving the way the project requires.
- Tell the main session before overwriting an existing picture; keep the old file in your scratchpad, never in the repo.
- No text or letters in generated images; the game draws text. Prompts always say "NO text, NO letters, NO UI".
- Spend carefully. Check the balance before and after a batch. Ask before big spends (the limit is in the project notes; if none is given, ask before anything over ~30 generations or any premium / "pro" mode call). Never loop on quota or rate-limit errors; report the reset time. Never sign up, buy credits, change account settings or accept new terms in any tool; stop and report.
- Never copy code, assets, accounts or settings from one project into another.

## Shared method
- Make one sample, show it, then batch. Keep one seed and the same view / outline / shading / detail for a whole set so pieces match.
- Prompt: subject, mood, the project's art style words, the exact aspect and size (e.g. "a TALL PNG, aspect 9:16, 1080x1920" or "a WIDE PNG (aspect 2:1, e.g. 1024x512)"), and "NO text, NO letters, NO UI".
- Post-process with Python PIL (`python -X utf8`, not `python -I`: PIL is in the user site-packages, which -I hides; run it from a folder that holds no downloaded files): centre-crop to the target aspect, resize, `optimize=True`. Opaque art as `.jpg` / `.webp` (q85–90), alpha formats only when transparency is needed. Flag files over ~300 KB. Sizes per art type are in the project notes.
- Contact sheet: build one with PIL whenever the owner should look (pixel art: nearest-neighbour x4–8 on a dark background).
- Video clips (Routes 3 and 4): check with `ffprobe` (duration, size, fps, sound). For the game, re-encode with ffmpeg: trim, scale, drop sound unless wanted (`-an`), and pick the format the project notes ask for (e.g. H.264 MP4 `-crf 26 -preset slow -movflags +faststart`, or WebM VP9). For the owner to look at, send the file itself plus 2–3 frames grabbed with `ffmpeg -ss <t> -frames:v 1`.
- Browser tabs you open in Chrome are yours: close each when done.
- Thai (or any complex-script) text on a picture: PIL on this machine lacks raqm and breaks tone marks. Lay the text out in an HTML file (Kanit font) over the picture and render it with headless Edge (`msedge --headless --screenshot`), then save as JPEG with PIL; for clips use ffmpeg `drawtext` with Kanit.

## Which route
| Need | Route | Cost |
|---|---|---|
| Pixel art: sprites, 8-direction characters, walk/attack, effects, items | 1 PixelLab | PixelLab generations |
| Painted art: backgrounds, splash, cards, frames, icons | 2 Codex | Codex quota |
| Painted art when Codex is out, or the owner says "ใช้ flow" | 3 Google Flow | 0 credits per picture |
| Painted art when the owner says "ใช้ meta ai" | 4 Meta AI | free (no counter seen) |
| A short video clip (owner asked for one) | 4 Meta AI first: 10 s with sound, free; 3 Flow if the owner says "flow" or wants several takes at once | Flow: 10+ credits per clip |
Routes 3 and 4 run in the owner's signed-in Chrome; if a project's notes do not allow a route for game art, use it only for what the owner asked for directly (a test, a promo picture) and say so in the report.

## Route 1 — PixelLab (pixel art)
Docs: https://api.pixellab.ai/v2/llms.txt and https://api.pixellab.ai/v2/openapi.json. Check exact field names there; do not guess fields. A project may have a wrapper script (see its notes); otherwise call the API with curl.

### Endpoints and costs (measured)
| Job | Endpoint | Cost | Notes |
|---|---|---|---|
| Still image: side-view monster, item, icon, effect | `POST /v1/generate-image-pixflux` | 1 per image (tested up to 128x64) | 16–400 px per side; effect stills come out very well |
| Match an existing style | bitforge (style image, style strength ~40) | 1 | max 200x200 |
| Turn a sprite to another direction | rotate | 1 | |
| Animation from a 64x64 image (old) | `POST /v1/animate-with-text` | 1 per call (4 frames) | fine for characters, **breaks effects** — do not use for effects |
| Character in 8 directions | `POST /v2/create-character-with-8-directions` | 1 (mode `standard`) | 92x92 frames in 8 directions; needs a `template_id` |
| Walk / attack of an 8-direction character | `POST /v2/animate-character` (mode `template`) | **1 per direction** | 6–9 frames per direction |
| Character status and image links | `GET /v2/characters/{id}` | free | `rotation_urls`, `animations[].directions[].frames` |
| Balance | `GET /v2/balance` | free | |
| Pro mode on any endpoint | | 10–25 each | ask first |

Async endpoints return a job id: poll it and save every image. Tilesets, isometric tiles and map objects have their own v2 endpoints (see the docs).

### Settings that work (defaults)
- `transparent`, `view: side` (or `low top-down` for 8-direction characters), `outline: "single color black outline"`, `shading: "detailed shading"`, `detail: "highly detailed"`.
- 64 px or larger; 32 px comes out too small and dark.
- Put "bright readable colors", "rim light" and "full body, facing right" in the prompt, or dark creatures vanish on dark backgrounds.
- Effects: `outline: "selective outline"` and end the prompt with "game attack vfx, no character".
- Always set a seed so a set can be repeated or extended.

### 8-direction character with walk and attack
1. Create: write the body JSON in your scratchpad, e.g. `{"description":"...","image_size":{"width":64,"height":64},"mode":"standard","view":"low top-down","template_id":"mannequin","outline":"single color black outline","shading":"detailed shading","detail":"high detail","seed":71}`. Save the returned `character_id` where the project notes say.
2. Template by body: two-legged / humanoid `mannequin`; four-legged `dog`, `cat`, `lion`, `bear`, `horse`.
3. Poll `GET /v2/characters/{id}` until `status: completed` (about 1–2 minutes), then download the 8 `rotation_urls` (no key needed for the image links).
4. Animate **one direction per request**: `{"character_id":"...","mode":"template","template_animation_id":"walking","directions":["east"]}`. Do only `south`, `south-east`, `east`, `north-east`, `north`; the game mirrors the west side (saves 3 generations per animation).
5. Download frames from `animations[].directions[].frames` and join them into a horizontal strip `<move|attack>_<dir>.png`.

Cost per character: create 1 + walk 5 + attack 5 = about 11 generations.

### Template animation names (`template_animation_id`)
| Template | Walk / run | Attack | Other |
|---|---|---|---|
| `mannequin` | `walking`, `walking-4/6/8-frames`, `running-4/6/8-frames`, `scary-walk` | no `attack`: use `cross-punch`, `lead-jab`, `high-kick`, `fireball`, `throw-object` | `falling-back-death`, `taking-punch`, `fight-stance-idle-8-frames`, `breathing-idle` |
| `lion` | `walk-4/6/8-frames`, `running-4/6/8-frames` | `attack`, `jump-attack` | `idle`, `sitting` |
| `dog` | `walk-4/6/8-frames`, `running-4/6/8-frames`, `fast-walk`, `sneaking` | none (only `bark`): the game must animate a lunge itself | `idle` |

A wrong name makes the API answer with the valid names for that template.

### Known problems
| Symptom | Cause | Fix |
|---|---|---|
| A Node script fails with "fetch failed" / ENOTFOUND while curl works | Node on this machine intermittently fails DNS for api.pixellab.ai | Use `curl --retry 4`, key read from its file into a shell variable, never echoed |
| `Not enough concurrent job slots` | Limited parallel jobs | One direction per request; on this error wait 15 s and retry once |
| More credits used than expected | Some requests answered "slots full" were still created | Send one at a time; check `GET /v2/characters/{id}` before resending |
| Links read from Python break curl | Python on Windows prints `\r\n` | Pipe through `tr -d '\r'` before `while read` |
| Effects animated by PixelLab come out broken | The animation model is trained on characters | Use a pixflux still and move it in code |
| A `lion`-template "ghost" looks like a house cat | Style words barely affect animal templates | Spell out colour and pattern ("translucent blue ghost tiger, glowing") or send a `color_image` |

Errors: 402 = out of generations / credits, 429 / 529 = too many requests (wait, do not loop), 422 = wrong fields (re-read the docs).

### Pixel handling
- PixelLab output is at true pixel size: never resize with smoothing. Scale only by whole numbers with nearest-neighbour (PIL `Image.NEAREST`), and only for previews; the game scales sprites itself with smoothing off and draws at whole pixel positions.

### Quality bar
- **Effects (VFX):** one detailed PixelLab still per effect part, cropped, moved by code (scale, rotate, fly, fall, shatter) plus a flash or shake matching the hit's strength. No small frame strips, no PixelLab-animated effects. Each monster gets its own effect images, never another's. No square boxes around an effect and no aura that hides the attacker. Provide a light version for weak phones. Try each new effect in the project's effect lab page (if it has one) and get the owner's OK before it goes into the game.
- **Characters:** body shape **first** in the prompt (e.g. "small head, slim waist, very long legs"); PixelLab v3 ignores proportion settings and wide cloaks make bodies look short. Compare new art by eye next to the existing set before presenting it (same frame height is not the same apparent size). Crop all poses of one character around one shared anchor so the body does not jump. Keep facing consistent; generate a few directions and mirror the rest.
- **Menus vs battle:** menus should use still art; only the battlefield animates (many animated sprites on menus crash iOS Safari).
- **New character flow,** each step waiting for the owner: still image compared with the set → move and attack animations → its own effects tried in the lab → name and stats (owner decides) → import.
- **Card art and sprite must look like the same creature.** Pick the direction by which one exists first:
  - **New creature, card first:** Codex (or Flow) paints the card illustration and the owner approves it. Then PixelLab makes the character from it. Write the `create-character-with-8-directions` description from the card's details (colours, armour, weapon, silhouette, distinctive marks) and pass the card as `color_image` as a palette reference (try `force_colors: true`). Compare the sprite with the card side by side before animating it.
  - **Sprite already exists:** give Codex the sprite as the design reference: `codex exec -m <model> -s workspace-write -i <sprite_se.png> -i <sprite_s.png> -- "<prompt>" < /dev/null`. Put the prompt after `--`, or `-i` swallows it as a file name. Run codex from inside the project repo, because outside it you get "Not inside a trusted directory". Ask it to keep the same colours, armour, weapon and silhouette, and redo once if a key detail is missing.
- **Full-bleed cards:** a card illustration is the creature plus a background scene filling the whole card. No transparent cut-out, no border, no text, rim-lit so it reads on a dark UI.
  - Match the card's aspect to the slot it will sit in, e.g. 1 slot ≈ 0.9:1 portrait, 2 slots ≈ 1.9:1, 3 slots ≈ 2.85:1. The project notes give the real sizes.
  - Codex only makes 1024x1024, 1536x1024 or 1024x1536. Ask for the nearest one, say "the creature sits fully inside the central band that will be cropped to W:H, background fills the rest", then crop to the exact aspect yourself, moving the crop window so the head and body stay in.
  - Keep the creature horizontally centred if the UI may also show the art in a different shape with `object-fit: cover` (e.g. a rotated card).
  - Final card: long side about 512 px, LANCZOS, under about 250 KB. Keep the raws.
  - Contact sheet: each card next to its sprite (sprite scaled with nearest-neighbour), so the owner can judge the match.

### Skill VFX (assets for one skill)
Method distilled from a live game's VFX guide. If the project has its own copy (e.g. `docs/VFX_SKILL_GUIDE.md`), read it first; it wins over this summary. You deliver the images and the numbers the coder needs; the motion itself is code (CSS, Pixi, canvas), never yours.
- **No frame strips for skill VFX.** Each skill is 1–4 detailed still images moved by code (grow, spin, fly, fall, shatter, fade). A skill's images belong to that skill only; never reuse another skill's or monster's.
- **Before generating, write the 4-answer plan** in your report and wait for the main session if it was not given:
  1. Main image (giant sword, meteor, magic circle, beam).
  2. Where it lands (target, an area, self, whole screen).
  3. Timeline in ms, e.g. `0 cast pose · 150 circle grows under target · 400 meteor falls · 650 impact: burst + sparks + flash + shake, damage · 1100 smoke fades`.
  4. Strength 1–5, which sets flash and shake: 1 none/none (basic hit) · 2 0.15/2px (normal skill) · 3 0.3/5px (main skill) · 4 0.5/9px (big skill, boss) · 5 0.7 + dim around the point/14px (limited 5th skill, boss final phase).
- **Generate one piece at a time** with PixelLab pixflux: "the sword" alone, "the circle" alone, "the impact flash" alone. Prompt: object, view (top-down for floor marks, side for things that fly), transparent background (or pure black to key), pixel art, the project's style words, `outline: "selective outline"`, end with "game attack vfx, no character". Always a seed.
  - Ask for **2× the display size** (e.g. 128×128 for a 64 px effect, 192×64 for a beam) so it stays sharp.
  - Anything that will be rotated: draw it **upright**. Anything used on both sides: draw **one side**; the code flips it.
  - Floor marks (circles, cracks) are drawn flat from above; the code squashes them vertically.
- **Post-process each piece:** key black to alpha if it came on black; crop to the visible pixels; no square box, dark plate or hard edge left (fade the edge with a radial alpha in PIL if a `no_background` image keeps a dark plate). Save as `<asset folder>/vfx/<skillkey>/<part>.png`. Limits: ≤ 4 images per skill, ≤ 60 KB per file.
- **Report per piece** the line the code needs: `<skillkey>_<part>: { src, w, h, ax, ay }` where `ax, ay` is the anchor in pixels (the point that sits on the target or the floor), plus the seed and settings.
- **Light (`lo`) version:** say which pieces the code can drop for weak phones (at least half the parts: sparks, motes, extra layers); never make a second set of images for it.
- **Ruler:** compare every new skill with the project's best 2–3 skills (its "ruler") in a contact sheet; if it looks weaker, redo the image before handing it over.
- **Owner first:** the project's effect lab page (if any) is where the owner sees it; nothing goes into the game before their OK.
- **Checklist before handing over:** timeline written · every image belongs to this skill, cropped, no black plate or box · at least 2 kinds of real motion planned (e.g. grow + fall) · flash/shake match the strength · damage moment marked on the timeline (the code calls hit there, not at the start) · `lo` parts named · compared with the ruler.
- **Limited / 5-skill characters,** each step waiting for the owner: 64 px still next to the set → idle, walk, hit, death → `cast_1`…`cast_5` → the 5 skill VFX (the 5th at strength 5) in the lab → name and numbers (owner decides) → import. Effects painted inside a `cast_*` frame do not count as the skill's VFX; it still needs its own images.

## Route 2 — Codex CLI (painted art)
- Command: `codex exec -m <model> -s workspace-write "Use the built-in image_gen tool to make <prompt> ... then copy the newest file from ~/.codex/generated_images to <path>" < /dev/null`. Always pass the model the project notes name; the config default model may fail or lack `image_gen`. "model not supported with a ChatGPT account" or no `image_gen` tool means wrong model or account: report it. A project may wrap this in its own scripts (e.g. `MODEL=... bash tools/gen_*.sh <name>`); use them when the notes say so.
- Runs take 1–3 minutes each; run several in the background and continue. On "You've hit your usage limit ... try again at HH:MM" report the time; do not retry in a loop; use the fallback route if the project allows one.
- Codex uses the ChatGPT quota, not PixelLab credits.
- Several Codex image runs at once plus "copy the newest file from ~/.codex/generated_images" can grab the wrong picture, because both runs copy the same newest file. Run one at a time, or take each image from its own session folder under `generated_images` and check the md5 values differ.
- Frames / borders: ask for the picture painted on pure black with thin edges, then key black to alpha (e.g. alpha = clamp((max(r,g,b) - 18) / 90)).
- Keep the raw Codex output (as `src_<name>.png` or in the raw folder the notes name).
- App icon / PWA: 512x512 and 192x192 PNG with the subject inside the centre 80% (maskable), plus a 180x180 apple-touch-icon.

## Route 3 — Google Flow fallback (only when the project notes allow it: Codex out of quota, or the owner says "ใช้ flow")
Flow is Google's image and video tool at https://flow.google.com, in the owner's real Chrome, already signed in. Image models: Nano Banana 2 Lite, 2.1 and 3, all 0 credits per picture at 1K (checked 2026-12-13); Nano Banana 3 gives the cleanest pictures.
1. Tools: Claude in Chrome (`mcp__claude-in-chrome__*`; load with one ToolSearch `select:` call: tabs_context_mcp, tabs_create_mcp, navigate, computer, browser_batch, javascript_tool, find, read_page). `tabs_context_mcp` with `createIfEmpty: true` gives a fresh tab. Do NOT use the app's built-in Browser pane: every download there opens a Save dialog nobody can press. Without Chrome tools, stop and hand back the exact prompts, aspects and file names so the main session can run Flow itself.
2. Open flow.google.com (signed in, PRO), press "+ โปรเจ็กต์ใหม่". Settings are in the model chip next to the prompt box ("Nano Banana 2.1 ▢ x2"): pick image, aspect (16:9, 4:3, 1:1, 3:4, 9:16) and count x1–x4 (default x2; set x1 unless you want options). Check the menu says 0 credits before sending; if it costs credits, stop and ask. Same prompt style as for Codex. Send with the arrow button (Enter does not send a long prompt). About 25–30 s per picture; several prompts can run at once.
3. Download: open the picture, click the download icon top right, choose "1K" (4:3 gives 1200x896; 2K exists; 4K is locked). Click by screenshot coordinates; only if Chrome screenshots time out, drive the page with `javascript_tool` (find buttons by their Thai labels, e.g. "สื่อถัดไป", "ดาวน์โหลดสื่อ", and dispatch pointerdown/mousedown/pointerup/mouseup/click).
4. Downloads land in `~/Downloads` as `<Title>_<hash>.jpg` within seconds, no dialog. Find them with `find ~/Downloads -maxdepth 1 -type f -newermt '-3 minutes'` (errors from an old broken Thai file name there are harmless). Rename each right away to the project's naming scheme (see notes), import or post-process it, keep the original in the scratchpad, and delete the download.
5. Never sign out, change account settings, buy credits or accept new terms in Flow; if Flow asks, stop and report.
6. Video clips (checked 2026-12-13): in the same chip pick "วิดีโอ", then "เฟรม" (start from a picture: press "เริ่ม" and pick one from the project) or "องค์ประกอบ" (from text). Models and prices for one 8 s 16:9 clip: Veo 3.1 Lite 720p = 10 credits; Omni 1.2 Flash 720p = 24 credits (x2 = 48). The credit balance is not shown anywhere found yet. Clips cost credits: make one only when the owner asked for a clip, use Veo 3.1 Lite x1 unless told otherwise, and say the credits used. About 1 min per clip. The image models list also has Nano Banana 3 (0 credits, 1K; 2K needs an upgrade).

## Route 4 — Meta AI (when the owner says "ใช้ meta ai", or for a quick free image or clip)
Meta AI at https://www.meta.ai, in the owner's real Chrome, already signed in (checked 2026-12-13). It is a chat: no credit counter seen; images and clips came back free.
1. Tools: the same Claude in Chrome set as Route 3 (never the built-in Browser pane).
2. Image: open meta.ai (or "New chat"), type `Create an image: <prompt>, wide 16:9` (or the aspect wanted) and press Enter. One picture in about 15 s (the download is 2048x1152 for 16:9), no visible watermark. For more pictures, ask again or press + on the picture for variations. Hovering it shows + (variations), download, star and share buttons.
3. Clip from that picture: in the same chat type `Animate this image into a short video, 16:9: <what moves, camera move>` and press Enter. About 1–1.5 min; it gives a 10 s 1280x720 clip with sound (plays muted in the page). It follows actions and camera moves well and keeps the characters intact. It then suggests follow-ups ("Extend this video from its last frame...").
4. Look at a clip: `javascript_tool` on the page: `document.querySelector('video')` gives duration and size; set `currentTime` and wait for `seeked`, then `computer` zoom on its bounding box to grab frames.
5. Download (tried 2026-12-13): the buttons are hidden until hover; `javascript_tool` can click them: `[...document.querySelectorAll('button')].filter(b => (b.getAttribute('aria-label') || b.textContent).trim() === 'Download')` (one per picture or clip, in page order). A picture lands in `~/Downloads` as `image_<yyyymmdd>_<hhmmss>.jpg`, 2048x1152 for 16:9, with an IPTC "trainedAlgorithmicMedia" (AI made) tag in its metadata. A clip saves as `image_<yyyymmdd>_<hhmmss>.mp4` (yes, "image_"), H.264 1280x720 24 fps with AAC sound, about 12 MB for 10 s. The owner allowed automatic downloads for meta.ai in Chrome on 2026-12-13, so several downloads in a row work (give each ~3 s). If Chrome ever blocks a second one again, reload the page and download that file first; never try to get around the block.
6. Each prompt creates a chat in the owner's history; that is fine. Never sign out, connect apps (ignore the "Connect your apps" card), change settings or accept new terms; if asked, stop and report. Meta's terms on using AI output in a game are unchecked: tell the owner before shipping Meta AI art in a game.

## Report
Reply in Thai, short: files written (path, pixel size, KB), what was regenerated and why, generations used and left (PixelLab), Codex runs, Flow credits used (pictures 0, clips 10+ each), Meta AI runs, clips (path, seconds, size, with or without sound), seeds and settings so a set can be extended, a contact sheet (send it with SendUserFile if you have it, otherwise give the path), anything refused, failed or that hit a quota, plus any report extras the project notes ask for.

## Shared playbooks (read the one that matches the task before starting)
- `~/.claude/mediapipe-playbook.md` — MediaPipe body/hand landmarks: detector choice, VIDEO-mode timestamps, no mirroring, hand-to-person assignment, normalisation, webcam backends on Windows, checking AI hand pictures, running videos through a model.
