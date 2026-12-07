# Image-ad ecosystem — overview for AI coding agents

**One-line summary:** two skills + one shared prompt library let you generate standalone Meta image-ad creatives with either ChatGPT Image 2 or Nano Banana (Gemini Flash Image), and reverse-engineer existing ads into reusable templates. Output is image files. Meta-side uploading is handled by a *separate* `meta-ad-builder` skill, not by these.

**Read this whole file** at the start of any session where the user mentions: making an ad, image creative, ad library, gpt-image-2, ChatGPT Image 2, Nano Banana, Gemini Image, cloning an ad, reverse-engineering an ad, or anything in the `T1–T39` template namespace.

---

## What's in the family

```
┌─────────────────────────────────────────────────────────────────┐
│ SHARED BRAIN (no SKILL.md — referenced by both skills below)    │
│ shared/skills/image-ad-prompting/                               │
│   ├ prompting/prompt-library.md   37 validated templates        │
│   ├ prompting/template-format.md  entry-format skeleton         │
│   ├ prompting/safety-suffixes.md  3 always-on prompt guards     │
│   └ OVERVIEW.md                   this file                     │
│ shared/skills/chatgpt-image-ad/prompting/guide.md  model guide  │
│ shared/skills/nano-banana-image-ad/prompting/guide.md model guide│
├─────────────────────────────────────────────────────────────────┤
│ GENERATOR SKILL (produces image files)                          │
│ skills/image-ad/   two routes: ChatGPT Image or Nano Banana     │
├─────────────────────────────────────────────────────────────────┤
│ TEMPLATE-CREATION SKILL (reverse-engineer an ad → library)      │
│ skills/image-ad-clone/   asks which route to validate against   │
└─────────────────────────────────────────────────────────────────┘
```

Both skills generate through whatever provider [PROVIDERS.md](../../../PROVIDERS.md) names (Higgsfield by default). There are no generator scripts: the agent uploads references, calls the provider's image tool, waits and downloads. The prompt library and guides are provider-neutral.

---

## Decision tree — which skill to use

The user's first sentence usually tells you which way to branch.

**Step 1: Are they generating from scratch, or cloning an existing ad image?**

- **Generating** → the `image-ad` skill.
- **Cloning** (they shared an ad image and want it as a reusable prompt) → the `image-ad-clone` skill (it asks which route to validate against at Phase 1).

**Step 2: Pick the model.**

Skim what the user wants and match it to model strengths:

| The user wants... | Pick |
|---|---|
| Apple Notes lists, fake search results, chat threads, ChatGPT-style conversations, iOS dialogs, Slack snapshots, comparison tables, Hinge cards, iMessage, calendar UI, weather forecast UI, magazine cover, anything **typography-heavy or UI-mimicry** | **ChatGPT Image route** |
| Handheld whiteboard signs, napkin handwritten testimonials, sticky-note + product flatlays, letter-board signs, lifestyle scenes, OOH/transit photography, scratch-off tickets, **photoreal / material-rich / multi-reference** ads | **Nano Banana route** |
| Ambiguous? | Look up the matching template in `prompting/prompt-library.md` and read its `Model notes:` block — every entry recommends one or the other. |

**Step 3: For cloning, the `image-ad-clone` skill handles both routes.** At Phase 1 it asks the user (or auto-detects from the reference's typography-vs-photo balance) whether to validate with ChatGPT Image or Nano Banana.

---

## The shared prompt library

`prompting/prompt-library.md` ships with **37 validated full prompts** (tags T1 through T39, with intentional gaps at T16/T22 from the source Uni1 lineage). Every entry has:

- **When to use** — positioning fit
- **Aspect ratio** — recommended canvas
- **Reference image** — what to pass as the reference image
- **Variables** — the placeholder schema
- **Template prompt** — the full validated AG1 prompt in a fenced code block (drop-in usable; swap brand-specifics per the Variables block)
- **Model notes** — `gpt-image-2:` and `nano-banana:` behavior on this template (which route is preferred, where each struggles)

The library is **the first place to look** when the user describes an ad concept. Match their brief to a template, fill the variables, and ship — that's the fast path. The bespoke-prompt path (writing from scratch) is the fallback when nothing matches.

---

## Always-on safety suffixes

Every generation appends three guards to the prompt (the agent pastes them on):

1. **`NO_CHROME_SUFFIX`** — strips iOS chrome, Sponsored badges, engagement rows, link-card footers, story chrome, tab bars. The output is the *standalone* image creative, not a screenshot of how it displays in-feed. Override with `--allow-chrome` only when the ad concept genuinely needs simulated platform chrome (rare).
2. **`SAFE_ZONE_SUFFIX`** — keeps text + focal subjects inside the central 84% of the canvas. Eliminates clipped headlines.
3. **`GLYPH_SAFETY_SUFFIX`** — forbids emoji and unicode glyphs inside body-text blocks (chat bubbles, comment threads, ChatGPT responses); enforces the exact count of conversation elements.

Full text in `prompting/safety-suffixes.md`. **Do not silently disable these** — they fix recurring rendering failures across every modern image model. If you need to drop one for a specific run, say so to the user.

---

## Standard workflow — generate an ad from a brief

This is the workflow inside any chat session where the user wants to make an ad:

1. **Match to a library template.** Read `prompting/prompt-library.md`. If their brief maps onto an existing template, use it. If not, plan a fresh prompt.

2. **Pick the backend.** Read the template's `Model notes:`. If both work, default to ChatGPT Image for typography-heavy templates and Nano Banana for photoreal/lifestyle templates.

3. **Fill placeholders.** Swap `{brand.name}`, `{brand.color_primary}`, `{ad.headline}`, etc. with the user's brand. Show the rewritten prompt and ask for approval.

4. **Quote the cost** with the provider (PROVIDERS.md step 5). Wait for explicit confirmation.

5. **Generate.** Upload references, generate with the chosen model, prompt + suffixes, aspect ratio and variant count, then wait and download (PROVIDERS.md steps 1–4).

6. **Visual QA.** Read each output image. Check for: garbled small text (most common gpt-image-2 failure), extra fingers / wrong limb count (Nano Banana failure), wordmark drift, wrong text count, UI proportion drift. Regenerate with a revised prompt if defective (cap 2 retries).

7. **Hand off the image paths** to the user's separate `meta-ad-builder` skill — that's the skill that uploads to Meta, writes ad copy, clones page/ad-set/CTA, etc. The image-ad skills produce *images*, not *ads*.

---

## Standard workflow — clone an existing ad into a reusable template

Use the `image-ad-clone` skill (single backend-agnostic skill — Phase 1 asks which route to validate against, Phase 8 optionally cross-validates against the other).

The 10-phase workflow lives in `shared/skills/image-ad-clone/prompting/guide.md`. Key checkpoints:

- **Phase 2 (visual analysis)** — describe the reference structurally, separating brand-specific content from format/structure.
- **Phase 4-5 (generate + iterate)** — round-trip the prompt through the chosen model until structure is faithful. Cap at 4 iterations.
- **Phase 6 (generalize)** — replace `[BRAND]`-marked elements with `{placeholder}` variables.
- **Phase 7 (test with different brand)** — fill placeholders for a different brand and regenerate. If structure breaks, refine the placeholder set.
- **Phase 8 (cross-model validation, optional)** — round-trip the same template through the *other* model and document deltas in the `Model notes:` block.
- **Phase 9-10 (document + save)** — append a new T<n> entry to `prompting/prompt-library.md` with the required structure.

The library is append-only. New templates start at T40 (next available number after the seeded T1-T39).

---

## What this ecosystem does NOT do

Surface these limits clearly when the user asks for anything outside scope:

- **Meta upload.** Different skill — `meta-ad-builder` (in `shared/skills/meta-ad-builder/`). The image-ad skills produce image files; the ad-builder skill handles cloning page/ad-set/CTA, writing copy, and uploading as paused ads.
- **Ad copy writing.** Different skill (the user's `meta-ad-builder` or equivalent handles body/headline).
- **Video, carousel, DCO ads.** Image only.
- **Both models in one run.** If the user wants ChatGPT Image AND Nano Banana variants of the same prompt, run the image-ad skill once per route.

---

## Files this ecosystem owns

```
skills/
  image-ad/SKILL.md
  image-ad-clone/SKILL.md

shared/skills/
  image-ad-prompting/      ← shared brain (this folder)
    OVERVIEW.md            ← this file
    prompting/
      prompt-library.md
      template-format.md
      safety-suffixes.md
  chatgpt-image-ad/prompting/guide.md
  nano-banana-image-ad/prompting/guide.md
  image-ad-clone/prompting/guide.md
```

---

## For human onboarding

If you're a human reading this for the first time:
- See [shared/skills/image-ad-prompting/prompting/prompt-library.md](prompting/prompt-library.md) for the 37 validated ad templates.
- See [skills/image-ad/SKILL.md](../../../skills/image-ad/SKILL.md) for hands-on usage.
- The `image-ad-clone` skill is for *making new templates*, not generating ads — only invoke it when you want to add to the library.
