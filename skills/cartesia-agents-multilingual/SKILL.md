---
name: cartesia-agents-multilingual
description: Set up a Cartesia Managed Agent to speak more than one language, through the Cartesia MCP server. Use when the user wants an agent that speaks another language, lets callers switch languages, serves callers in several languages, or sounds native in a language or accent; or when an agent answers in the wrong language, with the wrong accent, or reads numbers and dates wrongly in a language. Build and test the agent itself with the cartesia-agents skill.
compatibility: Requires the Cartesia MCP server (hosted at https://mcp.cartesia.ai/mcp, sign in through the Cartesia Playground).
---

# Multilingual Cartesia agents

An agent's languages are set in `config.language`, not in its instructions. This skill covers choosing the languages and a voice for each, how callers switch, what the instructions and knowledge need, and testing each language.

The rules in the cartesia-agents skill apply here too: make changes on the dev agent, look IDs up, and read before you write.

**Check before you advise.** Read the [Language](https://docs.cartesia.ai/agents/configuration.md#language) section of the configuration docs before telling the user how switching works. When the docs don't say how something behaves, tell the user it is unknown and test it on a call. Don't present a guess as fact.

## How languages work

- **`language.primary`** is the language every call starts in, for both speech recognition and speech. The introduction is written in it. Use a language such as `en`, or a locale such as `en-GB` for a regional accent.
- **`language.additional`** lists up to 5 other languages the caller can switch to. Each base language may appear once, including the primary, so `en-US` and `en-GB` can't both be configured. Without additional languages, calls stay in the primary language.
- **Switching.** Speech recognition listens for all configured languages, but the agent switches only when the caller asks, and keeps that language until the caller asks for another. A short phrase in another language does not switch it.
- **`language.presets`** gives a language or locale its own `voice_id`, `normalization`, or both. A preset applies only when the agent speaks that exact language or locale, including the primary. A language without one uses the agent's voice and its own conventions for numbers and dates. Sending `presets` replaces the whole map, so read the agent with `get_agent` and include every preset to keep.

## Decide with the user

1. **Languages.** Which languages callers speak, and which one most calls should start in. Use a locale, such as `es-MX` rather than `es`, when the accent matters to the callers.
2. **A voice for each language.** A voice sounds native in every accent listed in its `accents` (read it with `get_voice`), not only the one marked `is_native`, which is just the accent it was recorded in. In a language outside that list, it speaks with its original accent.
   - If the agent's voice lists the locale, it needs no preset.
   - Otherwise, suggest a preset with a voice that has that accent: search `list_voices` for the language, and pick one close to the agent's persona. Let the user listen in the Playground before choosing.
3. **How callers switch.** Because a caller has to ask, suggest offering the switch in the introduction, in the other language: "... ¿En qué le puedo ayudar? Para español, solo dígalo." Every caller hears that line, so let the user decide. Also suggest a line in the instructions: if a caller speaks another configured language without asking, offer to switch to it. Whether speaking another language counts as asking is not documented, so test it.
4. **Numbers and dates.** Each language reads numbers, dates, times, and currency by its own conventions. When the user wants different ones, such as rupee amounts read the Indian English way in US English, set `normalization` in that language's preset to a full locale like `en-IN`. It doesn't accept `auto`, `off`, or a bare code like `en`. See [Text normalization](https://docs.cartesia.ai/build-with-cartesia/capability-guides/text-normalization.md).

Write the change with `update_agent` on the dev agent, with a `version_description` naming the languages added.

## Instructions, knowledge, and tools

- **Instructions.** Say which languages the agent offers and the switching line from step 3. Ask the agent to confirm names, numbers, and dates in the language the caller is using. See the cartesia-agents-prompting skill.
- **Introduction.** Keep it in the primary language, apart from any line offering the switch.
- **Knowledge base.** Documents in one language are translated by the agent as it answers, so the wording isn't checked against an approved translation. Where exact wording matters, such as policies or legal terms, suggest the user add translated documents. See the cartesia-agents-knowledge-base skill.
- **Tools.** Results come back in whatever language the endpoint uses, and the agent reads them out in the caller's language. Callers may give values in their own language, such as a date said in Spanish, so parameter descriptions should say the format the endpoint expects. See the cartesia-agents-tools skill.

## Test each language

Run test calls on the dev agent (see the cartesia-agents skill) covering:

- asking to switch at the start of a call, partway through, and back again
- a caller who simply starts speaking another configured language without asking
- a short phrase in another language, which should not switch
- names, numbers, prices, and dates in each language
- a knowledge question and a tool call after switching

To check across many calls, add a metric such as "Did the agent reply in the language the caller asked for?".

| Symptom | Look at |
|---|---|
| Stays in the primary language after the caller asks | Whether the language is in `language.additional` |
| Doesn't switch when the caller just speaks the other language | Expected: the caller has to ask. Check the instructions offer the switch |
| Sounds accented in a language | Whether the voice's `accents` include that locale, or a preset `voice_id` for it |
| Numbers or dates read the wrong way | The language's conventions, or a `normalization` preset |
| A preset seems to have disappeared | An update sent `presets` without it |

## Docs

- [Language configuration](https://docs.cartesia.ai/agents/configuration.md#language)
- [Multilingual voices](https://docs.cartesia.ai/build-with-cartesia/capability-guides/multilingual-voices.md)
