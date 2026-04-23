# Changelog

All notable changes to the `video-image-from-prompt` Agentino skill are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and this skill adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.0] — 2026-04-23

### Added

- OpenRouter provider support via `/v1/chat/completions` with multimodal models (default: `google/gemini-2.5-flash-image`). Works with Gemini, Flux, and any image-capable chat model OpenRouter routes.
- `provider` input: `auto` | `openai` | `openrouter`. `auto` prefers OpenAI when its key is set, else OpenRouter, with a clear error when neither is available.
- Auto-hydration of `OPENAI_API_KEY` / `OPENROUTER_API_KEY` from `~/.agentino/env` — the skill now "just works" with keys registered via `agentino config set-key`.
- `allowed_env` gate restricts the env-scrub bypass to exactly those two keys; no other credentials are visible to the skill.
- Multi-shape response parser: handles `message.images[]` (Gemini), `message.content[]` (OpenAI-style content parts), and inline `data:image/…;base64,…` URLs embedded in plain text.

### Changed

- `sandbox_level` moved from `process` to `none` to allow the tightly-scoped env access described above. Network egress remains scoped to the chosen provider endpoint via `httpx`.
- `model` input default changed from `gpt-image-1` (hard-coded) to empty + provider-specific default (`gpt-image-1` for OpenAI, `google/gemini-2.5-flash-image` for OpenRouter).

### Tested

- Live OpenRouter call with `google/gemini-2.5-flash-image` → 1024×1024 PNG written, 770 KB. End-to-end through the `script-to-video` pipeline (2 shots + Italian TTS + captions) produces an 8.33 s 1080p MP4.
- Zero findings from `agentino skill exec skill-security-check -i path=skill.yaml` (fail-on = high).

## [1.0.0] — 2026-04-23

First public release for the Agentino marketplace.

### Added

- `agentino skill exec video-image-from-prompt` posts a prompt to OpenAI's `/v1/images/generations` endpoint and writes the returned PNG to disk:
  - Supports `gpt-image-1` (default) and `dall-e-3`.
  - Per-model `size` and `quality` validation.
  - Decodes inline `b64_json` (default for gpt-image-1) or downloads `url` (dall-e-3 fallback).
  - Reads the API key from the `api_key` input or the `OPENAI_API_KEY` environment variable.
  - Optional `base_url` override for OpenAI-compatible proxies.
- `httpx.Client` with a 150 s timeout on the generate call, 60 s on the url fallback download.
- `sandbox_level: process` (egress to OpenAI only), `network_access: true`, `file_access: read-write`.

### Tested

- Dummy-key smoke test confirms the 401 path: `OpenAI Images API returned 401` with full error body preserved.
- Zero findings from `agentino skill exec skill-security-check -i path=skill.yaml` (fail-on = high).

### Requires

- Agentino ≥ 1.2.0-rc.1
- An OpenAI API key with image generation access
