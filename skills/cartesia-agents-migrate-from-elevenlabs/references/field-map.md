# ElevenLabs to Cartesia field map

Read the source from an ElevenLabs agent export ([export.md](export.md) says how to get one). Cartesia's `create_agent` and `create_agent_tool` schemas name the Cartesia fields and their ranges. This file covers only what those don't tell you.

Both platforms change often, so treat this file as a starting point. For an ElevenLabs setting this file doesn't cover, work out what it does for the caller, then look in Cartesia's current schemas and docs for a way to get the same result: a config field, a tool, the instructions, or the user's own endpoint. Report it as unmatched only after looking, and don't invent a field that isn't in the schema.

## Carries over unchanged

The system prompt and its `{{variables}}`, test values for dynamic variables, timezone, ASR keywords, speech speed, and webhook and client tool definitions, including their parameter schemas, headers, and response assignments.

## Convert these

- **First message:** `""` means the agent waits for the caller; send `initial_message: null`.
- **First-message interruptions:** Cartesia's `initial_message_interruptions` has three options. `allow` lets the caller cut the first message off. `ignore` plays it in full and drops what the caller said over it. `respond_after` plays it in full, then answers what the caller said. ElevenLabs uses two flags: `disable_first_message_interruptions: false` becomes `allow`. When it's `true`, `turn.transcribe_on_disabled_interruptions: true` (the caller's speech is still transcribed) becomes `respond_after`, and `false` becomes `ignore`. That flag also covers other times interruptions are off, such as during tools, so confirm the choice with the user.
- **Languages:** `language` becomes `language.primary`, and the keys of `language_presets` become `language.additional`, at most 5 and one per base language. Each preset's `overrides.tts.voice_id` is an ElevenLabs voice, so pick a Cartesia voice for that language and set it in `language.presets`. Callers switch language through a built-in tool that turns on once `additional` has a language, so ElevenLabs' `language_detection` tool needs nothing. The cartesia-agents-multilingual skill covers voices, switching, and testing each language.
- **`-1` means off or no limit in ElevenLabs.** Max tokens `-1` becomes `null`. The silence end-call timer can't be turned off in Cartesia, so `-1` becomes its maximum.
- **Out-of-range values:** clamp them to the range in the Cartesia schema and say so in the report.
- **Model:** match `prompt.llm` against Cartesia's `list_agent_models`. ElevenLabs separates version numbers with dashes (`claude-sonnet-4-6`) and Cartesia with dots (`claude-sonnet-4.6`). If nothing matches, ask the user to pick from the list.
- **Backup models:** `backup_llm_config` `default` becomes fallback `auto`, `disabled` becomes `null`, and `override` becomes `explicit` with at most 3 ids, each matched like the model.
- **Custom LLM:** only when `api_type` is `chat_completions`.

## Easy to get wrong

- **System tools** are under `conversation_config.agent.prompt.built_in_tools`. `play_keypad_touch_tone` is Cartesia's `send_dtmf`. `end_call`, `skip_turn`, `voicemail_detection`, and `transfer_to_number` keep their names. Their settings keep their names too, except `voicemail_message`, which becomes `message`, and each transfer's `transfer_destination`, which becomes `destination`.
- **`soft_timeout_config` is not a silence timer.** It plays a filler line while the LLM is slow. The caller-silence check-in is `turn.turn_timeout`.
- **Header variables:** a header written as `{"variable_name": ...}` becomes `{"type": "dynamic_variable", "name": ...}`.
- **Knowledge base in the prompt:** a document with `usage_mode: "prompt"` is pasted into ElevenLabs' prompt on every call, while Cartesia's knowledge base is searched when the agent needs it. Put short documents the agent must always know into `instructions`, and upload the rest as knowledge base documents with the cartesia-agents-knowledge-base skill.
- **ElevenLabs' default personality:** when `ignore_default_personality` is `false`, ElevenLabs adds its own personality text that the export doesn't include, so the agent may sound different on Cartesia. Tell the user, and if they want to keep how it sounded, ask them to describe it and add that to `instructions`.
- **Realtime voice mode:** a `realtime_model` means ElevenLabs picked the speech recognition, LLM, and voice as one bundle. Pick a model from Cartesia's `list_agent_models` and a voice as for any other agent.
- **Call analytics:** ElevenLabs' `sentiment_analysis` and `topic_discovery` become Cartesia agent metrics that ask the same questions of each call.
- **Batch calls** aren't part of the agent export. Recreate upcoming ones against the new agent with Cartesia's `create_call_batch`.
- **Phone numbers:** the export's `phone_numbers` lists the numbers on the agent. Twilio numbers come in through a Twilio provider, and SIP numbers, including Exotel's, through a SIP trunk provider. Have the user link the provider in the Cartesia Playground, then import each number with Cartesia's `import_phone_number` and the new agent's id.

## Fetch separately

- **Tools:** the ElevenLabs dashboard copy has the agent's tools in full in `prompt.tools`; other exports and workflow nodes list only ids. Read each missing one with ElevenLabs' `GET /v1/convai/tools/{tool_id}`, create it with Cartesia's `create_agent_tool`, and attach the new ids.
- **Knowledge base:** `prompt.knowledge_base` only has locators. Download each document with ElevenLabs' `GET /v1/convai/knowledge-base/{id}/content` and upload it with Cartesia's `create_knowledge_documents`. Locators of type `folder` become Cartesia folders.
- **Credentials:** ElevenLabs exports a secret as `{"secret_id": ...}`, never its value, and the Cartesia MCP can't send credentials. Create the tool or custom LLM without the secret, and list each one in the report so the user can add it in the Cartesia Playground.

## Same result, different setup

These ElevenLabs settings have no field of the same kind on Cartesia. Use the alternative, check Cartesia's docs for anything newer, and note the change in the migration report.

- **`enable_parallel_tool_calls`:** if the agent always needs several lookups together, combine them into one endpoint and one webhook tool.
- **A tool's `interruption_mode` or `tool_call_sound`:** use the tool's `pre_tool_speech` to tell the caller what's happening, and `execution_mode: "async"` to keep talking while a slow tool runs.
- **A tool's `tool_error_handling_mode`:** have the endpoint return an error the agent can explain, and say in the tool description what the agent should do when the tool fails.
- **`cascade_timeout_seconds`:** Cartesia's fallback models take over on their own, with no wait to set. Keep `fallback_strategy` and tell the user.
- **`conversation.max_duration_seconds`:** on outbound calls and call batches, set Cartesia's `max_call_duration_minutes` when creating them. Inbound calls have no limit to set. The agent can't tell how long a call has run, so to keep calls short, have the instructions start wrapping up once the call reaches a set point in the conversation, such as after the main task is done. If the user needs a hard cutoff, add a webhook tool that sends `{{system__conversation_id}}` to the user's endpoint, which reads the call's `start_time` from Cartesia's `GET /agents/calls/{call_id}` and returns the minutes elapsed. Have the instructions call it and end the call past the limit.
- **A language preset's `first_message_translation` or `overrides.agent`:** Cartesia's presets set only the voice and how numbers and dates are read. To start calls in different languages, follow "A starting language per call" in the cartesia-agents-multilingual skill: web calls set `language`, `initial_message`, and the voice per call in the session's `config_overrides`, and phone calls use one agent per starting language, since outbound calls take only dynamic variables. Otherwise, write one first message that works for every caller, such as offering the other languages.
- **MCP servers (`mcp_server_ids`) and code tools:** Cartesia agents call only webhook, client, and system tools. Have the user build a self-hosted endpoint that does what the MCP server or code did, and point a webhook tool at it for each action the agent takes. The code's secrets move to that endpoint.
- **The ElevenLabs widget:** Cartesia has no client components to embed. For calls in a browser, the user's server creates a Cartesia WebRTC or WebSocket session, and the user builds the page around it.
- **Voice settings** (`stability`, `similarity_boost`, and the like): set the voice's `emotion`, `speed`, and `volume` in Cartesia's agent config, and have the user try them in the Cartesia Playground. If the prompt asks the LLM to write ElevenLabs audio tags such as `[laughs]`, or `expressive_mode` is on, tell the user those tags are ElevenLabs-specific and remove the instructions with their OK. If the user wants tags on Cartesia, point them to Cartesia's [SSML tags](https://docs.cartesia.ai/build-with-cartesia/capability-guides/ssml-tags.md) and pass on the docs' caveat: the volume, speed, and emotion tags are in beta and subject to change. Don't add tags or strip brackets from the prompt on your own.
- **Branches and traffic splits:** each branch becomes a version of the agent, and Cartesia's traffic allocations (`PUT /agents/{agent_id}/traffic-allocation`) split new calls between versions. They're only in the Cartesia API, with no Playground page or MCP tool, so tell the user to set the split up through the API.
- **Platform settings** (guardrails, retention, auth allowlist, concurrency limits, hold queue): write the guardrails the agent relied on into `instructions`, and list each other setting the agent used in the migration report.

## Not available on Cartesia

Cartesia agents are voice-only, so these don't carry over. Say so plainly in the migration report:

- Text-only chat (`conversation.text_only`).
- WhatsApp (`whatsapp_accounts`) and SMS.
- File uploads (`conversation.file_input`).

Describe Cartesia as it is today, and don't promise features. A user who wants to know what's coming or to request a feature can check Cartesia's docs at https://docs.cartesia.ai or contact Cartesia support.
