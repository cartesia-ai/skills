<p align="center">
  <img src="assets/skills_banner.jpg" alt="Cartesia Agent Skills" width="100%">
</p>

# Cartesia Agent Skills

[![Install via skills.sh](https://img.shields.io/badge/skills.sh-install-green)](https://skills.sh/cartesia-ai/skills)

Use **[Cartesia Managed Agents](https://docs.cartesia.ai/agents/introduction)** to build a voice agent that answers phone or web calls. Cartesia runs the conversation, including speech recognition, turn-taking, interruptions and speech synthesis. You define the instructions, choose a language model and connect tools.

If your app already runs the conversation and needs speech recognition or a voice, use [cartesia-api](./skills/cartesia-api) with [Ink or Sonic](https://docs.cartesia.ai). The [Python](https://github.com/cartesia-ai/cartesia-python) and [JavaScript](https://github.com/cartesia-ai/cartesia-js) SDKs also support creating a [hosted agent](https://docs.cartesia.ai/api-reference/agents/create).

## Try a phone agent in your browser

[Create an account and open the agent builder](https://play.cartesia.ai/sign-up?redirect_url=https%3A%2F%2Fplay.cartesia.ai%2Fagents%2Fnew) or [open the builder](https://play.cartesia.ai/agents/new) if you're signed in. Choose **Start from scratch**. Use this example for a fictional bike shop.

**Introduction**

> Hi, I'm the bike shop's AI assistant. How can I help?

**System prompt**

> We're open Monday through Saturday from 9 a.m. to 5 p.m. We're closed on Sundays. Answer questions about hours. For repairs, ask the caller to speak to a mechanic during opening hours. Never book a repair.

Click **Preview** and ask "When do you close on Saturday?" Expect 5 p.m. Then say "Book me a repair at four." The agent should refer you to a mechanic. If it promises a booking, revise the instructions and try again.

For a phone test, [publish the agent](https://docs.cartesia.ai/agents/introduction), assign a [dedicated test number](https://docs.cartesia.ai/line/integrations/telephony/phone-numbers) and call it. Check the [transcript](https://docs.cartesia.ai/agents/transcripts-and-recordings) for both answers. Assigning a number routes calls to the agent immediately.

## Install

### Any agent (skills.sh)

```bash
npx skills add cartesia-ai/skills
```

Select **cartesia-agents** and **cartesia-agents-testing** to build and test a hosted agent. Select **cartesia-api** for the speech APIs. If your client only installs skills, [connect the Cartesia MCP server](https://docs.cartesia.ai/tools/ai/mcp) separately and sign in.

To try the same task in your coding assistant, ask it to do the following.

> Create a Cartesia Managed Agent for a bike shop open Monday through Saturday, 9 a.m. to 5 p.m. It answers hours questions and refers repairs to a mechanic. It cannot take bookings. Give me the Playground link and two things to test in my browser. Leave phone numbers unassigned.

### Claude Code (plugin)

Inside Claude Code, add this repo as a marketplace:

```text
/plugin marketplace add cartesia-ai/skills
```

Then, install the **cartesia-skills** plugin:

```text
/plugin install cartesia-skills@cartesia
```

The plugin vends all skills in this repo.

### Cursor (plugin)

In Cursor chat:

```text
/add-plugin cartesia
```

Or install from the [Cursor Marketplace](https://cursor.com/marketplace) (after listing). The plugin registers hosted MCP at `https://mcp.cartesia.ai/mcp` (sign in via the Playground) and loads the skills and rule in this repo.

Local test before the marketplace listing. Cursor skips symlinks to folders outside `~/.cursor/plugins/local`, so copy the repo:

```bash
rsync -a --exclude .git /path/to/skills/ ~/.cursor/plugins/local/cartesia/
```

Uninstall the marketplace plugin while you test, since Cursor loads both copies. Then reload the Cursor window. Pasting `https://cartesia.ai` shows **Add Cartesia** / **Try in Chat** only after Cursor lists the plugin and maps Cartesia domains.

### Antigravity (plugin)

```bash
agy plugin install https://github.com/cartesia-ai/skills
```

The plugin registers hosted MCP at `https://mcp.cartesia.ai/mcp` (sign in via the Playground) and loads the skills in this repo.

### Updating the Claude Code plugin

Update the `cartesia` marketplace:

```text
/plugin marketplace update cartesia
```

Then update the plugin:

```text
/plugin update cartesia-skills
```

Reload plugins:

```text
/reload-plugins
```

## Available skills

| Skill | Path | Use when |
|-------|------|----------|
| **cartesia-api** | [`skills/cartesia-api`](./skills/cartesia-api) | **Application code**: REST/WebSocket, Sonic TTS, Ink STT, voices, SDKs, optional MCP. |
| **cartesia-agents** | [`skills/cartesia-agents`](./skills/cartesia-agents) | **Managed Agents** through the Cartesia MCP: build an agent, add its features, and go live. |
| **cartesia-agents-testing** | [`skills/cartesia-agents-testing`](./skills/cartesia-agents-testing) | Testing each change on a dev agent, reviewing calls, promoting changes, and A/B testing versions. |
| **cartesia-agents-intake** | [`skills/cartesia-agents-intake`](./skills/cartesia-agents-intake) | Settling what a voice agent should achieve and how to judge it, for a new agent or one brought over from another platform. |
| **cartesia-agents-prompting** | [`skills/cartesia-agents-prompting`](./skills/cartesia-agents-prompting) | Writing and revising a voice agent's instructions. |
| **cartesia-agents-tools** | [`skills/cartesia-agents-tools`](./skills/cartesia-agents-tools) | Adding, changing, and debugging an agent's system, webhook, and client tools. |
| **cartesia-agents-knowledge-base** | [`skills/cartesia-agents-knowledge-base`](./skills/cartesia-agents-knowledge-base) | Adding, organizing, editing, and testing an agent's knowledge base. |
| **cartesia-agents-multilingual** | [`skills/cartesia-agents-multilingual`](./skills/cartesia-agents-multilingual) | Setting up the languages an agent speaks, a voice for each, and how callers switch. |
| **cartesia-agents-migrate-from-elevenlabs** | [`skills/cartesia-agents-migrate-from-elevenlabs`](./skills/cartesia-agents-migrate-from-elevenlabs) | Moving an ElevenLabs agent to a Managed Agent, with a report of what changed. |
| **cartesia-agents-metrics** | [`skills/cartesia-agents-metrics`](./skills/cartesia-agents-metrics) | Measuring an agent across many calls with evaluation metrics. |
| **cartesia-agents-endpoints** | [`skills/cartesia-agents-endpoints`](./skills/cartesia-agents-endpoints) | Building the endpoints behind an agent's webhook tools, and test endpoints it can reach. |
| **cartesia-agents-webhooks** | [`skills/cartesia-agents-webhooks`](./skills/cartesia-agents-webhooks) | Setting up, building, and debugging an agent's pre-call and post-call webhooks. |

## Where to look (for LLMs and humans)

| Surface | Role |
|---------|------|
| **This repo** | Curated `SKILL.md` copy and cross-links (docs + OpenAPI stay the contract). |
| **[docs.cartesia.ai](https://docs.cartesia.ai)** | Full API reference, guides, OpenAPI/AsyncAPI. |
| **[llms.txt](https://docs.cartesia.ai/llms.txt)** / **[llms-full.txt](https://docs.cartesia.ai/llms-full.txt)** | Machine-readable doc indexes for RAG and fetches. |
| **SDKs** | [Python](https://github.com/cartesia-ai/cartesia-python), [JS/TS](https://github.com/cartesia-ai/cartesia-js) for production integrations. |
| **[MCP](https://docs.cartesia.ai/tools/ai/mcp.md)** | Optional IDE tooling; not a substitute for SDKs in apps. |
| **[Managed Agents](https://docs.cartesia.ai/agents/introduction)** | Hosted voice agents, telephony, and tools. |

## Repository layout

```text
.antigravity-plugin/plugin.json  # Antigravity plugin (name: cartesia)
.cursor-plugin/plugin.json   # Cursor Marketplace plugin (name: cartesia)
.claude-plugin/
  marketplace.json           # Claude Code marketplace ("cartesia")
  plugin.json                # cartesia-skills plugin
.codex-plugin/plugin.json    # Codex and OpenAI Plugins Directory plugin (name: cartesia)
.mcp.json                    # hosted MCP for Claude Code and Codex
mcp_config.json              # hosted MCP for Cursor and Antigravity
rules/cartesia.md
skills/
  cartesia-api/              # HTTP/WebSocket, SDKs, optional MCP
  cartesia-agents/           # Managed Agents through the Cartesia MCP
  cartesia-agents-testing/   # dev agent, test calls, promoting, A/B tests
  cartesia-agents-intake/    # questions to answer before building
  cartesia-agents-prompting/ # agent instructions
  cartesia-agents-tools/     # system, webhook, and client tools
  cartesia-agents-knowledge-base/ # knowledge base documents and folders
  cartesia-agents-multilingual/   # languages, voices per language, switching
  cartesia-agents-migrate-from-elevenlabs/ # ElevenLabs agents to Managed Agents
  cartesia-agents-metrics/   # evaluation metrics and results
  cartesia-agents-endpoints/ # endpoints behind webhook tools, and test endpoints
  cartesia-agents-webhooks/  # pre-call and post-call webhooks
```

Each skill folder has a `SKILL.md` (whose YAML **`name`** matches the folder) and optional `references/`.
