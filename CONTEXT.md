# Free Web LLM CLI

A Node.js CLI tool that lets users have multi-turn conversations with a browser-based LLM (e.g., Bing Copilot) from the terminal, using exported browser cookies instead of an API key.

## Language

**Conversation**:
A sequence of user prompts and LLM responses on a single topic. Stored in a persistent history file. A new conversation begins by pointing `--history` at a new file.
_Avoid_: Session, thread, chat

**Provider**:
A backend LLM service the CLI connects to (e.g., Bing Copilot). Selected via `--provider` flag; defaults to `bing`. Each provider implements a minimal interface: receive a pre-assembled messages array and stream back response tokens. The CLI core handles context assembly; providers handle transport and auth only.
_Avoid_: Model, backend, service

**Prompt**:
The user-entered query at a single turn, provided as an inline CLI argument: `llm explain kubernetes`. The `-f <file>` flag is a secondary option for long or scripted prompts only.
_Avoid_: Message, input, query, file

**Context**:
The full payload sent to the LLM each turn: a system prompt followed by the accumulated sequence of prompts and LLM responses. Starts as system prompt + first prompt; grows as the conversation continues.
_Avoid_: History (when referring to what's sent to the LLM)

**System Prompt**:
A static instruction prepended to every context before any user prompts or LLM responses. Configurable via `--system` flag pointing to a text file; defaults to a built-in minimal prompt.
_Avoid_: Instructions, preamble

**History File**:
The persistent on-disk file that stores all turns as a JSON array of `{"role": "USER"|"LLM", "content": "..."}` objects. Read at the start of each invocation to reconstruct context; appended to after each response. Serialized to readable text at injection time — the LLM never sees raw JSON. This is the conversation's durable memory across invocations.
_Avoid_: Conversation file, log

**Turn**:
A single exchange: one user prompt followed by one LLM response. Each turn appends two entries to the history file.
_Avoid_: Message pair, round

## Relationships

- A **Conversation** is made up of one or more **Turns**
- Each **Turn** contributes two entries to the **History File** (`USER` then `LLM`) written atomically on success — nothing is written if the turn fails
- The **Context** sent each turn = **System Prompt** + most recent N **History File** entries serialized as readable text + the new **Prompt** (N defaults to 10; user is warned when older turns are dropped)

## Example dialogue

> **Dev:** "When a user runs `llm explain kubernetes` for the second time in a directory, what gets sent to Bing?"
> **Domain expert:** "The CLI reads the **History File**, takes the last 10 **Turns**, serializes them as `USER: ...\nLLM: ...` text, prepends the **System Prompt**, appends the new **Prompt**, and sends the whole thing as the **Context** to the Bing provider. Bing sees a fresh conversation — it has no memory of the previous invocation."

> **Dev:** "So the **History File** is the source of truth for multi-turn memory?"
> **Domain expert:** "Exactly. The provider is stateless. The **History File** is everything."

## CLI reference

```
llm <prompt>
  -f, --file <path>       prompt from file (for long/scripted prompts)
      --history <path>    history file (default: ./conversation.json)
  -c, --cookies <path>    cookie file (default: ~/.config/llm-cookies.json)
      --system <path>     system prompt file
      --provider <name>   provider (default: bing)
      --max-turns <N>     turns injected into context (default: 10)
      --debug             verbose debug output
  -h, --help              show help

Env vars: LLM_COOKIES, LLM_HISTORY, LLM_DEBUG
```

## Flagged ambiguities

- "prompt" was used to mean both the input file content and the full LLM payload — resolved: **Prompt** is the user's query at one turn; **Context** is the full payload sent to the provider.
- "history" was used to mean both what's stored on disk and what's sent to the LLM — resolved: **History File** is the on-disk store; **Context** is what's assembled and sent.
