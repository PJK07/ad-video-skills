# Nano Banana route — model-specific prompting guide

This guide is the brain for the **Nano Banana route** of the [image-ad skill](../../../../skills/image-ad/SKILL.md) — generating standalone Meta ad creatives with **Nano Banana** (Google's Gemini Flash Image family: `nano-banana-2`, `nano-banana-pro`, `nano-banana-edit`).

For the shared template library and entry format, see:
- [shared/skills/image-ad-prompting/prompting/prompt-library.md](../../image-ad-prompting/prompting/prompt-library.md) — 30+ validated templates
- [shared/skills/image-ad-prompting/prompting/template-format.md](../../image-ad-prompting/prompting/template-format.md) — how to write a new entry
- [shared/skills/image-ad-prompting/prompting/safety-suffixes.md](../../image-ad-prompting/prompting/safety-suffixes.md) — the 3 always-on prompt guards

## What `nano-banana` is good at

Pick this skill (over the ChatGPT Image route) when the ad's success depends on any of these:

- **Photoreal handheld objects** — held-up whiteboard signs, hand-lettered cardboard, handwritten napkin notes, sticky-note + product flatlays, letter-board signs. Nano Banana renders held-paper texture, marker bleed, and hand-shadow naturalism better than gpt-image-2.
- **Aspirational lifestyle photography** — full-bleed scenic backgrounds (sunset coastline, mountain trail, kitchen at golden hour) with naturalistic lighting and shallow DOF.
- **Multi-image reference blending** — Nano Banana accepts up to 14 reference images and blends them more smoothly (logo + product + style board + character + setting in one composition).
- **Subject continuity across multiple runs** — pass a hero portrait as reference image across N generations and the character stays consistent.
- **Rich material rendering** — leather, metal, fabric, foil, glass, liquid, plasticine. Anywhere the brief says "photoreal" or "tactile".
- **Stop-motion / claymation / Pixar-adjacent aesthetics** — the Pro variant (Nano Banana Pro) handles material-based realism that gpt-image-2 flattens.

## What `nano-banana` struggles with

If any of these are core to the ad, **prefer the ChatGPT Image route instead**:

- **Dense small body text** — chat bubbles, ChatGPT-response panels, table rows, calendar blocks, Slack messages, comment threads, search results pages. Letters blur or rearrange at small size.
- **UI mimicry of specific platforms** — iOS Messages chrome, Slack window proportions, Google search result layout. The aesthetic is "close enough" but not pixel-faithful.
- **Brand wordmark fidelity** — text wordmarks (FORBES, the exact "AG1" font weight) can drift if not passed as reference image.
- **Condensed-sans / brutalist typography hero quotes** — letter-spacing and condensed letterforms shift run-to-run.
- **Crossword grids, AirDrop dialogs, fake comment threads** — anything where small-text fidelity inside a rectangular UI element is the whole gag.

## Hard limits

These come from real failures across providers:

1. **Model is Nano Banana 2 (default) or Nano Banana Pro** (Higgsfield `nano_banana_2` / `nano_banana_pro`). Opt into Pro per run for higher-stakes hero shots — it costs more.
2. **Max 14 reference images.**
3. **No platform/screenshot chrome in output.** `NO_CHROME_SUFFIX` is always on (drop it only when the concept needs simulated chrome).
4. **Edge-safe rule always on.** Text and focal subjects must sit inside the central 84% of the canvas.
5. **Glyph-safety rule always on.** Plain words inside body-text blocks; emoji OK in headlines.

## Aspect ratios

Use the template's native ratio. Higgsfield's Nano Banana models accept `1:1`, `4:5`, `2:3`, `3:2`, `9:16`, `16:9` and more (check `aspect_ratios` in [PROVIDERS.md](../../../../PROVIDERS.md)). **Default to `4:5` for Meta feed-portrait.** Only if the chosen model lacks a ratio, generate the nearest one and post-crop. (The old per-backend tables described Arcads and KIE.ai limits; they no longer apply.)

## Model choice within Nano Banana family

Default to Nano Banana 2. Use Nano Banana Pro for:
- Hero stills you'll spend significant downstream production on (Seedance video, OOH placement).
- Character / influencer continuity work — the Pro variant locks identity tighter across reference batches.
- Material-realism critical shots (claymation, Pixar, premium product photography).

For edits, pass the source image as the first reference with Nano Banana 2 and a `mask` for local changes (or the identity-safe edit model in PROVIDERS.md).

## Workflow phases (Nano Banana route)

This skill produces *images* — not Meta ads. Meta-side uploading is handled by a separate skill in your stack.

### Phase 1: Preflight

1. The image provider is connected (Higgsfield by default; see [PROVIDERS.md](../../../../PROVIDERS.md)).
2. Read `MASTER_CONTEXT.md` for brand colors, wordmark and voice.

### Phase 2: Gather inputs

| Input | Source | Notes |
|---|---|---|
| Seed prompt | User | Creative direction in their words. You will rewrite it (see Phase 3). |
| Mode | User or inferred | `image` (default) or `image_edit` (modify a `--source`). |
| Source image (`--source`) | User | Required only for `image_edit`. |
| Reference image(s) (reference image) | User | Optional but strongly recommended. Up to **14** for Nano Banana. |
| Variant count `N` | User, default 1 | Cap at 5. |
| Aspect ratio | User | One of `1:1`, `4:5`, `5:4`, `2:3`, `3:2`, `9:16`, `16:9`, `3:4`, `4:3`, `21:9`. Reject anything else. Ignored in `image_edit` mode. |
| Model variant | Optional | `nano-banana-2` (default), `nano-banana-pro`, `nano-banana-edit`. |

### Phase 3: Prompt rewrite

**First check the prompt library** (`shared/skills/image-ad-prompting/prompting/prompt-library.md`).

#### 3a — Check the prompt library

If the user's seed prompt or brief maps onto an existing template:
1. Read the matching template's `Model notes` block — **only proceed if it says `nano-banana: clean` or "preferred backend" or "strong"**. If it says gpt-image-2 is strongly preferred, suggest switching skills.
2. Fill in the `{placeholder}` variables.
3. Use that as the rewritten prompt.

#### 3b — Fleshing out a fresh prompt (or filling a template)

When writing or completing a prompt, anchor on:

- Subject and pose
- **Lighting and time of day** — Nano Banana renders natural light beautifully; specify "golden hour through east-facing window," "diffuse overhead studio softbox," "harsh midday sun with crisp shadows."
- **Lens / framing** — "35mm shallow DOF," "macro extreme close-up," "wide environmental"
- Color palette / mood
- Composition
- **Negative space for text overlay** if the ad has body/headline copy
- **Reference roles** — name each reference image explicitly: "the product in image_ref[0]," "the lighting/mood from image_ref[1]," "the character/influencer from image_ref[2]." Nano Banana's multi-ref blending improves dramatically with named roles.
- **Material specifics** — "subsurface scattering on skin," "satin foil reflectivity," "knit fabric weave," "marker bleed at stroke edges." Nano Banana renders material distinctions; lean into them.
- **Standalone-creative scope** — never describe iOS chrome, Sponsored badges, engagement counts, or platform UI.
- **Avoid keyword-soup prompts** — Nano Banana responds better to one well-written paragraph than to a comma-separated keyword list.

Show the rewritten prompt to the user as one block. Tell them which template (if any) it's based on. Ask: "Use this, edit it, or start over?" Loop until approved.

### Phase 4: Generate

Generate through the provider (PROVIDERS.md steps 1–4):

1. Upload the reference images and keep their media ids.
2. Generate with Nano Banana 2 (or Nano Banana Pro for hero shots), the rewritten prompt **plus the three suffixes** from [safety-suffixes.md](../../image-ad-prompting/prompting/safety-suffixes.md), the aspect ratio, references as `image_references`, and `count: N` for variants.
3. For an edit, pass the source image as the first reference (plus a `mask`).
4. Wait, download each variant to `outputs/<date>-image-ads/`, log to `logs/generations.jsonl`, and show the paths.


### Phase 5: Confirm variants

Show all paths and ask: "Use all / use these specific ones / regenerate / cancel."

### Phase 6: Hand off

Selected variants are now ready for your Meta-ad-builder skill (the one you already have in your stack).

## Retry mode (when a variant fails the QA visual check)

Common nano-banana defects + their fix prompts:
- **Garbled small text** → If text is essential, switch to the ChatGPT Image route. Or scale the text block up to occupy ≥30% of the canvas and re-render.
- **Wordmark drift** → Pass the wordmark as reference image AND name it ("the brand wordmark from image_ref[0]"). For Gemini-3-Pro fidelity, use Nano Banana Pro.
- **Wrong character identity** (multi-run continuity) → Pass the hero portrait as reference image in every run. For locked identity, use Nano Banana Pro.
- **Extra fingers / wrong limb count** → Add explicit anatomy clause: "exactly two hands, five fingers each, anatomically correct arms, no extra limbs."

**Retry cap:** 2 regen attempts per variant (3 total). If defects remain, stop, show best attempt, ask user how to proceed.

## Out of scope — fail clearly

- **Meta upload** — different skill. This skill produces images only.
- **Ad copy writing** — different skill.
- **Video, carousel, DCO ads** — image only.
- **ChatGPT Image 2 / gpt-image-2 generation** — use the ChatGPT Image route instead.
- **Editing the prompt library** — use `image-ad-clone` to add new validated templates (it asks which backend to validate against, and routes accordingly).
