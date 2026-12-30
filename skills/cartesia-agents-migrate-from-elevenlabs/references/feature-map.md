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
- **Knowledge base:** see [Knowledge base](#knowledge-base) below.
- **Pre-call (conversation initiation) webhook:** becomes Cartesia's pre-call webhook. The user creates it in the Cartesia Playground, then attach it with `config.initiation_webhook_id`. The receiver changes to Cartesia's request and response. See the cartesia-agents-webhooks skill.
- **Post-call webhook:** becomes a Cartesia post-call webhook. The user creates it in the Cartesia Playground, then attach it with `config.event_webhook_id`. Its payload and signing differ, so the user's receiver needs changes, and it has no evaluation results or audio. See the cartesia-agents-webhooks skill.
- **Evaluation criteria, data collection, and call analytics:** become agent metrics that ask the same questions of each call. See the cartesia-agents-metrics skill.
- **Phone numbers:** the user links their Twilio account or SIP trunk (Exotel included) in the Cartesia Playground, then each number is imported with `import_phone_number`. Do this only when going live.
- **Batch calls** aren't in the agent export. Recreate upcoming ones against the new agent with `create_call_batch`.

## Needs rework

- **Voice:** ElevenLabs voices don't port. Pick a close Cartesia voice with `list_voices`, or clone one if the user owns the rights to it. Fine voice settings such as stability have no counterpart: use the voice's `emotion`, `speed`, and `volume`, tried in the Playground. If no Cartesia voice matches what the user expects or needs, suggest they contact [Cartesia support](https://help.cartesia.ai) to get specialized support from our voices team.
- **Audio tags:** if the prompt tells the LLM to write ElevenLabs audio tags such as `[laughs]`, tell the user they're ElevenLabs-specific and remove those instructions with their OK. Users who want tags on Cartesia can read Cartesia's [SSML tags](https://docs.cartesia.ai/build-with-cartesia/capability-guides/ssml-tags.md); pass on the docs' caveat that the volume, speed, and emotion tags are in beta. Don't add tags or strip brackets on your own.
- **Pronunciation dictionaries:** download each from ElevenLabs and recreate it with `create_pronunciation_dict`, turning each rule into a Cartesia entry as Cartesia's [custom pronunciations](https://docs.cartesia.ai/build-with-cartesia/capability-guides/custom-pronunciations.md) docs describe. Rules Cartesia's IPA doesn't cover become sounds-like spellings. Set each entry's `case_sensitive` explicitly.
- **Background sound:** ElevenLabs uses presets; Cartesia plays an audio file the user uploads in the Playground. Set the volume by ear.
- **Credentials:** exports carry a reference to each stored secret, never its value, and the Cartesia MCP can't send credentials. Create tools and custom LLMs without them, and list each one so the user can add it in the Cartesia Playground. If a header holds what looks like a key typed in directly, leave it out and have the user add it in the Playground instead.
- **ElevenLabs' default personality:** unless the agent turns it off, ElevenLabs adds personality text the export doesn't include. Tell the user, and if they want to keep how it sounded, have them describe it and add that to `instructions`.
- **Realtime voice mode:** ElevenLabs picks recognition, model, and voice as one bundle. Pick a Cartesia model and voice as usual.

## Same result, different setup

- **Workflows and agent transfers:** follow [workflows.md](workflows.md).
- **Procedures:** see [Procedures](#procedures) below.
- **Per-call overrides:** web calls take `config_overrides` on the WebRTC or WebSocket session. Phone calls have none, so turn the parts that vary into `{{variables}}` filled by a pre-call webhook.
- **A first message or prompt per language:** follow "A starting language per call" in the cartesia-agents-multilingual skill. Otherwise, write one first message that works for every caller.
- **Tool behavior settings** (parallel calls, interruption mode, call sounds, error handling): combine lookups the agent always needs together into one endpoint; use `pre_tool_speech` to tell the caller what's happening and `execution_mode: "async"` to keep talking during a slow tool; have the endpoint return errors the agent can explain, and say in the tool description what to do on failure.
- **Backup model wait time:** Cartesia's fallback takes over on its own, with no wait to set.
- **Maximum call length:** outbound calls and batches take `max_call_duration_minutes`. Inbound calls have no limit to set, and the agent can't tell how long a call has run. Have the instructions wrap up at a set point in the conversation, or for a hard cutoff, add a webhook tool that sends `{{system__conversation_id}}` to the user's endpoint, which reads the call's `start_time` from Cartesia's API and returns the minutes elapsed.
- **MCP servers and code tools:** Cartesia agents call only webhook, client, and system tools. The user builds a self-hosted endpoint that does the same work, with a webhook tool for each action. Secrets move to that endpoint. See the cartesia-agents-endpoints skill.
- **Data sent with a transfer** (SIP headers and the like): Cartesia transfers carry no data, so relay it through the user's endpoints as [workflows.md](workflows.md) describes.
- **The widget:** Cartesia has no client components. The user's server creates a WebRTC or WebSocket session, and the user builds the page around it.
- **Branches and traffic splits:** each branch becomes a version, and Cartesia's traffic allocations split new calls between versions. There's no Playground page for them; set them up with the traffic allocation tools, as "A/B test versions" in the cartesia-agents-testing skill describes.
- **Platform settings** (guardrails, retention, auth, concurrency, hold queue): write the guardrails the agent relied on into `instructions`, and tell the user about the other settings it used.

## Knowledge base

Plan this in the mapping step, before you ask the user how to get the documents. Follow the cartesia-agents-knowledge-base skill for the details.

**Upload the original files.** Create one top-level folder for the agent with `create_knowledge_folder`, named by use case like the agent. Ask the user where the original files are on their computer: files they downloaded from ElevenLabs, or the sources they keep. Upload them into the folder with `create_file_upload` and `create_knowledge_documents`. If you can't run commands or have no network access, ask the user to upload them on the Playground's [knowledge base](https://play.cartesia.ai/knowledge-base) page, then find the documents with `list_knowledge_documents` and move any that landed outside the folder with `update_knowledge_document`. Either way, compare each document's size with its ElevenLabs original.

**Upload through the conversation only for small text.** If the user would rather not upload, and a document is short plain text, you can pass its ElevenLabs text as `content` to `create_knowledge_documents`. Ask first, since the text passes through you and can drop or change words. Then read each document back with `get_knowledge_document` and check it matches the ElevenLabs text exactly, and fix any difference before attaching it. Don't do this for PDFs, Word files, or long documents.

**Decide what goes in the instructions.** ElevenLabs can put a document's full text in the prompt on every call. Cartesia searches the knowledge base and gives the agent only the passages that match what the caller just said. Tell the user which of their documents ElevenLabs was putting in the prompt, and the tradeoff:

- **In `instructions`,** a fact is there on every turn, so the agent can't miss it, but every fact added makes the prompt longer, and a long prompt makes the agent follow its rules less reliably.
- **In the knowledge base,** the prompt stays short, but the agent sees a fact only when search returns it, so it can miss one the caller asked about in other words.

There's no tested size at which a prompt gets too long, so recommend the safe split: core facts the agent needs on most calls, such as hours, the callback number, and the main policies, go in `instructions`, and everything else goes in the knowledge base. Test both kinds on a call.

## Procedures

An ElevenLabs procedure is a set of steps the agent loads when its trigger comes up in the call. Cartesia has no procedures, so each becomes part of the agent's `instructions`.

**Get the steps.** The export usually has only each procedure's id and trigger. Fetch each procedure's steps through the connector or CLI before planning, since the prompt may depend on them.

**Place them by how the prompt is carried over:**

- **Prompt kept as written:** add each procedure after the prompt as its own section, headed by its trigger, such as "When the caller asks to speak to a banker". Keep its steps word for word.
- **Prompt rewritten:** each procedure becomes a goal in Objectives that starts with its trigger, as the cartesia-agents-prompting skill describes.

Either way, replace ElevenLabs' references to tools and other procedures, such as `[tool id=...]`, with plain names: the tool's Cartesia name, or the trigger of the procedure it points to.

**Tell the user what stops being guaranteed:**

- **The steps are always in the prompt.** ElevenLabs only gave the agent a procedure's steps once its trigger matched. On Cartesia the agent reads every procedure on every turn, so many long procedures make the prompt long, and the agent can apply a step outside its trigger.
- **Tools aren't scoped.** A tool a procedure used is available for the whole call. Say in the instructions when each one applies.
- **Order is an instruction.** If a step must come before another, such as verifying the caller before reading their balance, have the endpoint enforce it too: the balance endpoint refuses without a verified caller. Tell the user, since a prompt can't guarantee it.

## Not available on Cartesia

Cartesia agents are voice-only, so these don't carry over. Say so plainly:

- Text-only chat.
- WhatsApp and SMS.
- File uploads.
