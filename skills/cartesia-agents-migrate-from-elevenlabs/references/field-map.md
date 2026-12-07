# ElevenLabs to Cartesia field map

Read the source from an ElevenLabs agent export ([export.md](export.md) says how to get one). Cartesia's `create_agent` and `create_agent_tool` schemas name the Cartesia fields and their ranges. This file covers only what those don't tell you.

Anything not covered here or in the list below has no direct equivalent. Don't guess one: add it to the migration report.

## Carries over unchanged

The system prompt and its `{{variables}}`, test values for dynamic variables, timezone, ASR keywords, speech speed, primary and additional languages, and webhook and client tool definitions, including their parameter schemas, headers, and response assignments.

## Convert these

- **First message:** `""` means the agent waits for the caller; send `initial_message: null`.
- **First-message interruptions:** `disable_first_message_interruptions: true` becomes `initial_message_interruptions: "ignore"`.
- **`-1` means off or no limit in ElevenLabs.** Max tokens `-1` becomes `null`. The silence end-call timer can't be turned off in Cartesia, so `-1` becomes its maximum.
- **Out-of-range values:** clamp them to the range in the Cartesia schema and say so in the report.
- **Model:** match `prompt.llm` against Cartesia's `list_agent_models`. ElevenLabs separates version numbers with dashes (`claude-sonnet-4-6`) and Cartesia with dots (`claude-sonnet-4.6`). If nothing matches, ask the user to pick from the list.
- **Backup models:** `backup_llm_config` `default` becomes fallback `auto`, `disabled` becomes `null`, and `override` becomes `explicit` with at most 3 ids, each matched like the model.
- **Custom LLM:** only when `api_type` is `chat_completions`.

## Easy to get wrong

- **System tools** are under `conversation_config.agent.prompt.built_in_tools`. `play_keypad_touch_tone` is Cartesia's `send_dtmf`. `end_call`, `skip_turn`, `voicemail_detection`, and `transfer_to_number` keep their names. Their settings keep their names too, except `voicemail_message`, which becomes `message`, and each transfer's `transfer_destination`, which becomes `destination`.
- **`soft_timeout_config` is not a silence timer.** It plays a filler line while the LLM is slow. The caller-silence check-in is `turn.turn_timeout`.
- **Header variables:** a header written as `{"variable_name": ...}` becomes `{"type": "dynamic_variable", "name": ...}`.

## Fetch separately

- **Tools:** the ElevenLabs dashboard copy has the agent's tools in full in `prompt.tools`; other exports and workflow nodes list only ids. Read each missing one with ElevenLabs' `GET /v1/convai/tools/{tool_id}`, create it with Cartesia's `create_agent_tool`, and attach the new ids.
- **Knowledge base:** `prompt.knowledge_base` only has locators. Download each document with ElevenLabs' `GET /v1/convai/knowledge-base/{id}/content` and upload it with Cartesia's `create_knowledge_documents`. Locators of type `folder` become Cartesia folders.
- **Credentials:** ElevenLabs exports a secret as `{"secret_id": ...}`, never its value, and the Cartesia MCP can't send credentials. Create the tool or custom LLM without the secret, and list each one in the report so the user can add it in the Cartesia Playground.
