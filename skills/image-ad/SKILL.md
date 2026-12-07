---
name: image-ad
description: "Generate standalone static Meta/Instagram image-ad creatives on any connected image generator (Higgsfield by default) using a 37-template ad prompt library. Picks the model per template: ChatGPT Image for typography-heavy and UI-mimicry ads (chat threads, comparison tables, fake search results, iOS dialogs, Slack snapshots, Apple Notes lists); Nano Banana for photoreal, lifestyle, multi-reference, handheld-object and clay-texture ads (sticky-note flatlays, held signs, lifestyle portraits, ingredient collages, OOH photography). Auto-applies no-platform-chrome, edge-safe and text-fidelity guards. Use when the user asks for a static image ad, Meta image creative, \"gpt image ad\", \"nano banana ad\", or ad image variants."
---

# image-ad (any provider)

Generate one or more **standalone ad images**. Output is image files on disk; uploading to Meta is the separate [meta-ad-builder](ref/shared/skills/meta-ad-builder/SKILL.md) skill.

## Read order

1. **This file**: workflow and hard rules.
2. **[PROVIDERS.md](ref/PROVIDERS.md)**: model ids, upload, generate, wait, cost.
3. **[shared/skills/image-ad-prompting/OVERVIEW.md](ref/shared/skills/image-ad-prompting/OVERVIEW.md)**: how the image-ad family fits together.
4. **[prompt-library.md](ref/shared/skills/image-ad-prompting/prompting/prompt-library.md)**: 37 validated templates with per-model notes.
5. **[safety-suffixes.md](ref/shared/skills/image-ad-prompting/prompting/safety-suffixes.md)**: the 3 always-on guards (text you append yourself).
6. The model guide for the route you pick: [ChatGPT Image guide](ref/shared/skills/chatgpt-image-ad/prompting/guide.md) or [Nano Banana guide](ref/shared/skills/nano-banana-image-ad/prompting/guide.md).

## Pick the route

| Route | Canonical model (ids in PROVIDERS.md) | Best for | Reference cap |
|---|---|---|---|
| **ChatGPT Image** | ChatGPT Image 2.6 (default) or Image 2 if named | Dense text, small body copy, UI mimicry (iOS, Slack, Google results, chat threads, tables) | 16 on Image 2.6; treat Image 2 as 5 |
| **Nano Banana** | Nano Banana 2 (default), Nano Banana Pro (hero stills, identity lock, clay/material realism, costs more) | Photoreal, lifestyle, multi-reference blends, product in hand, character continuity | 14 |
| **Masked edit** | Nano Banana 2 with a `mask` (or an identity-safe edit model, see PROVIDERS.md) | Swap background, recolor an object, change one element | — |

Rule: if the matched template's **Model notes** mark one route as preferred, use it. If the user names a model, use theirs. Otherwise ask once: *"Typography/UI ad → ChatGPT Image, photoreal/lifestyle → Nano Banana. OK?"*

## Hard rules: never relax

1. **No platform/screenshot chrome.** Append the `NO_CHROME` suffix from [safety-suffixes.md](ref/shared/skills/image-ad-prompting/prompting/safety-suffixes.md) to every prompt. Drop it only when the concept *requires* simulated chrome (rare, e.g. a fake Reels screen).
2. **Edge-safe + text-fidelity suffixes always on.** Append `SAFE_ZONE` and `GLYPH_SAFETY` from the same file unless the user explicitly turns them off. They fix real failures.
3. **Respect the route's reference cap** (table above). If more references are needed, switch to Nano Banana.
4. **No Meta upload from this skill.** Hand off file paths to meta-ad-builder.
5. **Quote the cost before generating** and wait for yes (PROVIDERS.md step 5). Each image is one generation; multiply by variants.

## Aspect ratios

Use the template's native ratio (`1:1`, `4:5`, `2:3`, `3:2`, `9:16`, `16:9`; for `1.91:1` generate `16:9` and crop). Higgsfield's image models accept most of these directly. The old "only 1:1 / 16:9 / 9:16, so crop" notes in the guides were an Arcads limit; ignore them unless the chosen model really lacks the ratio (check its `aspect_ratios` in the provider's model lookup).

## Inputs to collect

| Input | Notes |
|---|---|
| Seed prompt | The creative direction in the user's words. You will rewrite it (Phase 3). |
| Aspect ratio | Must be in the model's list. |
| Reference image(s) | Optional, strongly recommended for a specific product or brand wordmark. Within the route's cap. |
| Variant count `N` | Default 1, cap 5. |
| Mode | `generate` (default) or `edit`. |
| Source image | Only for `edit`: the image being changed (first reference; add a mask for local edits). |

## Workflow

### Phase 1: Preflight

1. The provider is connected (Higgsfield connector, or the provider PROVIDERS.md names).
2. Output folder: `outputs/<YYYY-MM-DD>-image-ads/`.
3. Read `MASTER_CONTEXT.md` for brand colors, wordmark, voice.

### Phase 2: Gather inputs

Collect seed prompt, mode, source (if edit), reference paths, variant count, aspect ratio, route.

### Phase 3: Prompt rewrite

Read the [prompt library](ref/shared/skills/image-ad-prompting/prompting/prompt-library.md). If the brief maps onto a template, **check its Model notes** and use the preferred route. Fill the `{placeholders}`, append the three suffixes, and show the user the final prompt. Ask "Use this, edit it, or start over?" Loop until approved.

No template match: follow Phase 3b in the route's guide ([ChatGPT Image](ref/shared/skills/chatgpt-image-ad/prompting/guide.md) / [Nano Banana](ref/shared/skills/nano-banana-image-ad/prompting/guide.md)). For Nano Banana, lean on its strengths: named reference roles, lighting and material specifics.

### Phase 4: Cost confirmation (MANDATORY)

Quote with the provider (Higgsfield `estimate_image_cost`) for the chosen model, ratio, resolution and N. Call out the model when it changes the price (Nano Banana Pro > Nano Banana 2). Wait for explicit yes.

### Phase 5: Generate

1. Upscale references under 1024 px to 1080 px (Lanczos), save as RGB JPEG.
2. **Upload** references (PROVIDERS.md step 1).
3. **Generate** (Higgsfield `generate_image`): `model`, `prompt` (with suffixes), `aspect_ratio`, `medias` with role `image_references` (role `image` on Image 2), `count: N` for same-prompt variants. For finals on ChatGPT Image 2.6 set `quality: high`. For an edit, pass the source as the first reference, plus a `mask` where supported.
4. **Wait** and **download** each result to the output folder as `<template>-<ratio>-v<n>.png`.
5. **Log** each generation to `logs/generations.jsonl`.

### Phase 6: Visual QA (MANDATORY)

Open every image and check:
- Garbled small text (the main failure for both routes; worst on Nano Banana)
- Wordmark drift (pass the brand wordmark as a reference to prevent it)
- Wrong element count (e.g. 4 Slack messages instead of 3)
- UI proportion drift (iOS dialogs, chat bubbles)
- Extra fingers / wrong limbs (Nano Banana)
- Identity drift across variants (use Nano Banana Pro to lock identity)

Defects → regenerate with a revised prompt that names the fix (see "Retry mode" in the route's guide). Cap at 2 retries per variant.

### Phase 7: Confirm and hand off

Show all paths and open the folder. Ask "Use all / use these / regenerate / cancel." Write the chosen paths to `outputs/.../run-<ts>.jsonl` (one JSON line per image) for meta-ad-builder.

## Out of scope: say so clearly

- **Meta upload**: [meta-ad-builder](ref/shared/skills/meta-ad-builder/SKILL.md).
- **Video, carousel, DCO**: image only. Video is [ai-ad-video](ref/skills/ai-ad-video/SKILL.md).
- **Ad copy writing**: meta-ad-builder's copy guide.
- **Adding a template to the library**: [image-ad-clone](ref/skills/image-ad-clone/SKILL.md).

## Common errors

- **Too many references:** reduce to the route's cap or switch to Nano Banana.
- **Ratio rejected:** check the model's `aspect_ratios`; pick the nearest and crop.
- **Moderation:** tighten the prompt; no real public figures, no competitor trademarks.
- **Out of credits:** stop and tell the user (Higgsfield: `show_plans_and_credits`).

## See also

- [ChatGPT Image guide](ref/shared/skills/chatgpt-image-ad/prompting/guide.md): strengths, limits, when to switch to Nano Banana.
- [Nano Banana guide](ref/shared/skills/nano-banana-image-ad/prompting/guide.md): strengths, limits, when to switch to ChatGPT Image.
- [template-format.md](ref/shared/skills/image-ad-prompting/prompting/template-format.md): skeleton for new templates.
- [image-ad-clone](ref/skills/image-ad-clone/SKILL.md): turn an existing ad into a reusable template.
