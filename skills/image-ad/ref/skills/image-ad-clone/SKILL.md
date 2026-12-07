---
name: image-ad-clone
description: Use when the user wants to reverse-engineer an existing image ad into a reusable prompt template. Validates on any connected image generator (Higgsfield by default) — picks ChatGPT Image or Nano Banana at Phase 1. Triggers on "clone this ad as a template", "reverse engineer this ad", "turn this ad into a prompt", "extract a template", "make this ad reusable", "add to my prompt library", "study this ad and make a template". Input is an EXISTING ad image; does NOT trigger for fresh generation (use image-ad).
---

# image-ad-clone (any provider)

Take an existing image ad and turn it into a reusable, parameterizable prompt template that gets appended to the shared **37-template image-ad library**. The template is validated by round-tripping through one of the image-ad routes — **ChatGPT Image 2** (typography / UI-mimicry templates) or **Nano Banana** (photoreal / lifestyle / multi-reference templates).

It's backend-agnostic: at Phase 1 the agent asks you (or auto-detects from the reference) whether to validate against ChatGPT Image or Nano Banana, then generates through the provider in [PROVIDERS.md](../../PROVIDERS.md).

## Read order

1. **This file** — model-choice decision and how validation renders are generated.
2. **[PROVIDERS.md](../../PROVIDERS.md)** — model ids, upload, generate, wait, cost.
3. **[shared/skills/image-ad-clone/prompting/guide.md](../../shared/skills/image-ad-clone/prompting/guide.md)** — the full model-agnostic 10-phase workflow (visual analysis → draft prompt → generate-with-reference → iterate → generalize → test → cross-model validate → document → save).
4. **[shared/skills/image-ad-prompting/prompting/template-format.md](../../shared/skills/image-ad-prompting/prompting/template-format.md)** — entry skeleton.
5. **[shared/skills/image-ad-prompting/prompting/prompt-library.md](../../shared/skills/image-ad-prompting/prompting/prompt-library.md)** — destination for the new entry. 37 validated templates already there; new entries go at T40+.

## Hard rules

Inherits all 6 hard rules from the shared guide (strip platform chrome, validate by generating, test the generalized version, no brand-specific text in the final template, never silently overwrite, document model notes for both backends). Plus per-repo:

7. **Backend is one of: ChatGPT Image OR Nano Banana** (model ids in PROVIDERS.md). The choice happens in Phase 1 once the user picks (or the agent auto-detects).
8. **Quote the cost before each round of renders** and wait for yes (PROVIDERS.md step 5). Iterations add up: say how many renders the plan needs (up to 4 iterations + 1 generalization test + optional cross-model run).

## Picking the right backend in Phase 1

Pick by what the reference ad is showing — most templates fall into one clear bucket.

**Use ChatGPT Image when the reference is:**
- Typography-heavy / UI mimicry (Apple Notes lists, fake Google search, fake Slack threads, ChatGPT-conversation ads, iMessage screenshots, comparison tables, fake AirDrop dialogs, Hinge-style cards, calendar UI, weather forecast UI, magazine masthead)
- Brutalist / editorial typography heros (huge type makes the joke)
- Dense small text inside UI elements

**Use Nano Banana when the reference is:**
- Photoreal handheld objects (whiteboards, napkins, sticky notes, letter boards, scratch-off tickets)
- Aspirational lifestyle photography (sunset, kitchen at golden hour, OOH / transit)
- Multi-image reference blending (logo + product + style + character all in one)
- Clay / claymation / Pixar-adjacent textures

**If the reference straddles both** (e.g. a UGC-style photo with rendered text overlays), the safer default is to clone twice — once per backend — and ship the template with `Model notes` saying which renders cleaner. The agent will offer this in Phase 8.

If the user explicitly says "clone this with gpt-image-2" or "with Nano Banana", honor that.

## How validation renders are generated

There are no generator scripts. Each render in Phases 4, 7 and 8 is one image generation through the provider in [PROVIDERS.md](../../PROVIDERS.md):

1. Upload the reference ad once (PROVIDERS.md step 1) and reuse its media id for every iteration.
2. Generate with the chosen route's model, the current prompt (plus the three suffixes from [safety-suffixes.md](../../shared/skills/image-ad-prompting/prompting/safety-suffixes.md)), the matched aspect ratio, and the reference as `image_references`.
3. Wait, download to the iteration directory as `vN.png`, and log to `logs/generations.jsonl`.

Phase 7 (generalization test) renders **without** the source ad as a reference, using the other brand's assets instead.

## Aspect ratio

Measure the original ad's ratio in Phase 2 and render at that ratio when the chosen model supports it (Higgsfield's image models take `4:5`, `2:3`, `3:2`, `1:1`, `9:16`, `16:9` and more). For `1.91:1`, render `16:9` and note the crop. Record the ratio actually used in the template's `Aspect ratio:` field.

## Workflow phases (model-agnostic, see shared guide for full detail)

1. **Phase 1: Preflight + model choice.** Reference image file resolves; the provider is connected. **Ask the user which model to validate against** (or auto-detect from the reference's typography-vs-photo balance).
2. **Phase 2: Visual analysis.** Describe the reference structurally — aspect ratio, format type, layout, typography, color palette, photography style, every text string verbatim, decorative elements, chrome to strip.
3. **Phase 3: Draft v1 prompt** (brand-specifics intact).
4. **Phase 4: Generate with reference** on the chosen route (see "How validation renders are generated"), with the reference ad as `image_references` and the matched aspect ratio.
5. **Phase 5: Compare and iterate.** Refine prompt based on deltas. Cap 4 iterations.
6. **Phase 6: Generalize into placeholders** (`{brand.name}`, `{brand.color_primary}`, etc.).
7. **Phase 7: Test the generalized template** against a DIFFERENT brand. Regenerate. If structure breaks, refine placeholder set.
8. **Phase 8: Cross-model validation (recommended).** Run the same template through the OTHER route. Document deltas in the `Model notes` block.
9. **Phase 9: Document the template.** Use the format in `template-format.md`. Required fields: tag, when-to-use, aspect ratio, reference image guidance, variable schema, template prompt (full validated), example fill, **Model notes for both backends**, validated example path.
10. **Phase 10: Save and confirm.** Append to `shared/skills/image-ad-prompting/prompting/prompt-library.md`. Print path. Move PNGs to permanent iteration dir.

## Iteration directory layout

```
<cwd>/iterations/clone-2026-05-26/
  T40-lifestyle-hero/
    prompt.txt
    v1.png, v2.png, …                # against the source ref (chosen backend)
    test-fill-v1.png, …              # Phase 7 generalization test against a different brand
    cross-{other-backend}/v1.png     # Phase 8 cross-model validation (optional)
    notes.md
```

## Common `Model notes` patterns to write in Phase 9

```markdown
**Model notes:**
- **chatgpt-image:** {observed behavior — e.g. "clean — strong on UI mimicry and table text", "tends to add a 4th Slack message — keep prompt explicit about exactly N", "small chart axis labels blur — bump font size feel"}
- **nano-banana:** {observed behavior — e.g. "strong — preferred backend for handheld board photos", "character identity drifts across variants on -2; use -pro to lock", "weak on dense table text — keep rows to 4 max"}
```

If you only validated against one model in Phase 8, say so explicitly:

```markdown
**Model notes:**
- **chatgpt-image:** validated clean (see iteration path)
- **nano-banana:** untested — validate before using on the Nano Banana route
```

Don't skip the `Model notes` block — it's the difference between a portable template and one nobody knows how to use.

## See also

- **[shared/skills/image-ad-clone/prompting/guide.md](../../shared/skills/image-ad-clone/prompting/guide.md)** — full 10-phase workflow
- **[shared/skills/image-ad-prompting/OVERVIEW.md](../../shared/skills/image-ad-prompting/OVERVIEW.md)** — ecosystem context
- **[image-ad skill](../../../SKILL.md)** — generates fresh ads from the library
- **[PROVIDERS.md](../../PROVIDERS.md)** — provider map, cost quotes, logging
