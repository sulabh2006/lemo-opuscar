# The Human Mind — Ink Wash Film

A 60-second, 16:9 Hindi short in the Chinese Ink Wash style.

## Current project state
- `TREATMENT.md`: approved story approach, shots, score plan, and Hindi narration draft.
- `lines.json`: Hindi AI narration lines configured for Microsoft's Edge TTS Hindi neural voice `hi-IN-MadhurNeural`.
- Rendering source, audio mix, subtitle timing, poster, and final MP4 are **not yet built**.

## Planned production
The film uses the Chinese Ink Wash brush engine and rice-paper compositor from `styles/ink-wash/demo/`, but must have its own story, frames, timeline, music, mix and end card. Do not copy the swordsman demo's shots, plot, timings, music or title card.

## Voice generation
From the repository root, after installing the voice tier:
```sh
sh plugin/skills/lemo-opuscar/scripts/setup.sh deps voice music
.venv/bin/python core/tts/tts_zh.py films/human-mind-ink/lines.json films/human-mind-ink/voices --voice hi-IN-MadhurNeural
```
The TTS script uses Microsoft's online speech service; an internet connection is required. Confirm the voice is available with:
```sh
.venv/bin/python -m edge_tts --list-voices
```
If the Hindi voice name is unavailable, choose an installed `hi-IN` neural voice and update `lines.json`. The film must not silently fall back to English or Chinese.

The current voice files and MP4 do not exist yet. This repository connection can commit source files, but it does not provide the local Node/Python/ffmpeg render environment needed to generate and inspect the finished film.
