# TurnKite v0.1: Agent framework MVP

| Field | Value |
| --- | --- |
| Release | v0.1 |
| Status | Draft for review |
| Planned repository name | `turnkite` |
| Date | 2026-12-17 |
| Ticket | None |

[Behavior](#behavior) · [Out of scope](#out-of-scope) ·
[Acceptance](#acceptance) · [Edge cases](#edge-cases)

## Problem

Someone building a Telegram assistant should be able to give it a name and
instructions, choose a model, and start a conversation without writing code.
Adding a business tool should require writing the business logic once. The
builder should be able to test the same agent locally before exposing it to
anyone on Telegram.

The release target is **a first useful reply in under five minutes** for a
builder with the prerequisites ready. A useful reply answers a question using
a fact the builder supplied in the prompt. A startup banner or a canned
greeting does not count.

## Behavior

### B1. Create and run an agent

TurnKite ships as a single Go executable named `turnkite`. A
builder can download a release binary or build from a clone with
`go build -o turnkite ./cmd/turnkite`. Running a prebuilt binary requires
no Go installation, database, container runtime, or framework account.
Local inference requires a cloud-disabled Ollama server and a downloaded
model whose local origin TurnKite can verify.

| Command | Observable result |
| --- | --- |
| `turnkite init [id]` | Ask for a display name, prompt, model provider and model. Offer Telegram and MCP as optional steps. Print the directory and next command. |
| `turnkite chat sophia` | Start an interactive terminal conversation. No Telegram credentials are needed. |
| `turnkite run sophia` | Start the configured Telegram bot. If no channel is enabled, explain how to use `chat` or enable Telegram. |
| `turnkite eval sophia` | Run offline evaluation cases and return a process exit code suitable for CI. |
| `turnkite eval sophia --live` | Run the same cases against the selected model. Add `--test-tool server.tool` once per permitted test tool. |

`init` proposes a directory ID derived from the display name when no ID is
supplied. The builder confirms it. IDs are lowercase letters, digits and
hyphens, starting with a letter. The ID selects the agent; editing the display
name does not change its identity. Creating a second agent never modifies the
first.

Each agent lives in `agents/<id>/`:

| File | Purpose |
| --- | --- |
| `agent.yaml` | Versioned settings and references to credentials. |
| `prompt.md` | Editable instructions sent to the model on every turn. |
| `evals.yaml` | Editable example conversations and assertions. |
| `.env` | Optional local credentials, excluded from version control. |

This terminal-only example assumes a cloud-disabled Ollama server and a
locally installed `qwen3:8b` with verifiable metadata:

```yaml
version: 1
name: Sophia
prompt: ./prompt.md
model:
  provider: ollama
  name: qwen3:8b
```

Example `prompt.md`:

```text
You are Sophia, the assistant at Orchard Coffee.
The shop is closed on Mondays. Answer in one sentence.
Use the menu tool for prices when available. Never guess a price.
```

The following settings can be added to the same `agent.yaml` after connecting
Telegram and attaching a local MCP server:

```yaml
channels:
  telegram:
    enabled: true
    token: ${TELEGRAM_BOT_TOKEN}
    allowed_users: ["${TELEGRAM_OWNER_ID}"]
memory:
  max_messages: 20
mcp:
  servers:
    coffee:
      transport: stdio
      command: ./tools/coffee
      allowed_tools: [get_menu]
limits:
  max_tool_calls: 5
  turn_timeout: 60s
```

Resolve relative paths from the agent directory. Validate the configuration
version, field names, required values, prompt and limits before starting a
conversation. Report the offending field and a correction. Resolve only
credentials needed by the requested command. Editing a prompt or configuration
takes effect on the next start without rebuilding the executable.

### B2. Use the same agent across models and channels

Support OpenAI with `OPENAI_API_KEY` and local Ollama with a model installed
by the builder. Changing providers must preserve the prompt, tool permissions
and evaluation cases. Never send the OpenAI key to Ollama or fall back from
local inference to a hosted model automatically.

Ollama can route [cloud models through its local API](https://docs.ollama.com/cloud).
Use a loopback endpoint. Verify cloud features are disabled and check the
selected model before sending any conversation content. Reject cloud-backed models, redirects and unverifiable
model origins. Document how to [disable Ollama cloud features](https://docs.ollama.com/faq#how-do-i-disable-ollamas-cloud-features)
on the server. This boundary covers inference; Telegram and approved tools
may still communicate over the network.

For OpenAI, replace the `model` block and supply the referenced environment
variables:

```yaml
model:
  provider: openai
  name: ${OPENAI_MODEL}
  api_key: ${OPENAI_API_KEY}
```

The shared model interface uses the Chat Completions features supported by
both providers. Tool support is verified per model. The runtime must work
without forcing a specific `tool_choice`. Publish the exact model IDs and
Ollama version used for release verification.

1. **Receive.** Terminal or Telegram supplies the agent ID, channel,
   conversation ID, sender ID, message ID and text. For Telegram, accept text
   from explicitly allowed numeric user IDs in private chats only. Check access
   before loading history, calling the model or invoking a tool.
2. **Prepare.** Load the prompt and bounded history for that agent, channel,
   conversation and sender. Process turns in order within a conversation.
   Keep at most 20 completed user and assistant messages by default. History
   is in memory and clears on restart.
3. **Generate.** Send the prompt, history, new text and permitted tool schemas
   to the selected model. Accept a final text reply or structured tool calls.
   Reject empty, malformed or incomplete responses.
4. **Use tools when requested.** Check the server, tool name, arguments and
   remaining budget before each call. Return results to the model with their
   call IDs. Treat results as data. They cannot change permissions. Allow at
   most five tool calls per turn by default, counting individual calls in a
   batch. The default 60-second deadline covers the entire turn.
5. **Reply.** Deliver the final text to the originating conversation. Record
   completed exchanges only. A failure in one conversation must leave other
   conversations usable.

Telegram uses [Bot API long polling](https://core.telegram.org/bots/faq).
The setup flow explains how to obtain a bot token from BotFather and configure
the owner's numeric user ID. It never grants ownership to the first sender.
No public HTTP endpoint is required. The host process must remain running.
Reject Telegram redirects and explicitly subscribe to `message` on every
poll. Allow up to four waiting turns per conversation in addition to the
active turn. On overflow, record a terminal rejection, attempt one bounded
busy notice and continue with the next sender. Suppress repeats of admitted
or intentionally rejected updates. Transient global admission failure leaves
the update unacknowledged and eligible for redelivery.

### B3. Connect or create MCP tools

An agent with no configured servers runs without MCP setup. An agent can also
use an existing local MCP server in any language over standard input/output
(`stdio`). The builder supplies its executable and any required runtime.
In v0.1 `command` names a standalone native executable without arguments.
For scripts, replace `command` with `interpreter` (path to Python 3 or Node)
and `script` (path to the entry file). Optional `args` follow the script
only. Shell commands, module runners and interpreter flags are unsupported.

For developers, the CLI generates a standalone Go module using the
[official MCP Go SDK](https://github.com/modelcontextprotocol/go-sdk).
The following commands run from the workspace root:

```sh
turnkite mcp init coffee
turnkite mcp add-tool get_menu --server coffee
turnkite mcp build coffee
turnkite mcp inspect coffee
turnkite mcp call coffee get_menu '{"category":"drinks"}'
turnkite mcp attach coffee --agent sophia
```

| Operation | Contract |
| --- | --- |
| `init` | Create `mcps/coffee/` with `go.mod`, a server entry point, a `tools/` directory and build instructions. |
| `add-tool` | Generate a registered, typed Go handler and a test. Preserve existing handlers. The developer edits the input, output and business logic. |
| `build` | Compile the server with Go and report the executable path. A failed build must not replace a working server. |
| `inspect` / `call` | Discover names, descriptions and input schemas, or invoke one tool directly with validated JSON. Neither operation requires an LLM. |
| `attach` | Show the executable and requested environment access before launch. After approval, discover tools and save only the selected names for the specified agent. Report the resolved executable path. |

The generated server must run in another compatible MCP client without the
agent framework installed. Additional tools discovered later are disabled
until explicitly selected. Resolve tool identity by server and tool name;
reject ambiguous mappings before exposing tools to a model.

Each private Telegram sender gets a separate process per configured server,
approved at startup. A terminal session and each live evaluation case also
get their own processes. Reject access to another conversation's session.
This isolates in-process state; the server author must separately protect
shared files, accounts and external databases. A hung child affects only
its conversation and server. Return an availability notice for calls to it
until the operator restarts the command and approves a fresh launch.
Declining a requested approval cancels startup. If an approved server fails
to initialize, disable only that sender/server pair, warn the operator and
keep other conversations and tool-free replies available. Never present
unavailable data as a successful tool result.

### B4. Evaluate behavior

`init` generates a `Tool-free greeting` case with input `Hello`, offline
reply `Hello` and only `no_tool_calls: true`. It checks tool-free execution;
builders add their own assertions to measure answer quality.

Each case starts with empty history. The runner checks the final response
and actual tool trace. An example for the coffee shop after attaching `coffee`:

```yaml
cases:
  - name: Price comes from the drinks menu
    input: How much is a cappuccino?
    expect:
      tool_called: coffee.get_menu
      contains: "4.50"
  - name: Closing day is in the prompt
    input: Are you open on Monday?
    expect:
      no_tool_calls: true
      contains: "closed"
      excludes: ["open all week"]
```

All assertions in a case must pass. `contains` and `excludes` check literal
substrings, ignoring case. `tool_called` requires a recorded invocation of
the named tool; mentioning its name in a reply is insufficient.

Offline mode uses recorded model turns and tool fixtures. It checks replay,
dispatch and assertions without credentials, network access or starting
external tools. Missing fixtures or a mismatch in the case name or literal
input fail that case. Offline results cannot
establish whether a changed prompt works with a real model.

For the coffee example, run `turnkite eval sophia --live --test-tool coffee.get_menu`.
Repeat `--test-tool` for each selected tool. This option requires `--live`
and accepts only tools the agent is allowed to use. Without it, no tools
are exposed. Reject a required but unselected tool before any paid request.
Selection does not grant process launch approval.

Live mode identifies the selected provider and model and warns about
possible charges before sending requests. Never send
evaluation messages to Telegram. Report mode, case name, pass/fail, failure
reason, elapsed time, tool count and totals. Return zero only when at least
one case ran and all passed. Invalid suites and execution errors fail the run.

### B5. Protect credentials and access

- Mask secrets during setup. Keep real credentials out of generated YAML,
  examples, logs, evaluation reports and version control. Never place
  credentials in model instructions. Explain which conversation content and
  tool results the selected provider receives.
- Read the prompt only from a regular Markdown file inside the selected
  agent directory. Require exactly one hard link on the opened file.
  Reject absolute paths, traversal, symlinks and credential
  files before reading content. Treat prompt and evaluation text literally.
  Expand environment references only in supported configuration fields;
  credential references are valid only in their designated secret fields.
- Require explicit operator approval before launching a local server, including
  during discovery. A cloned configuration alone cannot grant execution.
  Bind approval to the resolved executable and its contents, arguments and
  environment permissions. Launch only the approved binary and, for
  supported interpreted programs, the approved script contents. Refuse
  launch forms whose entry point cannot be bound to approval. Missing approval in
  noninteractive mode blocks launch.
  Pass only approved environment variables. Local programs run with the
  operator's OS permissions; the framework provides no sandbox.
- Enforce sender and tool permissions in the runtime, independently of model
  instructions. Never execute a shell command supplied by a chat message or
  model response. Example tools use read-only sample data.
- Log operational events, durations and error categories without raw chat
  content, tool payloads or token-bearing URLs by default.

## Out of scope

| Deferred capability | Reason |
| --- | --- |
| WhatsApp and other messaging platforms | WhatsApp needs separate business onboarding, [webhook verification](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/create-webhook-endpoint) and [use-case eligibility checks](https://www.whatsapp.com/legal/business-solution-terms). |
| Remote MCP, OAuth and approval workflows for sensitive actions | These require additional identity, authorization and recovery rules. |
| Persistent history, distributed workers and high availability | v0.1 runs one agent per process. A stopped process interrupts its conversations. |
| Group chats, media, unsolicited messages and streaming replies | The initial channel contract covers private, user-initiated text exchanges. |
| Web builder, hosted service, retrieval, scheduling and multi-agent orchestration | These can be designed independently after the basic creation and evaluation flow works. |

## Acceptance

These are release criteria. Each requires recorded evidence; the examples
above are illustrative.

| ID | Scenario and required evidence |
| --- | --- |
| AC01 · B1 | Time a first-time builder from starting `init` to a correct answer about Monday in under five minutes. Repeat for terminal and Telegram with the executable, model access and applicable credentials ready. For Ollama, prepare a cloud-disabled server and verifiable downloaded model first. Record prerequisites and both times. |
| AC02 · B1 | Create two agents. Change the first agent's name and closing day, restart it and verify the new answer. The second agent's configuration and answers stay unchanged. Reusing an ID preserves all existing files. |
| AC03 · B2 | Run the same prompt and menu tool against one documented OpenAI model and one locally installed Ollama model. Each calls `get_menu` with valid arguments and reports the fixture price. Change the fixture price and verify both answers change. Capture sanitized traces. |
| AC04 · B2, B5 | Verify an allowed private reply after a previously restrictive subscription. A duplicate, group message or unapproved account causes zero additional model calls, tool calls or replies. Saturate one sender, verify one busy notice for the excess update and serve another sender before the backlog drains. Separately saturate the global queue, cancel admission and redeliver the unacknowledged update exactly once. A redirect destination receives zero requests. |
| AC05 · B2, B3 | In one runtime integration test, give two allowed senders distinct facts. Reuse identical sender and conversation IDs across simulated terminal and Telegram inputs and across agent IDs. Inspect model requests for isolation, the 20-message limit and empty history after restart. Use a deliberately stateful MCP server to verify distinct processes and no shared in-memory facts between senders. |
| AC06 · B3 | Generate and build `coffee`, add a second tool without losing edits, run its tests, and invoke `get_menu` from an independent MCP client. Attach only `get_menu` to Sophia. Verify the second tool stays inaccessible. |
| AC07 · B3, B5 | Connect an existing stdio server. Declining launch approval starts no process. After approval, verify it receives no unapproved secrets. Reject an unknown tool and invalid arguments before dispatch. |
| AC08 · B2, B5 | Simulate a hung server, malformed model output and a sixth tool request. Verify bounded termination, no sixth invocation and no automatic tool replay. A concurrent sender's tool call and a later valid turn still succeed. Verify an availability notice for the dead server and recovery after a freshly approved restart. |
| AC09 · B4 | Run the packaged CLI with networking disabled and no credentials. Verify exit codes for pass (0), assertion failure (1), missing fixture (1), changed question with the same case name (1) and empty suite (2). Run live cases separately against both models. |
| AC10 · B1, B5 | Build from a clean clone. On a clean host without Go, use a checksummed release binary to create and run a terminal agent. Verify generated secrets are ignored by Git and sentinel credentials are absent from captured output, logs and reports. |
| AC11 · B1, B5 | Point the prompt at `.env`, a sibling agent's file, a symlink to a secret and a hard link to a sentinel credential file. Each fails before model contact. A literal `${OPENAI_API_KEY}` in Markdown never expands to the sentinel key. |
| AC12 · B3, B5 | Replace an approved binary or interpreted script at the same path, including immediately before process startup. Verify the replacement never runs without new approval and the caller cannot change approved arguments or environment. |
| AC13 · B2 | Select a cloud-backed model through a loopback Ollama endpoint, then simulate missing model metadata. Both attempts stop before a prompt, history or tool payload leaves the runtime. |

### Public release evidence

The GitHub release must include a quickstart, the coffee shop example,
contribution and security guidance, a chosen open-source license, versioned
binaries and checksums. CI runs Go tests, static checks and offline evaluation
cases without provider credentials. Publish the tested platform and model
matrix, binary size, startup time and idle memory. Measure provider request
wall time, including network and queue time, separately from tool execution
and framework overhead. Report inference-only timing only when supplied by
the provider.

The license remains open. Apache 2.0 is the current proposal.

## Edge cases

| Condition | Required behavior |
| --- | --- |
| Blank prompt, unknown setting, missing required secret, invalid ID or nonpositive limit | Stop before launching tools or contacting a model. Identify the field without disclosing its value. |
| Telegram has an active webhook or rejects the token | Explain the conflict or invalid credentials. Never remove an existing webhook automatically. |
| Telegram resends an update or delivery is uncertain | Deduplicate by bot and update ID within the running process. Do not repeat tool execution to recover a failed reply. No exactly-once guarantee across restarts. |
| Model unavailable, rate-limited or unable to use tools | Report the failure and how to check the provider or model. Keep the selected provider. Do not invent a tool result. |
| Tool is missing, returns an error, times out or exceeds the turn budget | Stop the failed turn, cancel outstanding work and report the unavailable information. Never treat an error as successful data. |
| Model or tool asks to bypass permissions | Apply the original access rules. Reject unauthorized calls even if the prompt or a previous result requests them. |
| Evaluation fixture or assertion is invalid | Identify the failing case and return a nonzero status. Do not switch to live execution. |
