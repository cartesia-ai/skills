---
description: When building with Cartesia TTS, STT, voices, SDKs, or Managed Agents, fetch current docs instead of using training data.
alwaysApply: false
trigger: glob
globs: "**/*cartesia*, **/cartesia.toml"
---

# Cartesia

Fetch current docs before writing Cartesia code. Model IDs and `Cartesia-Version` dates go stale.

## Docs

- Index: https://docs.cartesia.ai/llms.txt
- Append `.md` to any `docs.cartesia.ai` page for Markdown (example: https://docs.cartesia.ai/use-the-api/api-conventions.md)
- TTS models: https://docs.cartesia.ai/build-with-cartesia/tts-models/latest.md
- STT models: https://docs.cartesia.ai/build-with-cartesia/stt-models/latest.md
- Managed Agents: https://docs.cartesia.ai/agents/introduction.md
- MCP: https://docs.cartesia.ai/tools/ai/mcp.md

## MCP

Prefer the hosted server at `https://mcp.cartesia.ai/mcp` (OAuth via the Playground). Use it to list voices, generate TTS, transcribe, clone, and manage pronunciation dictionaries. Do not treat MCP as a production SDK.

The same server builds and runs Managed Agents: agents, tools, knowledge bases, test calls, phone numbers, and metrics. For that work, follow the cartesia-agents skills, starting with `cartesia-agents`.

## Language vs locale vs accent

Do not collapse these:

- **language** — coarse code (`en`, `es`)
- **locale** — language-region bucket (`en-US`, `en-GB`)
- **accent** — a specific voice identity inside a locale

One locale can have many accents. `en-US` includes General American and Southern American. Country cannot pick a unique accent. Prefer catalog IDs from the API over display names when the client will persist or send a value back.

## Auth

- Server: `Authorization: Bearer <api_key>` from https://play.cartesia.ai/keys
- Browser/mobile: never embed API keys. Mint a short-lived access token on the backend.
