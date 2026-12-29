# GRTec LM Studio LLM Prompt

ComfyUI nodes that turn a short instruction (Japanese or English) into a
Krea 2 image prompt, using a local [LM Studio](https://lmstudio.ai/) model
and bundled system prompts.

- **LM Studio LLM Prompt 2D** — anime / illustration prompts
- **LM Studio LLM Prompt 3D** — photoreal prompts

## Requirements

- LM Studio with its local server started (default `http://localhost:1234`)
- Recommended model: `gemma-4-26b-a4b-it-ultra-uncensored-heretic-i1`.
  Other models are not guaranteed to work.

## Inputs

- `user_input` — your instruction
- `model` — model name served by LM Studio (type it in)
- `race` — subject ethnicity, or Unspecified (3D node only)
- `nsfw_safeguard` — when ON, the model is instructed to keep output
  fully clothed and non-sexual. This is a best-effort instruction to the
  LLM, not a guarantee: the generated prompt, and especially the final
  image, may still turn out revealing depending on the model and your
  workflow. Always check the result yourself.
- `system_prompt_version` — bundled system prompt version
- `seed` — -1 for random, fixed value for reproducibility
- `megapixels` / `aspect_ratio` — target resolution; `auto` lets the model
  choose the aspect ratio from the composition
- `server_url`, `temperature`, `max_tokens`, `timeout`
- `api_key` — only if your LM Studio server requires one. Note that it is
  saved inside the workflow file, so do not share workflows containing it.

## Outputs

- `prompt` — generated English prompt
- `preview` — same text, for display nodes
- `width` / `height` — resolution from megapixels and aspect ratio,
  rounded to multiples of 64

## License

AGPL-3.0-or-later. See [LICENSE](LICENSE).

Sample workflows and models: see the GRTec page on Civitai.
