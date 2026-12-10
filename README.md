# Image generation for OMP

An [OMP](https://github.com/can1357/oh-my-pi) skill for generating and editing raster images with the `generate_image` tool, adapted from the bundled OpenAI Codex imagegen skill. It prefers the Codex subscription route and supports reference images, edits, and cutouts with real alpha.

## Installation

Requires [Node.js 22.20 or later](https://nodejs.org/) for the Skills CLI. For generation, OMP must expose `generate_image` (`generate_image.enabled`) and have a usable image model. From your project directory, run:

```bash
npx skills add MRGRD56/omp-codex-imagegen-skill --skill imagegen --agent pi -y
```

The [Vercel Skills CLI](https://github.com/vercel-labs/skills) uses `pi` as the agent target for the shared `.agents/skills/` directory; OMP also discovers skills there. For installation across projects, add `--global`:

```bash
npx skills add MRGRD56/omp-codex-imagegen-skill --skill imagegen --agent pi --global -y
```

Global Pi skills use `~/.agents/skills/`, a shared location. For an **OMP-only** installation, copy `skills/imagegen/` from this repository to `~/.omp/agent/skills/imagegen/` instead. Use one installation method to avoid duplicate skills.

## Usage

Ask OMP to generate or edit an image, for example:

> Create a product image of a blue ceramic teapot on a genuinely transparent background.

In OMP's embedded shell, `generate_image --help` shows the live arguments. `omp models openai-codex --kind image` lists Codex image selectors. OMP returns temporary file paths and reports which provider/model ran; the skill copies project assets to their destination and verifies the decoded files.

**Transparency:** request it in the prompt. A live `openai-codex/gpt-image-2` call returned a transparent RGBA PNG without chroma key. This is possible, not guaranteed: the skill checks actual alpha before accepting a cutout. Standalone Codex has a `transparent_background` flag, but OMP does not expose it. The optional chroma-key helper for simple opaque subjects requires Python and Pillow.

### Compatibility and sources

- OMP: [tool implementation and output contract in 19.4.11](https://github.com/can1357/oh-my-pi/blob/v19.4.11/packages/coding-agent/src/tools/image-gen.ts) and [hosted adapter](https://github.com/can1357/oh-my-pi/blob/v19.4.11/packages/ai/src/images/openai-hosted.ts). These match the locally exercised 19.4.9 release.
- Codex: [bundled imagegen skill](https://github.com/openai/codex/blob/3ce49efb2151da65cd03d45b6ba46441b7edcfcd/codex-rs/skills/src/assets/samples/imagegen/SKILL.md) and [native tool implementation](https://github.com/openai/codex/blob/3ce49efb2151da65cd03d45b6ba46441b7edcfcd/codex-rs/ext/image-generation/src/tool.rs). Its tool arguments, save paths and optional CLI fallback are not OMP interfaces.
- OpenAI: [Image API output options](https://developers.openai.com/api/docs/guides/image-generation#customize-image-output). Model-specific API controls do not imply that OMP forwards them.

## License and attribution

Adapted from the [OpenAI Codex imagegen skill](https://github.com/openai/codex). See [`skills/imagegen/LICENSE.txt`](skills/imagegen/LICENSE.txt) for its license.
