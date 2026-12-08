# ElevenLabs to Cartesia feature map

How each kind of ElevenLabs agent feature lands on Cartesia. ElevenLabs' export format changes often, so this file names features, not fields. Read the field names from the export itself ([export.md](export.md) says how to get one), and Cartesia's from the `create_agent` and `create_agent_tool` schemas and [Cartesia's docs](https://docs.cartesia.ai/agents/configuration.md).

For any setting, work out what it does for the caller, then look in Cartesia's current schemas and docs for a way to get the same result: a config field, a tool, the instructions, or the user's own endpoint. Report it as unmatched only after looking, and don't invent a field that isn't in the schema.

## Carries over

- **Prompt and first message:** the system prompt becomes `instructions` and the first message `initial_message`, with `{{variables}}` written the same way. An empty first message means the agent waits for the caller.
- **First-message interruptions:** Cartesia's `initial_message_interruptions` is `allow`, `ignore` (play it in full and drop what the caller said over it), or `respond_after` (play it in full, then answer). ElevenLabs splits this across two settings: whether the first message can be interrupted, and whether the caller's speech is still transcribed while it can't. Confirm the choice with the user.
- **Model and backup models:** match the model against Cartesia's `list_agent_models`, where version numbers use dots, not dashes. If nothing matches, ask the user to pick from the list. A custom LLM carries over when it speaks the chat completions API.
- **Speech settings:** recognition keywords, speech speed, timezone, and the silence check-in and end-call timers have Cartesia counterparts. Clamp values outside Cartesia's ranges; ElevenLabs' "off" (`-1`) becomes Cartesia's maximum or `null`.
- **Languages:** the default language and the extra languages carry over, with a Cartesia voice picked for each. Callers switch through a built-in tool that turns on once there's a second language, so ElevenLabs' language detection tool needs nothing. See the cartesia-agents-multilingual skill.
- **System tools:** end call, skip turn, voicemail detection, keypad tones (Cartesia's `send_dtmf`), and transfer to number.
- **Webhook and client tools,** with their parameters, headers, and response assignments. See the cartesia-agents-tools skill.
- **Knowledge base:** download each document and folder from ElevenLabs and upload it with the cartesia-agents-knowledge-base skill. Documents ElevenLabs pastes into the prompt on every call are searched when needed on Cartesia, so put short ones the agent must always know into `instructions`.
- **Pre-call (conversation initiation) webhook:** becomes Cartesia's pre-call webhook.
- **Post-call webhook:** becomes a Cartesia event webhook. Create it with `create_event_webhook`, which sets a placeholder secret, and have the user set the real secret in the Cartesia Playground. Its payload and signing differ, so the user's receiver needs changes, and it has no evaluation results or audio.
- **Evaluation criteria, data collection, and call analytics:** become agent metrics that ask the same questions of each call.
- **Phone numbers:** the user links their Twilio account or SIP trunk (Exotel included) in the Cartesia Playground, then each number is imported with `import_phone_number`. Do this only when going live.
- **Batch calls** aren't in the agent export. Recreate upcoming ones against the new agent with `create_call_batch`.

## Needs rework

- **Voice:** ElevenLabs voices don't port. Pick a close Cartesia voice with `list_voices`, or clone one if the user owns the rights to it. Fine voice settings such as stability have no counterpart: use the voice's `emotion`, `speed`, and `volume`, tried in the Playground.
- **Audio tags:** if the prompt tells the LLM to write ElevenLabs audio tags such as `[laughs]`, tell the user they're ElevenLabs-specific and remove those instructions with their OK. Users who want tags on Cartesia can read Cartesia's [SSML tags](https://docs.cartesia.ai/build-with-cartesia/capability-guides/ssml-tags.md); pass on the docs' caveat that the volume, speed, and emotion tags are in beta. Don't add tags or strip brackets on your own.
- **Pronunciation dictionaries:** download each from ElevenLabs and recreate it with `create_pronunciation_dict`, turning each rule into a Cartesia entry as Cartesia's [custom pronunciations](https://docs.cartesia.ai/build-with-cartesia/capability-guides/custom-pronunciations.md) docs describe. Rules Cartesia's IPA doesn't cover become sounds-like spellings. Set each entry's `case_sensitive` explicitly.
- **Background sound:** ElevenLabs uses presets; Cartesia plays an audio file the user uploads in the Playground. Set the volume by ear.
- **Credentials:** exports carry a reference to each stored secret, never its value, and the Cartesia MCP can't send credentials. Create tools and custom LLMs without them, and list each one so the user can add it in the Cartesia Playground. If a header holds what looks like a key typed in directly, leave it out and have the user add it in the Playground instead.
- **ElevenLabs' default personality:** unless the agent turns it off, ElevenLabs adds personality text the export doesn't include. Tell the user, and if they want to keep how it sounded, have them describe it and add that to `instructions`.
- **Realtime voice mode:** ElevenLabs picks recognition, model, and voice as one bundle. Pick a Cartesia model and voice as usual.

## Same result, different setup

- **Workflows and agent transfers:** follow [workflows.md](workflows.md).
- **Per-call overrides:** web calls take `config_overrides` on the WebRTC or WebSocket session. Phone calls have none, so turn the parts that vary into `{{variables}}` filled by a pre-call webhook.
- **A first message or prompt per language:** follow "A starting language per call" in the cartesia-agents-multilingual skill. Otherwise, write one first message that works for every caller.
- **Tool behavior settings** (parallel calls, interruption mode, call sounds, error handling): combine lookups the agent always needs together into one endpoint; use `pre_tool_speech` to tell the caller what's happening and `execution_mode: "async"` to keep talking during a slow tool; have the endpoint return errors the agent can explain, and say in the tool description what to do on failure.
- **Backup model wait time:** Cartesia's fallback takes over on its own, with no wait to set.
- **Maximum call length:** outbound calls and batches take `max_call_duration_minutes`. Inbound calls have no limit to set, and the agent can't tell how long a call has run. Have the instructions wrap up at a set point in the conversation, or for a hard cutoff, add a webhook tool that sends `{{system__conversation_id}}` to the user's endpoint, which reads the call's `start_time` from Cartesia's API and returns the minutes elapsed.
- **MCP servers and code tools:** Cartesia agents call only webhook, client, and system tools. The user builds a self-hosted endpoint that does the same work, with a webhook tool for each action. Secrets move to that endpoint.
- **Data sent with a transfer** (SIP headers and the like): Cartesia transfers carry no data, so relay it through the user's endpoints as [workflows.md](workflows.md) describes.
- **The widget:** Cartesia has no client components. The user's server creates a WebRTC or WebSocket session, and the user builds the page around it.
- **Branches and traffic splits:** each branch becomes a version, and Cartesia's traffic allocations split new calls between versions. They're only in the Cartesia API, with no Playground page or MCP tool, so the user sets them up through the API.
- **Platform settings** (guardrails, retention, auth, concurrency, hold queue): write the guardrails the agent relied on into `instructions`, and tell the user about the other settings it used.

## Not available on Cartesia

Cartesia agents are voice-only, so these don't carry over. Say so plainly:

- Text-only chat.
- WhatsApp and SMS.
- File uploads.
