---
name: "imagegen"
description: "Generate or edit raster images in OMP through the built-in generate_image device. Use for photos, illustrations, textures, sprites, mockups, marketing visuals, reference-based variants, compositing, and transparent-background cutouts. Prefer Codex image generation through OMP. Do not use when SVG, HTML/CSS, canvas, or another deterministic code-native format is the better deliverable."
---

# Image Generation for OMP

Generate and edit raster images with OMP's mounted `xd://generate_image` device. Prefer OMP's integrated `openai-codex` route. Authentication belongs to OMP; never put credentials in the payload.

## Required tool path

Before the first image operation in a session, read `xd://generate_image` for the current schema. Execute generation or editing by writing one JSON object to the device:

```text
write(path="xd://generate_image", content=<JSON arguments>)
```

Never call the copied Codex CLI, create an SDK wrapper, or call the OpenAI Images API directly for this workflow.

## Provider and model selection

The user's explicit provider or model choice wins. Read the current device schema before selecting a route.

- If a suitable `openai-codex` catalog model is known to be available in the current session and the schema exposes `model`, select it explicitly. A bundled catalog entry may not be available to the running session; do not assume a particular selector will resolve.
- Otherwise omit `model` and let OMP resolve its configured image role and session model. The default route can try other providers; inspect the returned provider and model. If Codex is required and another provider ran, do not present that result as a Codex result: report the actual route and ask before using it.
- If an explicit model cannot be resolved or fails, report the exact error. Do not silently change an explicitly requested provider or model.
- For an explicitly requested OpenAI API-key or other provider route, use a selector supported by the current schema and available in the session. Never request, print, persist, or place an API key in the device payload.

## Supported OMP controls

Use only fields present in the current `xd://generate_image` schema. The current schema exposes:

- `subject` (required): one complete, detailed prompt
- `action`, `scene`, `composition`, `lighting`, `style`, `text`
- `changes`: requested edits
- `aspect_ratio`: `16:9`, `1:1`, `2:3`, `3:2`, `3:4`, `4:3`, or `9:16`
- `image_size`: `1024x1024`, `1024x1536`, or `1536x1024`
- `input`: local path or base64 image entries
- `model`: optional catalog model selector for this request

Do not invent unsupported CLI/API controls such as `provider`, `quality`, `n`, `background`, `output_format`, `input_fidelity`, masks, or arbitrary dimensions. If the schema changes, the freshly read device documentation takes precedence over this list.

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
3. Select the model or use the configured image role as described above; check the actual provider in the result.
4. Gather the exact prompt, any verbatim text, required invariants, avoid list, aspect ratio/size, and input images.
5. For each input, state its indexed role inside `subject`, for example `Image 1: edit target; Image 2: style reference`.
6. Shape the request into one detailed `subject`; use the other schema fields only when they add clear information.
7. Write the JSON payload to `xd://generate_image`.
8. Inspect the returned artifact visually and read its actual file dimensions. Check subject, composition, text spelling, preserved invariants, prohibited elements, and aspect ratio. If exact pixel dimensions are required, resize locally and validate the final file.
9. Iterate with one targeted change at a time. For edits, repeat all invariants in `subject` and `changes`.
10. For multiple distinct assets or variants, make one device call per asset/variant. Do not expect an unsupported `n` parameter.
11. For preview-only work, show the selected image inline. For a project-bound result, copy every selected final artifact to the requested workspace path and update consuming code or references when needed. Never overwrite an existing asset unless replacement was explicitly requested; otherwise use a versioned sibling filename.
12. Report the actual provider and model, final prompt, and final saved path for every project-bound artifact.

## Payload examples

Generation using OMP's configured image route (inspect the returned provider):

```json
{
  "subject": "A minimal ceramic coffee mug product photograph, clean silhouette, realistic glaze texture, no logo, no text, no watermark",
  "scene": "warm neutral studio backdrop",
  "composition": "wide landscape framing with negative space for landing-page copy",
  "lighting": "soft diffused studio light",
  "style": "photorealistic product photography",
  "aspect_ratio": "3:2",
  "image_size": "1536x1024"
}
```


Edit a local file:

```json
{
  "subject": "Image 1 is the edit target. Replace only the background with a warm sunset sky. Preserve the product, label text, silhouette, camera angle, framing, scale, and surface texture exactly. Add no objects and no watermark.",
  "changes": ["Replace only the background", "Keep the product and label unchanged"],
  "input": [{"path": "C:/project/input/product.png"}]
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
Text (verbatim): "<exact short text, typography and placement when relevant>"
Constraints: <must preserve and must include>
Avoid: <negative constraints>
```

If the user's prompt is already detailed, normalize it without inventing requirements. If it is generic, add only details that materially improve composition or usability. For in-image text, keep it short and explicitly require it to be sharp, legible, correctly spelled, verbatim, and free of extra characters.

Detailed principles: `references/prompting.md`. Reusable recipes: `references/sample-prompts.md`.

## Transparent-background requests

1. First request a genuinely transparent background and real alpha channel in `subject`, not a white background or a checkerboard. Specify preserved details and edge treatment; preserve the generated alpha.
2. If the freshly read device schema exposes a supported native transparency/background control, use it with the documented value as well. Do not invent a parameter or assume a provider supports it. With the current schema, request transparency in the prompt.
3. Inspect the image visually and validate the decoded alpha channel: transparent background/corners, subject opacity and coverage, semitransparent details, and edge fringing. A checkerboard in an opaque image is not transparency. Check against light and dark backgrounds when edges matter.
4. If native transparency is absent or unsuitable, iterate on the request or explain the limitation. For a simple opaque subject, chroma-key extraction is a fallback only when its visual tradeoffs are acceptable. Hair, fur, feathers, smoke, glass, liquids, translucency, reflections, and soft shadows are poor candidates.

For the chroma-key fallback, generate the subject on a perfectly flat `#00ff00` background (or `#ff00ff` if green appears in the subject). Require no shadows, gradients, texture, reflections, floor plane, lighting variation, or key color inside the subject. Save the source artifact and run the bundled helper, replacing `<skill-directory>` with the directory containing this `SKILL.md`:

```text
python "<skill-directory>/scripts/remove_chroma_key.py" --input <source> --out <final.png> --auto-key border --soft-matte --transparent-threshold 12 --opaque-threshold 220 --despill
```

Validate the final alpha, transparent corners, subject coverage, and key-color fringe. Retry once with `--edge-contract 1` for a thin fringe. Do not claim a provider switch guarantees transparency.

## Use-case taxonomy

Generate: `photorealistic-natural`, `product-mockup`, `ui-mockup`, `infographic-diagram`, `scientific-educational`, `ads-marketing`, `productivity-visual`, `logo-brand`, `illustration-story`, `stylized-concept`, `historical-scene`.

Edit: `text-localization`, `identity-preserve`, `precise-object-edit`, `lighting-weather`, `background-extraction`, `style-transfer`, `compositing`, `sketch-to-render`.
