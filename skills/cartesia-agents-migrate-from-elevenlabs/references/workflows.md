# Flattening ElevenLabs workflows

A Cartesia agent has one prompt, so an ElevenLabs `workflow` becomes one agent whose instructions cover every stage. Flatten every workflow. If one agent can't hold the stages, split it into agents that transfer calls, and only if neither works, serve each stage's prompt from an endpoint. ElevenLabs subagent nodes already share the full conversation history, so one agent keeps the same context; what changes is that the graph's guarantees become instructions, tools, or endpoints.

## Before writing the prompt

1. Read `workflow.nodes` and `workflow.edges`, and list every path from the start node to an end node.
2. Sort each variable the workflow sets or reads:
   - **Only picks a branch:** needs nothing. The transfer or goal the agent picks encodes it.
   - **Used within one agent:** stays a `{{variable}}` in that agent's prompt.
   - **Needed by another agent after a split:** relay it or ask for it again. See [Carry context across a transfer](#carry-context-across-a-transfer).
3. Stop and ask the user about anything the export can't settle:
   - an `expression` condition, which needs an endpoint they own
   - a value the business can't afford to have missing
   - two stages that would hand the call back and forth
   - a missing phone number, endpoint, or credential
4. Show the user a stage outline: each stage, what moves the call into and out of it, and the tools and documents it uses. Write the prompt only after they agree, because the outline is where their knowledge of the agent matters most.

## Node by node

| ElevenLabs | Flattened |
| --- | --- |
| Base prompt | Identity, Speaking Rules, Guardrails, and Context, written as the cartesia-agents-prompting skill describes. |
| Subagent node (`override_agent`) | Its extra prompt becomes a goal in Objectives. Its extra tools and knowledge base documents join the agent's. |
| Edge with an `llm` condition | A sentence in Objectives: what must be true before the agent moves on. Write a backward condition as its own sentence. |
| Edge with an `expression` condition | A webhook tool that makes the decision. See [Move logic to an endpoint](#move-logic-to-an-endpoint). |
| `say` | A literal message becomes a line the agent says in those words; a prompt becomes an instruction for that point in the call. |
| `tool` | "When you reach this point, call X. If it fails, do Y." A chain of tool nodes becomes one endpoint. |
| `update_state` | Values from a tool response become `assignments` on that tool. Values the LLM extracted need nothing within one agent: it remembers them from the conversation. |
| `phone_number` | A destination in `transfer_to_number`, whose condition is the condition on the edge into the node. All of them go in one `transfer_to_number`, with up to 16 destinations. |
| `end` | Enable `end_call`, and say in Objectives when the call is done. |
| Procedure | See [Procedures](feature-map.md#procedures) in the feature map. |
| `standalone_agent` | A transfer to another Cartesia agent. See [Split into several agents](#split-into-several-agents). |

## Write stages as goals, not a script

Objectives hold goals and preconditions, not numbered steps. Keep an order only where the graph enforces one, such as verifying the caller before looking up their account, and say why it matters. Everywhere else, let the agent follow the caller.

## What the graph guaranteed

- **Tool scoping.** Every tool is available for the whole call. Say in Objectives when each one applies. A tool that changes something irreversible, such as a refund or a cancellation, needs its own checks at the endpoint; tell the user, since a prompt can't enforce it.
- **Per-node voice or model.** One agent has one voice and one model. Use the base agent's, and tell the user which stages used another.
- **End outcomes.** `end` nodes marked success or failure become an agent metric that scores the same outcome, if the user tracks it. See the cartesia-agents-metrics skill.

## Move logic to an endpoint

Suggest an endpoint when the graph makes a decision the LLM shouldn't make from instructions alone: an `expression` condition, a chain of `tool` nodes, or a branch on eligibility, pricing, or routing. The agent collects the facts, calls one webhook tool, and follows its answer. Capture values the business relies on from that tool's response with `assignments`, not from what the LLM heard. The user builds the endpoint, with the cartesia-agents-endpoints skill; the cartesia-agents-tools skill defines the tool.

## Split into several agents

Merge first. Split only where both hold:

- **A different job.** The stages after the split need different tools or knowledge, such as sales and support behind one router node.
- **One way.** The call never comes back. A pair of stages that would hand the call back and forth stays in one agent.

Each job becomes its own agent on its own number, and the router stage becomes a `transfer_to_number` to that number. A transfer is a new call: the receiving agent starts without the conversation so far, and only with its own prompt. The transferring agent tells the caller what happens next.

## Carry context across a transfer

Everything the receiving agent needs from before the transfer is either relayed through the user's own system or asked for again:

1. Before transferring, the first agent calls a webhook tool that saves what it learned to the user's system.
2. The receiving agent reads it back: in a pre-call webhook keyed by `{{system__caller_id}}`, or with a lookup tool keyed by something the caller gives, such as an order or account number.
3. The receiving agent's initial message works whether or not the lookup returned anything. If it returned nothing, the agent asks again.

The user builds both endpoints, with the cartesia-agents-endpoints skill. A key the caller gives works even if the caller ID changes on the transfer; test a transfer before relying on the caller ID.

## Last resort: serve each stage's prompt from an endpoint

Suggest this only after a single flattened prompt and a split into agents have both been ruled out, such as when the stages' instructions are too long or conflicting to hold at once and the call moves back and forth between them. The agent stays one agent, and its stage instructions change during the call:

1. Keep identity, speaking rules, and guardrails in `instructions`, and put `{{stage_instructions}}` where the current stage's goals go.
2. Add a webhook tool, such as `go_to_stage`, whose parameter is the stage to move to, as an enum of stage names. The user's endpoint returns that stage's instructions, and an assignment saves them to `stage_instructions`. Once the tool returns, the new text replaces the old in the instructions for the rest of the call.
3. Pass the first stage's text in before the call, through a pre-call webhook or the call's dynamic variables, so `{{stage_instructions}}` has a value from the first turn; a reference with no value reaches the model as the literal text `{{stage_instructions}}`. Keep each stage's text short, since a call's variables share a size limit. Set it in `dynamic_variable_placeholders` for Playground tests.
4. Have the endpoint refuse a move the workflow's edges didn't allow, so the graph's rules still hold.

The user builds the endpoint and keeps each stage's prompt there; see the cartesia-agents-endpoints skill. Test a stage change on a call before relying on it.

## Test every path

Turn each path from step 1 into a test scenario for a Cartesia Playground call: what the caller says to take that branch, and what the agent should do there. Tell the user each path and its result.

## Before handing over

- Stages are merged as far as they go, and no two agents hand a call back and forth.
- Every edge became a goal, a transfer, or a tool.
- Every variable a receiving agent needs is relayed or asked for again.
- Each tool is attached to the agent that uses it.
- Every path was tested.
