---
name: "imagegen"
description: "Generate or edit raster images in OMP through the built-in generate_image device. Use for photos, illustrations, textures, sprites, mockups, marketing visuals, reference-based variants, compositing, and simple transparent-background cutouts. Supports OMP's openai-codex provider by default and the openai API-key provider when explicitly requested. Do not use when SVG, HTML/CSS, canvas, or another deterministic code-native format is the better deliverable."
---

# Image Generation for OMP

Generate and edit raster images with OMP's mounted `xd://generate_image` device. The default provider is `openai-codex`, which uses OMP's built-in Codex authentication. No API key is passed by this skill.

## Required tool path

Before the first image operation in a session, read `xd://generate_image` for the current schema. Execute generation or editing by writing one JSON object to the device:

```text
write(path="xd://generate_image", content=<JSON arguments>)
```

Never call the copied Codex CLI, create an SDK wrapper, or call the OpenAI Images API directly for this workflow.

## Provider selection

The user's explicit choice always wins.

- Default: `"provider": "openai-codex"`. Uses the Codex provider integrated into OMP.
- API-key route: `"provider": "openai"`. Use when the user explicitly asks for the OpenAI provider/API-key route. Authentication belongs to OMP provider configuration or its environment; never request, print, persist, or place an API key in the device payload.
- Config-driven route: `"provider": "auto"`, or omit `provider`, only when the user asks to use OMP's configured provider order.
- Other providers are allowed only when the user explicitly requests one supported by the current device schema.
- Do not silently fall back to a different provider after an authentication, quota, moderation, or capability failure. Report the exact failure and identify the available alternative.

## Supported OMP controls

Use only fields present in the current `xd://generate_image` schema. At the time this skill was adapted, these are:

- `subject` (required): one complete, detailed prompt
- `action`, `scene`, `composition`, `lighting`, `style`, `text`
- `changes`: requested edits
- `aspect_ratio`: `16:9`, `1:1`, `2:3`, `3:2`, `3:4`, `4:3`, or `9:16`
- `image_size`: `1024x1024`, `1024x1536`, or `1536x1024`
- `input`: local path or base64 image entries
- `provider`

Do not invent Codex CLI/API controls such as `model`, `quality`, `n`, `background`, `output_format`, `input_fidelity`, masks, or arbitrary dimensions. If the schema changes, the freshly read device documentation takes precedence over this list.

Treat `image_size` as a requested generation size, not a pixel-exact output guarantee: providers may return a different raster size. Inspect the returned file dimensions. If exact pixels are required, resize the selected artifact locally with a deterministic image tool and validate the final dimensions.

## When to use

- Create a photo, illustration, product image, cover, hero visual, texture, sprite, mockup, or infographic.
- Generate from one or more reference images.
- Edit a local image: object replacement/removal, background change, weather or lighting, style transfer, text localization, or compositing.
- Produce multiple assets or variants.

## When not to use

- Existing SVG/vector/logo/icon systems are better edited in their native format.
- Simple diagrams, wireframes, icons, or geometric assets are more reliable in SVG, HTML/CSS, or canvas.
- The user requires deterministic, pixel-exact code-native output.

## Workflow

1. Decide whether this is generation or editing.
2. Decide whether the result is preview-only or project-bound.
3. Select the provider using the policy above; default to `openai-codex`.
4. Gather the exact prompt, any verbatim text, required invariants, avoid list, aspect ratio/size, and input images.
5. For each input, state its indexed role inside `subject`, for example `Image 1: edit target; Image 2: style reference`.
6. Shape the request into one detailed `subject`; use the other schema fields only when they add clear information.
7. Write the JSON payload to `xd://generate_image`.
8. Inspect the returned artifact visually and read its actual file dimensions. Check subject, composition, text spelling, preserved invariants, prohibited elements, and aspect ratio. If exact pixel dimensions are required, resize locally and validate the final file.
9. Iterate with one targeted change at a time. For edits, repeat all invariants in `subject` and `changes`.
10. For multiple distinct assets or variants, make one device call per asset/variant. Do not expect an unsupported `n` parameter.
11. For a project-bound result, copy the selected returned artifact to the requested workspace path. Never overwrite an existing asset unless replacement was explicitly requested; otherwise use a versioned sibling filename.
12. Report the selected provider, final prompt, and final saved path for every project-bound artifact.

## Payload examples

Generation through built-in Codex authentication:

```json
{
  "subject": "A minimal ceramic coffee mug product photograph, clean silhouette, realistic glaze texture, no logo, no text, no watermark",
  "scene": "warm neutral studio backdrop",
  "composition": "wide landscape framing with negative space for landing-page copy",
  "lighting": "soft diffused studio light",
  "style": "photorealistic product photography",
  "aspect_ratio": "3:2",
  "image_size": "1536x1024",
  "provider": "openai-codex"
}
```

OpenAI API-key provider:

```json
{
  "subject": "A cozy alpine cabin at dawn, realistic timber and snow texture, no people, no text, no watermark",
  "composition": "wide establishing shot",
  "lighting": "soft blue-hour light with warm window glow",
  "style": "photorealistic editorial landscape",
  "aspect_ratio": "3:2",
  "image_size": "1536x1024",
  "provider": "openai"
}
```

Edit a local file:

```json
{
  "subject": "Image 1 is the edit target. Replace only the background with a warm sunset sky. Preserve the product, label text, silhouette, camera angle, framing, scale, and surface texture exactly. Add no objects and no watermark.",
  "changes": ["Replace only the background", "Keep the product and label unchanged"],
  "input": [{"path": "C:/project/input/product.png"}],
  "provider": "openai-codex"
}
```

## Prompt construction

Use a compact production brief when helpful:

```text
Use case: <taxonomy slug>
Asset type: <where it will be used>
Primary request: <main goal>
Input images: <Image 1 role; Image 2 role>
Scene/backdrop: <environment>
Subject: <main subject>
Style/medium: <photo/illustration/3D/etc.>
Composition/framing: <viewpoint and placement>
Lighting/mood: <lighting and mood>
Color palette: <only when specified or materially helpful>
Text (verbatim): "<exact short text>"
Constraints: <must preserve and must include>
Avoid: <negative constraints>
```

If the user's prompt is already detailed, normalize it without inventing requirements. If it is generic, add only details that materially improve composition or usability. For in-image text, keep it short and explicitly require it to be sharp, legible, correctly spelled, verbatim, and free of extra characters.

Detailed principles: `references/prompting.md`. Reusable recipes: `references/sample-prompts.md`.

## Transparent-background requests

The OMP device currently exposes no native transparency/background parameter. For a simple opaque subject:

1. Generate it on a perfectly flat chroma-key background (`#00ff00`, or `#ff00ff` if green appears in the subject).
2. Require no shadows, gradients, texture, reflections, floor plane, background lighting variation, or key color inside the subject.
3. Save/copy the returned source artifact locally.
4. Run the bundled helper on Windows:

```powershell
python "$env:USERPROFILE\.omp\agent\skills\imagegen\scripts\remove_chroma_key.py" --input <source> --out <final.png> --auto-key border --soft-matte --transparent-threshold 12 --opaque-threshold 220 --despill
```

5. Validate an alpha channel, transparent corners, plausible subject coverage, and no key-color fringe. Retry once with `--edge-contract 1` for a thin fringe.

For hair, fur, feathers, smoke, glass, liquids, translucency, reflections, soft shadows, or true/native transparency, explain that the current OMP device schema does not expose native transparency. Do not promise a provider switch will add an unsupported device parameter. Offer chroma-key extraction only if its visual tradeoff is acceptable.

## Use-case taxonomy

Generate: `photorealistic-natural`, `product-mockup`, `ui-mockup`, `infographic-diagram`, `scientific-educational`, `ads-marketing`, `productivity-visual`, `logo-brand`, `illustration-story`, `stylized-concept`, `historical-scene`.

Edit: `text-localization`, `identity-preserve`, `precise-object-edit`, `lighting-weather`, `background-extraction`, `style-transfer`, `compositing`, `sketch-to-render`.
