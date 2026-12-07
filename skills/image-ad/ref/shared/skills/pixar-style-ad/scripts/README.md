# Pixar-style ad — pipeline scripts

Local post-production scripts that back the [guide](../prompting/guide.md): voiceover, music, trimming, captions and final mix. The image and video generation steps run through your provider (see [PROVIDERS.md](../../../../PROVIDERS.md)), not through scripts. Copy these into a per-run directory and edit prompts/timings/durations to fit your campaign.

## Prerequisites

- A connected image/video provider (Higgsfield by default) — see [PROVIDERS.md](../../../../PROVIDERS.md)
- `ELEVENLABS_API_KEY` in `.env`
- `ffmpeg` (Homebrew build is fine for video, but the Pillow caption renderer is used because Homebrew ffmpeg ships without `libass` / `drawtext`)
- `python3` with `Pillow` (`pip install Pillow`)
- `jq` (`brew install jq`)

## Per-run setup

```bash
export RUN_DIR="$HOME/runs/$(date +%Y-%m-%d)-<campaign-slug>"
mkdir -p "$RUN_DIR"/{stills,clips,vo-beats,captions-png,references}
```

## Pipeline order

1. **Lock the cast sheet + write the 4-beat script** — see [guide](../prompting/guide.md). Storyboarding is human work; everything below assumes you have approved 5-7 stills' worth of prompts and per-beat VO copy.
2. **Generate the stills** — one ChatGPT Image call per beat (batch them), with prior approved stills as references for character continuity. Save to `$RUN_DIR/stills/`.
3. (manual) QA the stills. Regenerate any with defects.
4. **Animate** — one Seedance 2.0 image-to-video call per (still × variation), with the still as `start_frame` and audio on (gives you SFX to blend in later). Batch them, wait, save to `$RUN_DIR/clips/`.
5. (manual) QA the clips. Pick favorite take per beat.
6. **`restitch-tight.sh`** — trim each chosen clip to roughly its VO line length (no dead space) and concat with audio preserved.
7. **`generate-vo-elevenlabs.sh`** — generate ONE VO clip per visual beat so timing snaps to cuts. Use `A.I.` (with periods) for fluid acronym pronunciation; `A I` reads as separated letters.
8. **`generate-music-elevenlabs.sh`** — compose a 30-60s instrumental bed. Prompt for the genre that fits your audience, not generic "uplifting." Will be mixed at ~10%.
9. **`render-captions.py`** — emit one transparent PNG per caption with timing in `schedule.tsv`. Edit the `CAPTIONS` array to match VO word-for-word.
10. **`final-assembly.sh`** — final ffmpeg mix: video + per-beat VOs (at their offsets) + music (low) + original Seedance audio as SFX bed + caption PNG overlays.

## Key conventions baked in

- **No dead space:** trim each clip to ~0.5s longer than its VO line. Original 4s Seedance clip becomes ~2.5-3.5s. See [`restitch-tight.sh`](restitch-tight.sh).
- **VO per visual beat, not per script paragraph:** generate one short ElevenLabs file per visual cut and `adelay` each to its cut time. A single long VO file always drifts. See [`generate-vo-elevenlabs.sh`](generate-vo-elevenlabs.sh).
- **Captions per beat, position decided by where the character lives:** if the character fills the lower half of the frame (laptop reveal, full-frame mascot), captions go **top**; if the character lives upper-center (dashboard close-ups), captions go **bottom**. Caption text matches VO verbatim. See [`render-captions.py`](render-captions.py).
- **Audio mix:** VO 100%, Seedance SFX 28%, music 10%. See [`final-assembly.sh`](final-assembly.sh).
- **Caption renderer is Pillow + ffmpeg overlay, not libass.** Homebrew ffmpeg ships without `subtitles` / `drawtext` filters. Pillow + transparent PNGs is the workaround.

## Example prompts

Reference prompts from a real run (Mr Paid Social Pixar ad, May 2026) are in [`example-prompts/`](example-prompts/) — useful as a template for prompt structure, voice/SFX choices, and beat structure.

## Cost reference

On the original Arcads backend a single 7-beat ad ran ~$75 (image stills + 21 Seedance clips at 3 variations per beat). Quote your own provider before starting + negligible ElevenLabs cost on the starter tier. Re-runs are cheaper since the storyboard is the expensive iteration loop.
