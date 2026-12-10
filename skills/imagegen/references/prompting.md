# Prompting best practices for OMP image generation

These principles apply to OMP's `generate_image` tool. Provider-specific options and output formats vary; inspect the saved image, not just its metadata.

## Contents

- [Structure](#structure)
- [Specificity](#specificity)
- [Composition](#composition)
- [Constraints and invariants](#constraints-and-invariants)
- [Text](#text)
- [Input images](#input-images)
- [Iteration](#iteration)
- [Transparency](#transparency)
- [Use-case tips](#use-case-tips)

## Structure

- Put a complete, detailed specification in `subject`.
- Prefer the order: intended use -> scene -> subject -> details -> constraints.
- Use `scene`, `composition`, `lighting`, `style`, and `text` when they clarify rather than duplicate the subject.
- For complex requests, use short labeled lines inside `subject` rather than an ambiguous paragraph.
- Use only controls in the current `generate_image` schema; see `generate_image --help` in OMP's embedded shell.

## Specificity

- If the user prompt is already detailed, normalize it without adding creative requirements.
- If it is generic, add only composition, framing, polish, or scene detail that materially improves the result.
- Do not invent characters, props, brands, slogans, palettes, or narrative beats.
- For photorealism, say `photorealistic` and include relevant real textures such as pores, fabric wear, grain, imperfect surfaces, or natural atmospheric detail.

## Composition

- Specify framing and viewpoint only when useful: close-up, wide, top-down, eye-level, full body.
- Request negative space when the result will sit behind UI or page copy.
- Avoid arbitrary left/right placement unless the user or consuming layout requires it.
- For people, clarify body framing, gaze, scale, pose, and object interaction when these affect the result.
- Keep `aspect_ratio` and `image_size` compatible: landscape ratios normally use `1536x1024`, portrait ratios `1024x1536`, square `1024x1024`.

## Constraints and invariants

- For edits, state `change only X; preserve Y exactly`.
- Repeat identity, geometry, framing, label text, and other critical invariants in every edit iteration.
- Put edit operations in `changes`, but also keep the complete invariant contract in `subject`.
- State prohibited additions explicitly: no extra objects, no extra text, no logo, no watermark.

## Text

- Keep generated text short.
- Pass the exact copy through `text` and repeat it verbatim in `subject` when spelling matters.
- Require `sharp, legible, correctly spelled, verbatim, no extra characters`.
- Specify typography and placement when they matter. For uncommon words, spell them letter by letter if necessary.
- Prefer deterministic SVG/HTML/document tooling instead of image generation for dense tables, long paragraphs, or text-critical diagrams.

## Input images

- Use `input[].path` for local files or `input[].data` plus `mime_type` for base64 content.
- Label every input by index and role inside `subject`: edit target, style reference, composition reference, insert, or base scene.
- References for style/mood/composition imply generation; preserving an existing image while changing a part implies editing.
- For compositing, specify exactly what moves from one indexed image into another and how perspective, scale, shadows, and lighting should match.

## Iteration

- Inspect each returned artifact visually.
- Change one thing per iteration.
- Re-state all invariants on every edit call.
- For several distinct assets or variants, issue one `generate_image` call per requested result.

## Transparency

- First request a genuinely transparent background with a real alpha channel, not a checkerboard or simulated transparency. Preserve fine edges and requested subject details.
- In OMP 19.4.9–19.4.11 request transparency in `subject`, including preservation of existing alpha on edits. Standalone Codex's `transparent_background` and the public API's `background` are not OMP parameters.
- Inspect the result visually and validate decoded alpha, transparent background/corners, subject opacity and coverage, fine details, and edge fringing. Composite against light and dark backgrounds when needed.
- If the result fails validation, iterate or explain the limitation. For a simple opaque subject, chroma key is a fallback only if its visual tradeoff is acceptable; see `SKILL.md` for the helper command.
- Hair, fur, feathers, smoke, glass, liquids, translucency, reflections, and soft shadows are poor chroma-key candidates. Do not promise that switching providers guarantees transparency.

## Use-case tips

Generate:

- `photorealistic-natural`: real photography language, natural texture and imperfect detail; avoid staged polish unless requested.
- `product-mockup`: describe shape, materials, labels, camera, and clean silhouette.
- `ui-mockup`: state target fidelity and focus on hierarchy and practical controls, not concept-art language.
- `infographic-diagram`: define audience, reading order, exact short labels, arrows, and whitespace; use deterministic tools if text density is high.
- `logo-brand`: simple silhouette and balanced negative space; prefer vector tooling for a final production logo.
- `ads-marketing`: audience, positioning, scene, mood, composition, and exact short tagline.
- `productivity-visual`: name the artifact and hierarchy; supply real labels/data.
- `scientific-educational`: define audience, objective, required labels, accuracy constraints, and arrows.
- `illustration-story`: define the concrete scene or panel beats.
- `stylized-concept`: specify medium, material finish, palette, and render style without inventing story elements.
- `historical-scene`: location/date plus required accuracy for clothing, props, and environment.

Edit:

- `text-localization`: change only text; preserve layout, typography, spacing, and hierarchy.
- `identity-preserve`: lock face, body, pose, hair, expression, framing, and scale; change only requested elements.
- `precise-object-edit`: name the exact object and preserve surrounding geometry, texture, and lighting.
- `lighting-weather`: change only environmental conditions; preserve geometry, framing, and identity.
- `background-extraction`: request genuine transparency and preserve fine edges and label text; validate alpha, then consider chroma key only as a fallback.
- `style-transfer`: specify which palette, texture, brushwork, or rendering cues to preserve; prohibit extra elements.
- `compositing`: indexed roles, destination, perspective, scale, lighting, and shadow contract.
- `sketch-to-render`: preserve layout, proportions, perspective, and silhouette while specifying materials and lighting.

Reusable recipes are in `sample-prompts.md`.
