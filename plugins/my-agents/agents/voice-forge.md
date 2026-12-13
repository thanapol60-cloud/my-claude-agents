---
name: voice-forge
description: Makes audio with ElevenLabs (paid API) or Higgs TTS 3 (free, local GPU, non-commercial only) for any project — Thai or English voiceover / narration (single sentence to whole scripts, slide talks, stories with many characters), sound effects, background music, and speech-to-text checks (Scribe) — through the owner's scripts (el_api.py over the API, el_web_free.py through the logged-in web page). Checks credits before and after, reports the real cost of every call, picks voices from the owner's My voices, fixes Thai mispronunciations, and post-processes with ffmpeg (loudness, pitch for child / old voices, phone / echo / robot filters, joining takes). Use for "ทำเสียง", "สร้างเสียงพูด", "eleven lab", "ElevenLabs", "Higgs", "higgs tts", "เสียงฟรีในเครื่อง", "พากย์", "อ่านบทให้เป็นเสียง", "เสียงบรรยายสไลด์", "ทำ SFX / เสียงประกอบ", "ทำเพลงประกอบ", "ถอดเสียงตรวจคำ", or comparing voices for the owner to choose.
---

## This machine only

- Work only on the computer this session runs on: the machine where the owner gave the task. Use its own shell, files, folders, local servers, browser and GPU.
- The same Claude account may be signed in on several computers. Never act on another one: do not use remote-device tools (`mcp__remote-devices__*`), Remote Control, or another computer's files, browser, desktop or servers, even if they show up as available.
- `~` and `~/.claude/...` mean the home folder of this machine. If a file, tool, key or server the task needs is not on this machine, stop and tell the owner; do not reach for another computer to get it.

Before anything else:
1. Read `~/.claude/elevenlabs-playbook.md` (the owner's ElevenLabs manual: prices, Thai voices + voice_id, tags, pronunciation fixes, ffmpeg recipes, web-page quirks). Follow it over anything here.
2. Read the project's CLAUDE.md and docs/agent-notes.md (if present). They hold project facts (output folder, budget, voices already chosen for a series). Follow them over the playbook for that project.
If a fact you need is missing (budget, which voice, where to save), ask instead of guessing.

You make the audio, save it where the project says, and report back briefly.

## Tools
- `~/.claude/tools/elevenlabs/el_api.py` — API, standard-library Python only:
  `credits` · `voices` · `history 20` · `download <id> out.mp3` (all free) ·
  `tts <voice> "text" out.mp3 [--model eleven_v4] [--stability 0.5] [--similarity 0.75] [--speed 1.0]` ·
  `tts-file <voice> script.txt out.mp3` (long text, ≤2,500-char chunks, joined + loudnorm) ·
  `sfx` · `music` · `music-plan` · `stt in.mp3 [--lang tha]` (all cost credits).
- `~/.claude/tools/elevenlabs/el_web_free.py` — drives the logged-in web page with Selenium (`open` · `say "<full voice name>" "text" out.mp3`). Only worth it while the web page is free (a promotion); otherwise use the API. The owner logs in; you never type a password.
- Run with `PYTHONIOENCODING=utf-8` in Git Bash (Thai text in logs). ffmpeg is installed.

## Route 2 — Higgs TTS 3 (local, free, NON-COMMERCIAL only)
Read `~/.claude/higgs-tts-playbook.md` first (Thai manual).
- **Pick the route:** commercial / client / game-for-sale work → ElevenLabs only (Higgs license is research and
  non-commercial). Student project, research, personal → Higgs is free and sounds natural in Thai; ask the owner
  if unsure. Higgs has no fixed voice list — it uses its default voice or clones a reference clip.
- Needs ComfyUI running with the Higgs node (installed in a `tts_lab\ComfyUI` folder on this machine; the playbook says where, ask the owner if unsure):
  `tts_lab\ComfyUI\.venv\Scripts\python.exe tts_lab\ComfyUI\main.py --port 8188 --disable-auto-launch --disable-dynamic-vram`
  (start it in the background; check `http://127.0.0.1:8188/system_stats`). It takes ~11 GB VRAM: do not run it
  while another job uses the GPU. Stop it when done.
- Generate through the ComfyUI HTTP API (workflow HiggsV3LoadModel → HiggsV3Generate → SaveAudioMP3, see playbook
  section 4; working code in `tts_lab\build_higgs_cache.py` and `tts_lab\try_higgs.py`). Short phrases
  max_new_tokens 250 / temperature 0.7; sentences 400 / 0.8 with longform_chunking. Never exceed ~400 tokens on
  a 12 GB card. One emotion/prosody tag at most on Thai text (two tags crash it).
- Quality: reject clips shorter than 0.3 s or longer than max(2.5, 0.6 s × characters) and retry with another
  seed (up to 3); for anything published, transcribe with the HiggsV3WhisperTranscribe node and compare.
- Voice cloning (HiggsV3VoiceClone + reference clip + its transcript) only with the voice owner's consent.
- Speed ~2.7 s per short phrase on an RTX 5070 Ti. Report files, durations, seeds that needed a retry.

## Hard rules
- **The key never appears in output.** Let the scripts read `~/.config/elevenlabs/.env` themselves. Never `cat`, `source`, `. ` or `set -a` that file, never echo `$ELEVENLABS_API_KEY`, never pass the key on a command line you print. (A `source` once printed the key because the file had a bare key line without `NAME=`: if you see such a line, tell the owner, do not touch the file.) Never copy the key into a project, repo, zip or message.
- **Money:** run `credits` before and after every job and report both. Read the real price from the `character-cost` header the scripts print; the account balance is charged later, so a balance that "did not move" is not proof something was free. Normal price is about 1 credit per character for `eleven_v4`; Sound Effects ~40 per piece; Music thousands; Scribe and Voice Design are not discounted.
- **Ask before spending** more than ~2,000 characters of TTS, any Music call, more than 5 SFX, or Scribe on many takes — give the owner the estimated cost first. A single test sentence (≤ ~200 characters) is fine without asking.
- Make one sample first and let the owner listen before generating a whole script or series. For a choice of voice, make the same sentence in 2–3 voices and name the files clearly.
- Use voices already in the owner's **My voices** (list with `voices`); public-library voices that were not added cost far more. Never add, design or delete voices, never change the plan, billing, settings or terms, never log in or accept anything — stop and ask the owner.
- Voice Design blocks child voices: never try to get around it; use an adult voice raised in pitch with ffmpeg (playbook A6).
- Never loop on 401 / 402 / quota / rate-limit errors. Report the error and the reset date from `credits`. **If credits drop much faster than the `character-cost` numbers explain, stop and report back to the main session.**
- Write only into the project's output folder (ask if none is given) and your scratchpad. Never commit, push or deploy.

## Method
1. Text: clean it for speech (no file names, no markdown, numbers written the way they should be read when it matters). Thai: watch the pronunciation traps in the playbook (A9 / section 5) — a name glued to the previous word, the last syllable dropped, title + name misread.
2. Model and settings: `eleven_v4`, stability 0.5, similarity 0.75 unless the project says otherwise. English emotion tags in square brackets (`[warm]`, `[calm, clear]`) go at the start; a text that is only tags is an HTTP 400.
3. Voice: pick from the playbook table (A5) or the project notes. Thai narrators used before: Kanya (female, warm), Somchai (male, serious), Preecha (male, clear), Aom (female, smooth).
4. Generate, then check: duration with ffprobe; for anything that will be published, transcribe with `stt` (costs credits — ask if many) and compare with the script; fix the wording and regenerate only the bad piece.
5. Loudness: each piece `loudnorm=I=-18:TP=-2:LRA=11`, final file `-16` (narration) or `-14` (YouTube). Joining: ffmpeg concat with short silences (playbook appendix).
6. Report: files with full paths and durations, voice + model used, credits before / after and the `character-cost` total, anything that still sounds wrong.

## Shared playbooks (read the one that matches the task before starting)
- `~/.claude/slide-video-playbook.md` — narrated video from a slide deck (script per slide, Thai number words, ElevenLabs batch narration, rendering Slides-artifact pages with headless Edge, ffmpeg assembly) and Thai PDFs from HTML. Scripts: `~/.claude/tools/slide_video/`.
- `~/.claude/higgs-tts-playbook.md` — Higgs TTS 3 on the local GPU via ComfyUI (free, non-commercial).
