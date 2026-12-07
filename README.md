# OpenRouter for agent tools: hand-write the loop or let the Agent SDK run it? How tool calling actually works, what breaks a multi-step run, and when the extra reasoning is worth paying for

OpenRouter doesn't execute your tools. It standardizes the tool-calling interface across models and providers so one request shape works no matter which model you route to, then hands control back to your code. The model suggests a call; your application runs it and returns the result.

If you'd rather not maintain that loop, `callModel` from `@openrouter/agent` runs it for you: send input, execute whatever tool the model requests, append the result to the conversation, repeat until a stop condition fires or the model stops asking for tools.

This covers the three ways to wire tools into an OpenRouter agent, the request-shape differences between the Responses API and Chat Completions, the mistakes that quietly break hand-written loops, and where the Agent SDK stops being worth it.

> **The short path for most teams:** define each tool with `tool()` and a Zod input schema, hand the array to `callModel`, and cap the run with `stopWhen: [stepCountIs(n), maxCost(x)]`. Before your first real call, confirm two things: your chosen model shows up in the tool-capable filter, and you know what unit your spend cap is expressed in (`maxCost(0.50)` is documented without a currency, so treat the number as unlabelled until you check).
>
> 👉 [Start on OpenRouter and run your first tool call](https://go.treg.to/frvps)

## Three ways to wire tools into an agent, and who owns what

The choice comes down to how much control you want over the request body versus how much loop code you want to own.

| Path | Who executes the tool | Who tracks conversation state | You match call IDs? |
| --- | --- | --- | --- |
| Responses API, hand-written | Your client code | You, across requests | Yes, `call_id` on `function_call_output` |
| Chat Completions, hand-written | Your client code | You, across requests | Yes, `tool_call_id` on `role: "tool"` |
| Agent SDK (`callModel`) | The SDK, via each tool's `execute` | The SDK | No |

Whichever you pick, the underlying contract is the same one described in OpenRouter's tool-calling docs: the model proposes, your side disposes, the result goes back, the model writes the answer.

## The three things hand-written loops get wrong

If you write the loop yourself, these are the failure modes worth checking before you debug anything else.

**1. `tools` has to be in every request, not just the first one.** The docs are explicit: the `tools` parameter must be included in steps 1 and 3 so the router can validate the tool schema on each call. Sending tools once and then posting a bare follow-up is a common slip, and the symptom looks like the model "forgetting" its tools.

**2. Every output item goes back, in order.** After the first response, you append the model's output items to your input array before adding the tool result. That includes reasoning items when the model returns them, not only the `function_call` item. The docs flag this directly with a warning that it's easy to forget. Skip the reasoning items and the model loses the context that justified the call.

**3. The result has to carry the exact ID the model issued.** On the Responses API that's `call_id`; on Chat Completions it's `tool_call_id`. A mismatch, or a result attached to the wrong call when the model requested several in one turn, produces either an error or a silently confused follow-up answer.

If any of that sounds like code you'd rather not own:

👉 [Let `callModel` handle dispatch and state instead](https://go.treg.to/frvps)

## The two REST shapes differ by more than field names

Both APIs do the same job, and both use the same example tool in the docs: a Project Gutenberg book search that hits `https://gutendex.com/books?search=...`. The shapes are not interchangeable.

**Responses API** (`POST /api/v1/responses`) puts the function at the top level of the tool object:

json
{
  "type": "function",
  "name": "search_gutenberg_books",
  "description": "Search for books in the Project Gutenberg library",
  "parameters": { "type": "object", "properties": { "...": {} } }
}


The model answers with an `output` array containing a `function_call` item that carries `call_id`, `name`, and a JSON-encoded `arguments` string. You return the result as a separate item:

json
{ "type": "function_call_output", "call_id": "call_abc123", "output": "[...]" }


**Chat Completions** (`POST /api/v1/chat/completions`) nests the same definition under `function`:

json
{ "type": "function", "function": { "name": "search_gutenberg_books", "parameters": { } } }


The model returns `tool_calls` on an assistant message, and your result goes back as a new message with `role: "tool"` plus `tool_call_id`.

The practical consequence: if you switch endpoints mid-project, your tool definitions, your result-message format, and your ID field all change at once. Pick one and stay there unless you have a reason.

👉 [Check both request shapes in OpenRouter's docs before you ship](https://go.treg.to/frvps)

## What the Agent SDK takes over

`@openrouter/agent` is a layer on top of the TypeScript client SDK. It depends on `@openrouter/sdk` and installs it automatically, and its `OpenRouter` class accepts the same client options. If you also call REST endpoints directly, declare `@openrouter/sdk` in your own dependencies so you pin the version yourself rather than inheriting whatever the agent package pulls in.

`callModel` runs four steps in a loop: send the input, execute any tool calls the model returned, append the results to the conversation, repeat until a stop condition is met or no more tool calls arrive. You define tools with the `tool()` helper, giving each one a name, a description, a Zod schema, and an `execute` function. The SDK handles serialization, validation, and dispatch.

Stop conditions are where the loop gets controllable. The docs show three: `stepCountIs` for a hard cap on turns, `hasToolCall` for "stop once this specific tool has run," and `maxCost` for a spend ceiling. They combine as an array, and the loop ends when any of them trips:

ts
stopWhen: [stepCountIs(10), maxCost(0.50)]


Note the unlabelled `0.50`. Check the docs for the unit before you set a ceiling you're relying on.

Two call signatures appear in the documentation: `openrouter.callModel({ model, input, tools })` in the quick-start example, and `callModel(openRouter, { ... })` in the stop-conditions example. Both are shown as valid; don't assume a single form from one snippet.

Beyond the loop, the SDK tracks messages, tool results, and context across turns, streams tokens within each step, and lets you swap the model, temperature, or tool set between turns based on what happened. That last capability is the one that matters for routing: you can plan a cheap first turn and a stronger second one inside the same agent run.

The boundary is worth stating plainly. If you only need a single request and response with no loop, use the Client SDK. The Agent SDK is for multi-step reasoning where the model calls tools, processes the results, and decides what to do next.

## Interleaved thinking, subagents, and what they cost

Interleaved thinking lets a model reason between tool calls instead of firing them blind. The docs describe the pattern with a research example: search academic papers, read the results, decide the manufacturing data is missing, pull current statistics, then search again for battery-manufacturing studies, and only then write the synthesis. Each step is informed by the last result.

OpenRouter states the trade-off in the feature's own docs: interleaved thinking increases token usage and response latency. Two limits ride along with it. The quality of the reasoning depends on the model's capabilities, and some models are better suited to the approach than others.

Turning it on makes sense when a later tool call depends on interpreting an earlier result, and when a wrong second call is expensive to unwind. Leave it off for single-tool flows, latency-sensitive paths, or anything where the model already gets it right on the first call.

There's also a delegation pattern in the docs: subagents. `tool.agent()` creates a tool whose work is a nested `callModel` session running as a background task, and the server-side `openrouter:subagent` tool dispatches self-contained work to a smaller, faster worker model with a task name and description. The intended use is an orchestrator that decomposes a request and hands the narrow parts to something cheaper, then assembles the answer. If you're routing across providers anyway, this is the layer where routing starts to affect both latency and quality, not just cost.

MCP fits in the same place. The Agent SDK accepts a remote Model Context Protocol server over Streamable HTTP or SSE, and once authenticated, its tools spread straight into `callModel`'s `tools` array. Discovery, invocation, progress events, and cancellation are handled by the SDK.

👉 [Try the loop against your own tools on OpenRouter](https://go.treg.to/frvps)

## Package names and imports that trip people up

The Python package is a port of the TypeScript one, kept in sync automatically, and the naming doesn't line up the way you'd expect.

| Language | Package to install | Notes |
| --- | --- | --- |
| TypeScript | `@openrouter/agent` | Pulls in `@openrouter/sdk` automatically |
| Python | `openrouter-agent-sdk` (PyPI) | Import name is `openrouter_agent` |
| Go | `go-agent` | `github.com/OpenRouterTeam/go-agent` |

The install name and the import name for Python are two different strings. Writing `openrouter-agent-sdk` in an import statement, or `openrouter_agent` in a requirements file, will fail.

## FAQ

**The model never calls my tool. What should I check first?**
Confirm the model actually supports tool calling. OpenRouter's models page has a filter for `supported_parameters=tools`, and that's the authoritative list. After that, look at the tool's description and parameter schema: a vague description or a schema with no field-level descriptions gives the model little to reason about. And confirm `tools` is present on the request you're actually sending, not just the first one in the sequence.

**Do I have to match `tool_call_id` myself?**
On either REST API, yes. On the Agent SDK, no. The SDK validates arguments, runs your `execute` function, and feeds the result back with the correct ID.

**Can I send `tools` only on the first request to save tokens?**
No. The tools parameter must be included on the follow-up request as well, because the router validates the schema on each call.

**When should I leave interleaved thinking off?**
When the task needs one tool call and a formatted answer. The reasoning steps add tokens and latency, and the docs are direct about both costs.

**Can I attach a remote MCP server without writing a client?**
Yes, through the Agent SDK, over Streamable HTTP or SSE.

## Which path to pick

- **You need full control over the request body**, custom headers, streaming semantics, or a language the SDK doesn't cover: write the loop against the Responses API yourself, and get the three rules above right.
- **You're already on Chat Completions** and don't want to migrate: same loop, different field names and result message shape.
- **You want multi-step runs with stop conditions, state tracking, and swappable models between turns**: use `callModel`. That's what it exists for.
- **You want to plug in a remote MCP server**: Agent SDK, spread the tools into `callModel`.
- **You need exactly one model call**: skip the agent layer entirely and use the Client SDK.

Two things to confirm before you write the first line: that your model appears in the tool-capable filter, and what unit your `maxCost` ceiling is expressed in. Everything else is a matter of how much loop you want to own.

👉 [Start on OpenRouter with the Agent SDK and your first tool](https://go.treg.to/frvps)
