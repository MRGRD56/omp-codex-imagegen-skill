# Image generation for OMP

An [OMP](https://github.com/can1357/oh-my-pi) skill for generating and editing raster images through OMP's `xd://generate_image` device, adapted from the original Codex imagegen skill. It prefers OMP's Codex route and supports reference images, edits, and transparent-background assets.

## Installation

Requires [Node.js 22.20 or later](https://nodejs.org/) and OMP with `xd://generate_image` available. From your project directory, run:

```bash
npx skills add MRGRD56/omp-codex-imagegen-skill --skill imagegen --agent pi -y
```

The [Vercel Skills CLI](https://github.com/vercel-labs/skills) uses `pi` as the agent target for the shared `.agents/skills/` directory; OMP also discovers skills there. For installation across projects, add `--global`:

```bash
npx skills add MRGRD56/omp-codex-imagegen-skill --skill imagegen --agent pi --global -y
```

Global Pi skills use `~/.agents/skills/`. If another `imagegen` skill is already installed in an OMP-specific or shared location, remove or update the duplicate to avoid loading an older version.

## Usage

Ask OMP to generate or edit an image, for example:

> Create a product image of a blue ceramic teapot on a genuinely transparent background.

The skill reads the current `xd://generate_image` schema, uses the available OMP image route, and checks the resulting provider and model. Configure Codex authentication and an available image model in OMP; the skill does not take API keys in its payload. If a specific provider is required, verify that the returned provider matches it.

For transparent assets, the skill first requests a real alpha channel and validates the result. If OMP exposes a compatible background parameter, the skill can use it. Chroma-key removal is a fallback for suitable simple subjects; the bundled helper requires Python and Pillow.

## License and attribution

Adapted from the [OpenAI Codex imagegen skill](https://github.com/openai/codex). See [`skills/imagegen/LICENSE.txt`](skills/imagegen/LICENSE.txt) for its license.
