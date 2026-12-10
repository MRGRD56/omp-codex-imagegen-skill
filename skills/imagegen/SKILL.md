---
name: "imagegen"
description: "Generate or edit raster images in OMP with the generate_image tool. Use for photos, illustrations, textures, sprites, mockups, reference-based variants, and cutouts with real alpha. Prefer Codex image generation through OMP. For deterministic diagrams and existing vector assets, use their native format instead."
---

# Image Generation for OMP

Use OMP's `generate_image` tool for generation and editing. Prefer the `openai-codex` route unless the user chooses another. Authentication belongs to OMP. Do not start a separate Codex CLI, call an external API, or request credentials to work around an unavailable tool.

## Calling the tool

Use the schema exposed by the running session. In OMP's embedded shell, inspect `generate_image --help` before the first call, then run e.g.:

```bash
generate_image 'A glazed blue ceramic teapot on a truly transparent background. Preserve its handle opening and antialiased edges; no floor, shadow or checkerboard.' --image-size 1024x1024
```

`generate_image` is a session tool, not a standalone program on `PATH`. If exposed as a structured tool, pass the JSON object directly (e.g. `await tool.generate_image(args)` in OMP eval). The shell form also accepts `generate_image -j '<JSON object>'` or `generate_image @request.json`. Use underscore field names in JSON; shell flags use hyphens. If the tool is missing, check `generate_image.enabled` and any explicit tool filter. Installing this skill does not enable generation. Do not use the former `xd://generate_image` device.

## Provider and model selection

Run `omp models openai-codex --kind image` to discover Codex image entries. If `gpt-image-2` is listed there, `model: "openai-codex/gpt-image-2"` pins that catalog route; it does not force the hosted backend to run a particular image model. Use the actual provider/model reported in the result.

- Honor an explicit provider/model. If it is unavailable or the pinned call fails, report the error; do not silently substitute another route.
- Without a hard provider requirement, omit `model` to use OMP's configured image role, active-model candidates and fallbacks when no suitable preferred selector is available. If Codex is required, **do not** send the prompt or inputs via an unpinned fallback chain.

## Supported OMP controls

Consult the live tool help for supported fields. OMP 19.4.9–19.4.11 exposes:

- `subject` (required): one complete, detailed prompt
- `action` (what the subject is doing), `scene`, `composition`, `lighting`, `style`, `text`. `action` does **not** select generate vs. edit; on the hosted route, supplying input images selects edit.
- `changes`: requested edits
- `aspect_ratio`: `16:9`, `1:1`, `2:3`, `3:2`, `3:4`, `4:3`, or `9:16`
- `image_size`: `1024x1024`, `1024x1536`, or `1536x1024`
- `input`: `[{ "path": "relative/or/absolute.png" }]` (relative to session cwd; regular image, up to 35 MiB per local file), or `[{ "data": "<raw base64>", "mime_type": "image/png" }]`. A base64 data URL supplies its own MIME type. Individual providers can impose tighter limits.
- `model`: optional catalog model selector for this request

There are no request fields for `provider`, `quality`, `n`, `background`, `transparent_background`, `output_format`, masks, `input_fidelity`, arbitrary dimensions or an output path in these versions. Do not pass Codex-native or public OpenAI API parameters through `-j`. If a later session exposes a new field, check its documented provider support.

`image_size` takes precedence over an inferred OpenAI size. OMP sends the resolved size to hosted OpenAI transports and adds a shape hint for Codex. If the returned dimensions differ from an explicit `image_size`, OMP resamples before saving (JPEG stays JPEG; other resized outputs become PNG). With only `aspect_ratio` or neither option, OMP leaves the returned raster at its native dimensions. Check the saved file; do not resize a matching image again.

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
7. Call `generate_image`. Open the temporary files listed in the result text or `details.imagePaths`; `details` also gives `provider`, `model` and `imageCount`. The underlying tool returns text and image blocks; OMP eval exposes them as `text` and `images`. Do not dump the image data. If the provider returns no images, the tool raises an error; do not treat provider text as an artifact.
8. Check the actual file format, dimensions, subject, text, preserved details and prohibited elements. The hosted request asks for WebP, but the saved file may be PNG. Keep the actual format or explicitly transcode; never just rename the extension.
9. Iterate with one targeted change at a time. For edits, repeat all invariants in `subject` and `changes`.
10. For multiple distinct assets or variants, make one `generate_image` call per asset or variant.
11. For preview-only work, show the selected image inline. For a project-bound result, copy each selected output to the workspace and update consuming references when needed. Never leave a project dependency in the OS temp directory or overwrite an existing asset unless replacement was requested.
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
  "subject": "Image 1 is the edit target. Change only the glaze from red to cobalt blue. Preserve its silhouette, framing, highlights and transparent background. Add no shadow, backdrop or text.",
  "changes": ["Change the glaze color only", "Preserve the existing alpha and edge detail"],
  "input": [{"path": "assets/red-button.png"}]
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

1. **Primary method in OMP: request the generator's own alpha in `subject`.** Ask for a genuinely transparent background. For edits, explicitly preserve existing transparent areas unless the user wants them changed. This can produce native transparency without chroma key or background removal. It is not guaranteed, and there is no separate background switch in the OMP versions above.
2. **Do not mix APIs.** Standalone Codex's `image_gen.imagegen` takes `transparent_background: true` and maps it to a transparent background for both generation and edits. The public OpenAI Image API documents `background: "transparent"` with PNG/WebP on supported models. Neither parameter is an OMP tool argument. Do not change provider, model or billing route to obtain this control without permission.
3. Decode the **original** returned file before any conversion. For example, with Pillow: `python -c "from PIL import Image; import sys; im=Image.open(sys.argv[1]); a=im.convert('RGBA').getchannel('A'); print(im.format, im.size, a.getextrema())" result.png`. `(255, 255)` is opaque, including a painted checkerboard; `(0, 0)` is invisible. A varied range is only a first check: sample expected background and subject pixels, then composite on light and dark backgrounds to inspect edges. Keep good native alpha as-is. If PNG is requested and the artifact is WebP with alpha, transcode without flattening.
4. If the alpha is missing or unusable, retry with one targeted prompt change or explain the limitation. Use chroma key only for a simple opaque subject where the visual tradeoff is acceptable. Hair, fur, feathers, smoke, glass, liquids, translucency, reflections, and soft shadows are poor candidates.

For the chroma-key fallback, generate the subject on a perfectly flat `#00ff00` background (or `#ff00ff` if green appears in the subject). Require no shadows, gradients, texture, reflections, floor plane, lighting variation, or key color inside the subject. Save the source artifact and run the bundled helper, replacing `<skill-directory>` with the directory containing this `SKILL.md`:

```text
python "<skill-directory>/scripts/remove_chroma_key.py" --input <source> --out <final.png> --auto-key border --soft-matte --transparent-threshold 12 --opaque-threshold 220 --despill
```

Validate the final alpha, transparent corners, subject coverage, and key-color fringe. Retry once with `--edge-contract 1` for a thin fringe. Do not claim a provider switch guarantees transparency.

## Use-case taxonomy

Generate: `photorealistic-natural`, `product-mockup`, `ui-mockup`, `infographic-diagram`, `scientific-educational`, `ads-marketing`, `productivity-visual`, `logo-brand`, `illustration-story`, `stylized-concept`, `historical-scene`.

Edit: `text-localization`, `identity-preserve`, `precise-object-edit`, `lighting-weather`, `background-extraction`, `style-transfer`, `compositing`, `sketch-to-render`.
