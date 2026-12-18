---
name: cartesia-agents-intake
description: The questions a Cartesia voice agent needs answered before it's built, and how to work through them with the user. Use when the user wants a new voice agent, phone agent, or receptionist but has only a rough idea ("I want an agent that books appointments"), is brainstorming what an agent could do, or is bringing an existing agent over from another platform and isn't clear on its goals or how to judge a good call. For an ElevenLabs agent, use it alongside the cartesia-agents-migrate-from-elevenlabs skill. Once the answers are agreed, build the agent with the cartesia-agents skill.
---

# Voice agent intake

Most weak voice agents come from a vague goal, not a weak prompt. Before building, the user should be able to say what the agent is for, how a good call goes, and how they'll know it works. The questions below cover what a Cartesia agent needs. Use them as a checklist and a place to start brainstorming, not as a form.

## When to use it

What decides it is how clear the user is on the agent's goals, not whether an agent already exists. Someone with nothing built may already know exactly what they want; someone with a working agent elsewhere may not.

- **A new agent from a rough idea.** Work through the questions with the user.
- **An agent from another platform.** Ask for what the user has: the prompt, a config export, call flow diagrams, scripts, the tools it calls and what they do, knowledge files, and transcripts of a few real calls. Answer what you can from those, then ask only about the gaps: things the old agent did that aren't written down, and features that work differently on Cartesia (the cartesia-agents skill lists what an agent can use). Real call transcripts also make good test calls. For an ElevenLabs agent, the cartesia-agents-migrate-from-elevenlabs skill handles the move; use these questions alongside it to settle goals and success checks.
- **A builder who already has the answers.** Skip what they've covered. Confirm the objective and success checks, and ask only about what the build still needs.

## How to run it

- Ask two or three questions at a time, not a form. Start with purpose and callers; the rest often follows.
- Propose answers instead of asking open questions when you can make a sensible guess: "Most shops transfer billing questions to the front desk. Should this one?"
- Use what the user already gave you, including documents, a website, or an existing agent. Don't ask for it again.
- Stop once each area below has an answer or an agreed default. Note anything still unknown with the default you'll build with, rather than blocking on it.

## What to find out

**Purpose**
- Who does the agent speak for, and who calls it (or whom does it call)?
- What does a successful call achieve? Name the one outcome that matters most.
- Inbound, outbound, or both? Phone, web, or inside the user's app?
- For outbound calls, what the agent says if it reaches voicemail, and whether that changes per person.

**Conversation flow**
- How a good call goes, step by step: who speaks first, the order of the main tasks, and how it ends.
- The main tasks, and what each needs before the agent can finish it.
- When it ends the call.

**Scope**
- What the agent must not do or discuss, and what it says when asked.
- When it hands off to a person, how (transfer to which number), and what happens out of hours.

**Information**
- What it must collect from the caller, and in what form (name spelled out, date of birth, order number).
- What it must know: short fixed facts, or longer material such as FAQs and policies.
- What changes per caller and is known before the call starts (name, account, appointment time).

**Systems**
- What it must look up or change during the call, and which system holds it.
- Whether the user's system needs to hear about calls as they happen.

**Voice and manner**
- Persona, tone, and the impression the business wants to leave.
- Language and accent, and whether callers may switch language.

**Constraints**
- Legal or compliance needs: recording notices, disclaimers, identity checks, data the agent must not repeat back. For a notice or question that must be read exactly, get the approved wording and when in the call it's read.
- Call volume and hours, if the user knows them.

**Success**
- Three to five checks that a reviewer could answer yes or no about any call, such as "Did the agent confirm the appointment time before ending?"
- The calls that would worry the user most.

## Agree, then build

Before building, play back in a few lines the objective, the conversation flow, and the success checks, plus any defaults you're using for open questions, and ask whether that's the agent they want.

Then put the answers into the agent. The agent's configuration on Cartesia is the record of what it does, so don't keep a second document that describes the same thing; the two drift apart.

| Answer | Where it goes |
|---|---|
| Purpose, flow, scope, voice and manner, constraints | `config.instructions` and `config.initial_message` (cartesia-agents-prompting) |
| Handoffs and ending the call | System tools, and when to use them in the instructions |
| Wording that must be read exactly | The `say_verbatim` system tool (cartesia-agents-tools) |
| Short fixed facts | The instructions |
| Longer material | The knowledge base (cartesia-agents-knowledge-base) |
| Per-caller values | `{{variables}}` in the instructions, or in the voicemail message |
| Systems to look up or change | Webhook or client tools (cartesia-agents-tools); an event webhook to hear about calls |
| Voice and language | The agent's voice and model |
| Success checks and worrying calls | Test calls, and evaluation metrics (cartesia-agents-metrics) |

If the user wants a write-up, for a customer or their team, write one in the format they ask for, and tell them the agent's configuration is what runs: they'll need to keep the write-up in step with it.

## Next

Build the agent with the cartesia-agents skill, writing its instructions with the cartesia-agents-prompting skill. Use the success checks and worrying calls as its first test calls, and turn the checks into metrics once it takes real calls.
