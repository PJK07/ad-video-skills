---
name: generate-youtube-thumbnail
description: >-
  Generate high-CTR YouTube thumbnails using Nano Banana 2 (or any image model) on a connected generator, Higgsfield by default. Handles reference image upload, character likeness alignment, proven CTR-tested prompt formulas, and parallel batch generation. Use when the user asks to create a YouTube thumbnail, video thumbnail, A/B test thumbnail variations, or refers to thumbnail design with their face, brand assets, or product photos.
---

# Generate YouTube Thumbnail

A reusable workflow for creating YouTube thumbnails with Nano Banana 2 (through the provider in [PROVIDERS.md](ref/PROVIDERS.md)) with proper character likeness and proven CTR formulas.

## When to use this skill

Trigger on phrases like:
- "make me a YouTube thumbnail"
- "create a thumbnail for this video"
- "I need thumbnail variations / A/B tests"
- "remake this thumbnail with my face"
- "generate 10 thumbnail concepts"
- "thumbnail with [me / my product / my brand]"

## Read order

1. **This file** — workflow, decision tree, batch generation
2. **[shared/skills/generate-youtube-thumbnail/prompting/guide.md](ref/shared/skills/generate-youtube-thumbnail/prompting/guide.md)** — likeness alignment, expressions cheat sheet, prompt structure (shared across all generative-AI APIs in this portfolio)
3. **[shared/skills/generate-youtube-thumbnail/prompting/formulas.md](ref/shared/skills/generate-youtube-thumbnail/prompting/formulas.md)** — 5 proven thumbnail formulas with templates (shared)
4. **[PROVIDERS.md](ref/PROVIDERS.md)** — model ids, upload, batch generate, wait, cost

## Prerequisites

- The image provider is connected (Higgsfield by default, see PROVIDERS.md)
- Reference images on disk (NOT pasted in chat — chat-pasted images are NOT accessible to the API):
  - `face/` — 5+ photos of the subject (headshot + 3/4 angles + close-ups + expressions)
  - `logos/` — brand logos as files (as image files, not descriptions)
  - `products/` — clean product shots
  - `examples/` — real ad screenshots, comparison material
  - `style/` — example thumbnails the user wants to match aesthetically

If references are missing or the user pastes images in chat instead of saving them, **stop and ask the user to drop the actual files into a project folder** (e.g. `references/youtube thumbnail/`). Chat paste ≠ file on disk.

## Workflow

### 1. Gather requirements (in order)

Ask the user for any missing context, but only what you actually need:

1. **Concept** — what's the video about? Single concept, A/B variations, or specific recreation of an existing thumbnail style?
2. **Subject** — who is in the thumbnail (the user themselves, an AI character, no person)?
3. **Brand assets** — which logos / products / brand colors should appear?
4. **Text** — what should the title text say? Will text be baked in, or added in post (Canva/Photoshop)?
5. **Comparison material** — for "real vs AI" thumbnails, what real ad and what AI-generated ad?

### 2. Verify references exist on disk

```bash
ls "references/youtube thumbnail/"
```

If references are missing, ask the user to drop them. **Do not proceed with text-only descriptions for brand-specific items** (logos, branded products, branded apparel) — you'll get generic AI approximations that don't match the brand. Generic descriptions are OK for backgrounds, expressions, and clothing.

### 3. Quote cost and confirm

Quote one generation with the provider (Higgsfield `estimate_image_cost`, Nano Banana 2, 16:9) and multiply by the number of thumbnails:

> "Cost: N thumbnails × <quote> = <total> credits. Go?"

Wait for yes.

### 4. Pick a formula

See **[shared/skills/generate-youtube-thumbnail/prompting/formulas.md](ref/shared/skills/generate-youtube-thumbnail/prompting/formulas.md)** for the 5 proven formulas. Match the user's intent:

| User says... | Use formula |
|---|---|
| "Just me with my brand" / "branding thumbnail" | **Peace-sign / branding** |
| "Real vs AI" / "compare" / "before/after" | **Real vs AI comparison** |
| "Show the process" / "with the terminal" | **Terminal flow** |
| "Surprised face" / "shocked reaction" | **Reaction shock** |
| "Replace" / "alternative" / "swap out" | **Before/after split** |

### 5. Compose prompts

Follow the template in **[shared/skills/generate-youtube-thumbnail/prompting/guide.md](ref/shared/skills/generate-youtube-thumbnail/prompting/guide.md)**:

```
YouTube thumbnail, 16:9 landscape.
[SUBJECT — likeness block + clothing + framing + "no hands" if applicable]
Expression: [specific expression from expressions cheat sheet]
[LEFT visual element + reference]
[RIGHT visual element + reference]
Across the top in massive bold yellow block letters with thick black outline reads [TITLE].
Background: [color + glow]
Style: [aesthetic notes]
Avoid: distorted face, extra fingers, hands visible, blurry logos, generic face
```

**Always include the CRITICAL CHARACTER LIKENESS block** when the subject is a real person. See `shared/skills/generate-youtube-thumbnail/prompting/guide.md`.

### 6. Generate (batch)

1. **Prepare references:** upscale anything under 1080 px longest side (Lanczos), convert to RGB JPEG quality 92.
2. **Upload** every reference once (PROVIDERS.md step 1) and reuse the media ids across all thumbnails in the batch.
3. **Generate** all prompts in one batch (Higgsfield `generate_image_batch`, up to 12 per call; Nano Banana 2, `aspect_ratio: 16:9`, references with role `image_references`). For a single prompt with variants use `generate_image` with `count`.
4. **Wait** (`jobs_wait`, 12 jobs at a time) and **download** each result to `outputs/<date>-thumbnails/thumb-NN.png`.
5. **Log** each generation to `logs/generations.jsonl`.

### 7. Review and present

After all generations complete, read each thumbnail with the Read tool and present:

- Brief verdict per thumbnail (likeness, readability, emotional impact)
- Top 3 picks ranked by CTR potential
- Specific reasons for the picks (which expression, which color contrast, which formula)
- Offer next-step refinements (different expression, background color, copy variation)

### 8. Disclosures

- State the quoted cost before generating; report the total spent after.
- Generation time: ~30–60 s per image; a batch of 10 usually finishes in 1–2 min.

## Quirks and pitfalls

### Image preprocessing is mandatory

Small inputs are rejected or degrade results on many providers. Before upload:
1. Opens the image
2. Converts to RGB (strips alpha which trips some endpoints)
3. Upscales to 1080px longest side with Lanczos resampling if needed
4. Saves as JPEG quality 92

### Chat-pasted images are NOT files

If the user pastes an image directly in chat, you may not be able to pass it to the generator. Ask them to save the actual file into a project folder.

### Likeness drift without enough references

With 1-2 face references the AI generalizes to "generic bearded man with glasses." With 5+ face references from different angles it locks in the specific person. **Always use 5+ face references for character work.**

### Brand-specific items need actual reference files

Text descriptions of brand-specific items (logos, branded apparel, custom merchandise) will produce generic approximations. The Mr. Paid Social hat from text alone reads as "MR PAID SOCIAL" but won't match the real patch typography. **For pixel-accurate brand reproduction, save the actual brand asset to disk and pass it as a reference.**

## See also

- **[shared/skills/generate-youtube-thumbnail/prompting/guide.md](ref/shared/skills/generate-youtube-thumbnail/prompting/guide.md)** — likeness alignment, expressions, prompt structure 
- **[shared/skills/generate-youtube-thumbnail/prompting/formulas.md](ref/shared/skills/generate-youtube-thumbnail/prompting/formulas.md)** — 5 proven CTR formulas with prompt templates (shared)
- **[PROVIDERS.md](ref/PROVIDERS.md)** — provider map, batch generation, cost quotes
- **[ai-ad-video skill](ref/skills/ai-ad-video/SKILL.md)** — shared conventions (image QA, references folder)
