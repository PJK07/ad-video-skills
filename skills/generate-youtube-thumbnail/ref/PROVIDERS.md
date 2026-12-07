# Providers: how the skills reach a generator

Every skill in this pack describes generation in **neutral steps**:

1. **Upload** each local reference (image, video, audio) to the provider.
2. **Generate** an image, video or audio clip with a chosen model and settings.
3. **Wait** until the job finishes.
4. **Download** the result to `outputs/<run-name>/`.
5. **Check** the result (image QA, dialogue, duration) before moving on.

This file maps those steps to a real provider. **Higgsfield** (MCP connector) is the default. Any other generator works if you fill in the "Other providers" table at the bottom.

## Neutral settings used in the skills

The skills use these names. Translate them with the table for your provider.

| Neutral name | Meaning |
|---|---|
| `model` | Canonical model name from the model map below (e.g. Seedance 2.0) |
| `prompt` | The full text prompt, including any dialogue lines |
| `start_frame` | Image the video must start from (animate this exact picture) |
| `end_frame` | Image the video must end on |
| `reference_images` | Images that guide subject, style or product, but are not the first frame |
| `reference_videos` | Video clips that guide motion or style |
| `reference_audios` | Audio clips that guide voice or music |
| `audio` | Whether the video model also generates sound and speech |
| `duration` | Seconds |
| `aspect_ratio` | `9:16`, `16:9`, `1:1`, `4:5` and so on |
| `resolution` | `480p`, `720p`, `1080p` for video; `1k`, `2k`, `4k` for images |
| `variants` | How many versions of the same request to make |

## Model map

Canonical names are the ones the prompt libraries are written for. The Higgsfield id is what you pass as `model`. Check live limits with `models_explore` (`action: get`, `model_id: <id>`) before the first call in a session: providers change limits often. (Map checked against the live Higgsfield catalog on 2026-12-07.)

### Video

| Canonical model | Higgsfield id | Duration | Inputs | Notes |
|---|---|---|---|---|
| Seedance 2.0 | `seedance_2_0` | 4–15 s | start_frame, end_frame, reference_images (≤9 total with frames), reference_videos (≤3), reference_audios (≤3) | Main model for UGC, product hero, premium reveal, lookbook, walkthrough, Pixar and claymation beats. `generate_audio` on by default. `mode: fast` for cheap tests (480p/720p only). |
| Seedance 2.0 Mini | `seedance_2_0_mini` | 4–15 s | same as 2.0 | Cheap drafts. |
| Seedance 2.5 | `seedance_2_5` | 4–30 s | `mode: t2v` (text only) or `omni_reference` (any refs, ≤30 images), plus `video_edit` and `video_extension` | Higgsfield's default video model. Use when a single clip must run longer than 15 s. |
| Kling 3.0 | `kling3_0` | 3–15 s | start_frame, end_frame | B-roll and product motion without speech. |
| Kling 4.0 | `kling4_0` | 3–30 s | start_frame, end_frame, reference_images, reference_videos | Newer Kling; use when the user asks for Kling and needs references. |
| Veo 3.1 | `veo3_1` | 4, 6 or 8 s | start_frame only | Photoreal talking person with native audio. 16:9 or 9:16 only. `variant: veo-3-1-preview` for best quality. |
| Grok Video | `grok_video_v15` | 2–15 s | start_frame, reference_images, reference_audios | |
| Sora 2 | **not on Higgsfield** | | | Use Veo 3.1 (short, photoreal speech) or Seedance 2.5 (up to 30 s). The Sora prompt guide still applies to both. |
| Lip-sync an existing video to new audio | `sync_so` | from input | input_video, input_audio | Replaces the old "talking avatar / audio-driven" flows. |
| Motion transfer from a reference video | `hf_mult_motion_control` | from input | reference_images, reference_videos | "Make my product/character move like this video." |
| Swap a product inside an existing video | `hf_mult_replace_object` | from input | reference_images + one video | Fast route for clone-ad when the structure should stay identical. |

### Image

| Canonical model | Higgsfield id | Max reference images | Notes |
|---|---|---|---|
| Nano Banana 2 | `nano_banana_2` | 14 (safe working cap) | Default for photoreal stills, start frames, product-in-hand, multi-reference blends. Supports `mask` for inpaint edits. |
| Nano Banana Pro | `nano_banana_pro` | 14 | Higher quality, best identity lock, clay and material realism, text and diagrams. Costs more. |
| ChatGPT Image 2 | `gpt_image_2` | role `image` | Dense text, UI mimicry (chat threads, iOS dialogs, tables). |
| ChatGPT Image 2.6 | `gpt_image_2_6` | 16 | Higgsfield's default image model and the successor to Image 2. Use it for the "ChatGPT Image" route unless the user names Image 2. `quality: high` for ad finals. |
| Character sheet / identity-safe edit | `seedream_5_5` | 10 | Higgsfield recommends it for character sheets and for edits that must keep everything else unchanged. |
| New photoreal person from text | `soul_2` | 1 | AI-influencer hero portraits. |

Image aspect ratios: Higgsfield accepts far more than Arcads did (`1:1`, `4:5`, `2:3`, `3:2`, `9:16`, `16:9`, `21:9`…). Ignore any advice in the guides to "fall back to 1:1 and crop" unless the chosen model really lacks the ratio.

### Audio

| Need | Higgsfield | Elsewhere |
|---|---|---|
| Voiceover / narration | `generate_audio` with `model: seed_audio` (voices from `list_voices`), or `model: text2speech_v2` + `variant: elevenlabs` | ElevenLabs connector or the bundled `generate-vo-elevenlabs.sh` |
| Music bed | `generate_audio` with a music model from `models_explore(type: audio)` | bundled `generate-music-elevenlabs.sh` |
| Sound effects | `generate_audio` with `model: mirelo_text_to_audio` | |

## Higgsfield: the five steps

1. **Upload:** `media_upload` with the file name(s) → `curl -X PUT --data-binary @<file> "<upload_url>"` for each → `media_confirm` with the returned ids. Use the confirmed **media id** (not a URL) as `medias[].value`. A finished job id can also be passed as `medias[].value`; that is how a still feeds the next video without downloading and re-uploading it.
2. **Generate:** `generate_image` / `generate_video` / `generate_audio` with
   `params: { model, prompt, aspect_ratio, duration, resolution, medias: [{ value, role }], ...model-specific }`.
   Role names: `start_image`, `end_image`, `image_references`, `video_references`, `audio_references` (some older models use role `image`; the model's `medias[].roles` in `models_explore` is the source of truth).
   - Variants of the same request: `count: 2–4`.
   - 2–12 **different** requests (storyboard beats, a batch of ad variants): `generate_image_batch` / `generate_video_batch`.
3. **Wait:** `jobs_wait` with the job ids (max 12 at a time, 15 s per call; repeat while `all_terminal` is false). Single generations show their own progress widget.
4. **Download:** take each result URL and save it with `curl -L -o outputs/<run>/<name>.<ext> "<url>"`.
5. **Cost before generating:** `estimate_video_cost` / `estimate_image_cost` / `estimate_audio_cost` take the same `params` and return a real quote plus a `quote_ref`. Generate with `params: { ref: "<quote_ref>" }` to run exactly what was quoted.

Rules that come with the connector:
- If a call times out, the job may still have started. Do not resubmit; look up the job first.
- If the server answers with `unlim_choice`, ask the user which balance to spend before calling again.
- Optional organisation: create one Higgsfield project per session (`create_project`) and pass its `default_folder_id` as `folder_id` on every call. This replaces the old dated "Arcads API - YYYY-MM-DD" folder.

## Mapping from the original Arcads flows

| Old Arcads flow | Do this instead |
|---|---|
| `POST /v2/videos/generate` (any model) | `generate_video` with the Higgsfield id from the model map |
| `POST /v2/images/generate` | `generate_image` |
| Presigned upload → `filePath` | `media_upload` → PUT → `media_confirm` → media id |
| `startFrame` | role `start_image` |
| `referenceImages` / `referenceVideos` / `referenceAudios` | roles `image_references` / `video_references` / `audio_references` |
| `refImageAsBase64` | upload the image, pass it with role `image_references` |
| `audioEnabled` | `generate_audio` param on the video model |
| Poll `GET /v1/assets/{id}` / `GET /v1/videos/{id}` | `jobs_wait` |
| B-roll (`/v1/b-roll`) and Scene (`/v1/scene`) | Kling 3.0 or Seedance 2.0 with a no-dialogue prompt |
| Sora 2 remix | Seedance 2.5 `mode: video_edit` |
| Scripts + actors, OmniHuman, audio-driven avatars | Seedance 2.0 with dialogue in the prompt, or Veo 3.1; to drive a face with a recorded voice, generate the video, then `sync_so` with the audio |
| `logs/arcads-api.jsonl` credit history | the provider's own estimate tool; keep `logs/generations.jsonl` (below) for your records |
| Products and folders in the Arcads dashboard | `references/products/` locally, plus an optional Higgsfield project |

## Logging (any provider)

Append one line per generation to `logs/generations.jsonl`:

```json
{"ts":"2026-12-07T10:00:00Z","provider":"higgsfield","model":"seedance_2_0","kind":"video","duration":12,"aspect_ratio":"9:16","resolution":"720p","audio":true,"refs":{"start":1,"images":0,"videos":0,"audios":0},"prompt_words":140,"job_id":"…","cost":"…","status":"completed","output":"outputs/run/clip-1.mp4"}
```

Never log API keys or the full prompt text.

## Other providers

The skills work with any generator that takes a prompt plus reference media. Fill one row per model you use and the agent will follow it the same way.

| Canonical model | Provider | How to call | Upload method | Wait method | Cost check |
|---|---|---|---|---|---|
| Seedance 2.0 | fal.ai | `FAL_KEY` + the fal model id | public URL or fal storage | fal queue status | fal pricing page |
| Kling 3.0 | Kling direct API | `KLING_API_KEY` | URL / base64 | task status | Kling console |
| Veo 3.1 | Google / fal.ai | | | | |
| Voiceover | ElevenLabs | connector or `generate-vo-elevenlabs.sh` | — | — | ElevenLabs usage |
| _your model_ | _provider_ | | | | |

When a provider lacks a feature a prompt library assumes (for example no `end_frame`, or fewer reference slots), tell the user and pick the closest model in the map rather than silently dropping the input.
