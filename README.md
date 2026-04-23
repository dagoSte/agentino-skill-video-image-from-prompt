# video-image-from-prompt

> **Generate a still image from a text prompt. OpenAI Images (`gpt-image-1` / `dall-e-3`) or OpenRouter multimodal chat (`google/gemini-2.5-flash-image`, Flux, etc.). Designed as the generative source for video-slideshow pipelines.**

An Agentino skill that turns a text prompt into a single PNG on disk. Built as the "frame factory" for generative video pipelines — chain multiple calls to produce the image set for [`video-slideshow`](https://github.com/agentino-os/agentino-skill-video-slideshow), or use directly for one-off renders.

Two providers supported out of the box:

- **`openai`** — hits `/v1/images/generations`. Uses your native OpenAI API key.
- **`openrouter`** — hits `/v1/chat/completions` with multimodal models. Uses your OpenRouter key. Any image-capable chat model works: `google/gemini-2.5-flash-image` (default, cheap + fast), `openai/gpt-image-1` (routed), Black Forest's Flux models, etc.

`provider: auto` picks OpenAI when `OPENAI_API_KEY` is set, otherwise OpenRouter. Agentino's saved keys (`~/.agentino/env`) are auto-loaded.

## Install

Requires [Agentino](https://github.com/dagoSte/agentino) ≥ `1.2.0-rc.1` and at least one API key (OpenAI or OpenRouter).

```bash
agentino marketplace install agentino-os/agentino-skill-video-image-from-prompt
agentino skill show video-image-from-prompt

# Option A — native OpenAI
agentino config set-key openai sk-...
# Option B — OpenRouter (multi-model routing)
agentino config set-key openrouter sk-or-v1-...
```

Agentino persists both in `~/.agentino/env` and the skill auto-hydrates them at runtime. Alternatively, pass `api_key` explicitly on every call.

OpenAI keys: <https://platform.openai.com/api-keys>. OpenRouter: <https://openrouter.ai/keys>.

## Use

### OpenAI (auto or explicit)

```bash
agentino skill exec video-image-from-prompt \
  -i prompt="A pastel minimalist illustration of a tiny AI agent on a wooden desk, morning light, 3D render, no text" \
  -i output_path=/tmp/scene1.png \
  -i size=1536x1024 \
  -i quality=high
```

### OpenRouter (Gemini Flash Image default)

```bash
agentino skill exec video-image-from-prompt \
  -i prompt="A pastel minimalist illustration of a tiny AI agent on a wooden desk" \
  -i output_path=/tmp/scene1.png \
  -i provider=openrouter
# → uses google/gemini-2.5-flash-image (fast, ~$0.04/image)
```

### OpenRouter with a specific model

```bash
agentino skill exec video-image-from-prompt \
  -i prompt="..." \
  -i provider=openrouter \
  -i model="black-forest-labs/flux-1.1-pro" \
  -i output_path=/tmp/flux.png
```

### Example output

```json
{
  "output_path": "/tmp/scene1.png",
  "provider": "openrouter",
  "model": "google/gemini-2.5-flash-image",
  "size": "1024x1024",
  "quality": "n/a",
  "prompt_tokens_est": 36,
  "bytes": 770265
}
```

## Use with agentino run

```bash
agentino run "generate an image of 'a minimal desk scene with a laptop in morning light' and save to /tmp/scene.png"
```

The LLM planner picks this skill on any "generate an image", "render a picture", "create an illustration" phrasing. It extracts the prompt and the output path from your prose; keys (`OPENAI_API_KEY` / `OPENROUTER_API_KEY`) are auto-hydrated from `~/.agentino/env`.

## Inputs

| Input | Type | Default | Description |
|---|---|---|---|
| `prompt` | string | **required** | Text prompt (≤ 4000 chars). Be concrete about subject, style, framing, lighting. |
| `output_path` | string | `<tmp>/image.png` | Destination PNG. Extension forced to `.png`. |
| `provider` | string | `auto` | `auto` \| `openai` \| `openrouter`. `auto` picks OpenAI if its key is set, else OpenRouter. |
| `model` | string | provider default | OpenAI: `gpt-image-1` (default) / `dall-e-3`. OpenRouter: any image-capable chat model; default `google/gemini-2.5-flash-image`. |
| `size` | string | `1024x1024` | OpenAI gpt-image-1: `auto`, `1024x1024`, `1024x1536`, `1536x1024`. OpenAI dall-e-3: `1024x1024`, `1024x1792`, `1792x1024`. OpenRouter: hint only — the model decides the final size. |
| `quality` | string | `high` | OpenAI gpt-image-1: `low` / `medium` / `high` / `auto`. OpenAI dall-e-3: `standard` / `hd`. Ignored by OpenRouter. |
| `api_key` | string | `$OPENAI_API_KEY` or `$OPENROUTER_API_KEY` | API key. Auto-loaded from `~/.agentino/env` at runtime. |
| `base_url` | string | provider default | Override the API base URL (for OpenAI-compatible proxies or self-hosted gateways). |

## Outputs

- **`output_path`** — absolute path to the saved PNG.
- **`provider`**, **`model`**, **`size`**, **`quality`** — what was actually requested.
- **`prompt_tokens_est`** — crude character-based estimate of prompt tokens (neither endpoint returns authoritative usage for images).
- **`bytes`** — PNG size on disk.

## How it works

1. **Hydrate env** — if `OPENAI_API_KEY` / `OPENROUTER_API_KEY` aren't in `os.environ` but `~/.agentino/env` has them, copy the values in. Matches Agentino's own convention so `agentino config set-key` keys "just work" without extra exports.
2. **Resolve provider** — `auto` picks OpenAI if available, otherwise OpenRouter, otherwise errors out with a clear message.
3. **Validate inputs** — prompt non-empty and ≤ 4000 chars, `size` matches a supported shape for the chosen provider.
4. **OpenAI path** — POST to `/v1/images/generations` with Bearer token, `gpt-image-1` requests `output_format=png`, `dall-e-3` requests `response_format=b64_json`. Decode inline `b64_json` or download `url` via a second `httpx` call.
5. **OpenRouter path** — POST to `/v1/chat/completions` with `modalities: ["image","text"]` and the chosen image-capable model. Parse the multimodal response looking for `message.images[].image_url.url` (Gemini shape), `message.content[].image_url.url` (OpenAI shape), or inline `data:image/…;base64,…` URLs in plain text content.
6. **Write the PNG** to the resolved `output_path`, creating parent directories as needed.

Any non-2xx response is surfaced verbatim as a `RuntimeError` so the provider's own validation errors are visible for debugging.

## Safety

- `sandbox_level: none` with an explicit `allowed_env` gate that lets ONLY `OPENAI_API_KEY` and `OPENROUTER_API_KEY` cross the env scrub barrier. No other secrets are visible to the skill.
- `network_access: true` (the chosen provider endpoint only, via `httpx`; pass `base_url` to switch to a proxy).
- `file_access: read-write` (writes the PNG).
- `agentino skill exec skill-security-check -i path=skill.yaml` → zero findings.

## Notes on cost

| Provider / model | Typical cost per 1024×1024 |
|---|---|
| OpenAI `gpt-image-1` @ `high` quality | ~$0.07 |
| OpenAI `dall-e-3` @ `hd` | ~$0.08 |
| OpenRouter `google/gemini-2.5-flash-image` | ~$0.04 |
| OpenRouter `black-forest-labs/flux-1.1-pro` | ~$0.04 |

Budget accordingly when chaining N images in a generative pipeline — every shot is one API call.

## License

MIT — see [`LICENSE`](./LICENSE).
