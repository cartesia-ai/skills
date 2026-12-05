# Flattening ElevenLabs workflows

A Cartesia agent has one prompt, so an ElevenLabs `workflow` becomes one agent whose instructions cover every stage. Flatten every workflow. ElevenLabs subagent nodes already share the full conversation history, so one agent keeps the same context; what changes is that the graph's guarantees become instructions, tools, or endpoints.

## Before writing the prompt

1. Read `workflow.nodes` and `workflow.edges`, and list every path from the start node to an end node.
2. Show the user a stage outline: each stage, what moves the call into and out of it, and the tools and documents it uses. Write the prompt only after they agree, because the outline is where their knowledge of the agent matters most.

## Node by node

| ElevenLabs | Flattened |
| --- | --- |
| Base prompt (`conversation_config.agent.prompt.prompt`) | Identity, Speaking Rules, Guardrails, and Context, written as the cartesia-agents-prompting skill describes. |
| `override_agent` | Its `additional_prompt` becomes a goal in Objectives. Its `additional_tool_ids` and `additional_knowledge_base` join the agent's tools and knowledge base. |
| Edge with an `llm` condition | A sentence in Objectives: what must be true before the agent moves on. Write a backward condition as its own sentence. |
| Edge with an `expression` condition | A webhook tool that makes the decision. See [Move logic to an endpoint](#move-logic-to-an-endpoint). |
| `say` | A literal message becomes a line the agent says in those words; a prompt becomes an instruction for that point in the call. |
| `tool` | "When you reach this point, call X. If it fails, do Y." A chain of tool nodes becomes one endpoint. |
| `update_state` | Values from a tool response become `assignments` on that tool. Values the LLM extracted need nothing: the agent remembers them from the conversation. |
| `phone_number` | A `transfer_to_number` entry whose condition is the condition on the edge into the node. |
| `end` | `end_call`, used when the condition on the edge into the node holds. |
| Procedure | A goal in Objectives that starts with its trigger. |
| `standalone_agent` | A transfer to another Cartesia agent. See [Split into several agents](#split-into-several-agents). |

## Write stages as goals, not a script

Objectives hold goals and preconditions, not numbered steps. Keep an order only where the graph enforces one, such as verifying the caller before looking up their account, and say why it matters. Everywhere else, let the agent follow the caller.

## What the graph guaranteed

- **Tool scoping.** Every tool is available for the whole call. Say in Objectives when each one applies. A tool that changes something irreversible, such as a refund or a cancellation, needs its own checks at the endpoint; tell the user, since a prompt can't enforce it.
- **Per-node voice or model.** One agent has one voice and one model. Use the base agent's, and list the stages that used another in the migration report.
- **End outcomes.** `end` nodes marked success or failure become an agent metric that scores the same outcome, if the user tracks it.

## Move logic to an endpoint

Suggest an endpoint when the graph makes a decision the LLM shouldn't make from instructions alone: an `expression` condition, a chain of `tool` nodes, or a branch on eligibility, pricing, or routing. The agent collects the facts, calls one webhook tool, and follows its answer. The user builds the endpoint; the cartesia-agents-tools skill defines the tool.

## Split into several agents

Split when the flattened agent would do several separate jobs that share little context, such as sales and support behind one router node. Each job becomes its own agent on its own number, and the router stage becomes a `transfer_to_number` to that number. The receiving agent starts without the conversation so far, so the transferring agent tells the caller what happens next, and the receiving agent asks again for what it needs.

Don't split stages of one job: the caller would repeat themselves at every handoff. Flatten them, and move heavy decisions to an endpoint.

## Test every path

Turn each path from step 1 into a test conversation in the Playground: what the caller says to take that branch, and what the agent should do there. List each path and its result in the migration report.
