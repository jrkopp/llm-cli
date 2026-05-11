# PRD: Free Web LLM CLI (v1)

## Problem Statement

Developers and power users want to have multi-turn conversations with a capable cloud LLM directly from the terminal — without paying for an API key, without opening a browser, and without losing conversation context between sessions. Existing web interfaces require a browser. Existing CLI tools either require a paid API key or are abandoned projects that no longer work with current Bing endpoints. There is no well-structured, maintainable Node.js CLI that wraps Bing Copilot's WebSocket interface, persists conversation history locally, and is designed to support additional providers in the future.

## Solution

A Node.js CLI command (`llm`) that connects to Bing Copilot via its reverse-engineered WebSocket endpoint using browser-exported cookies. The user types their prompt directly on the command line. The response streams to the terminal in real time. Every turn — the user's prompt and the LLM's response — is appended to a local JSON history file. On the next invocation, the history file is read, serialized into readable text, and injected as context into a fresh provider conversation, giving the LLM memory of prior turns without requiring provider-side state management. The tool is provider-agnostic by design: a minimal provider interface means Gemini, HuggingFace, or any other service can be added later without touching core logic.

## User Stories

1. As a developer, I want to type `llm explain kubernetes` in my terminal and receive a streamed response, so that I can get LLM answers without leaving the command line.
2. As a developer, I want my previous prompts and responses to be remembered across invocations, so that I can have a coherent multi-turn conversation without repeating context.
3. As a developer, I want conversation history stored in a local JSON file, so that I own my data and can inspect or edit it at any time.
4. As a developer, I want to start a new conversation on a different topic without losing my previous one, so that I can maintain separate histories for separate topics.
5. As a developer, I want to use `--history ./infra-chat.json` to point to a specific history file, so that I can maintain multiple parallel conversations.
6. As a developer, I want to provide a long or multi-line prompt via `-f prompt.txt`, so that I can send complex inputs without trying to escape them on the command line.
7. As a developer, I want to provide a JSON prompt file with a `"prompt"` field, so that I can integrate the CLI into scripted workflows.
8. As a developer, I want the LLM response to stream to my terminal token by token, so that I see progress immediately rather than waiting for the full response.
9. As a developer, I want to authenticate using cookies exported from my browser, so that I don't need to register for or pay for an API key.
10. As a developer, I want the CLI to validate that required cookies are present before connecting, so that I get a clear error instead of a cryptic WebSocket failure.
11. As a developer, I want to be warned if my cookie file has insecure permissions, so that I don't accidentally expose my session to other users.
12. As a developer, I want to specify a custom cookie file path via `--cookies`, so that I can store my cookie file wherever I prefer.
13. As a developer, I want a default cookie path of `~/.config/llm-cookies.json`, so that I don't have to specify it on every invocation.
14. As a developer, I want the cookie file to never appear in debug logs or error messages, so that my session credentials stay secure.
15. As a developer, I want to configure a custom system prompt via `--system`, so that I can tune the LLM's persona or behavior for my workflow.
16. As a developer, I want a sensible built-in system prompt when I don't specify one, so that the LLM behaves helpfully out of the box.
17. As a developer, I want the CLI to warn me when my conversation exceeds 10 turns of injected context, so that I know older context is being dropped.
18. As a developer, I want to override the context window size with `--max-turns N`, so that I can tune the trade-off between context richness and speed.
19. As a developer, I want failed turns to leave the history file unchanged, so that a WebSocket failure doesn't corrupt my conversation history.
20. As a developer, I want a human-readable error when the prompt file is missing, so that I can fix the issue quickly.
21. As a developer, I want a human-readable error when the cookie file is missing, so that I know exactly what to do to fix authentication.
22. As a developer, I want a human-readable error when a JSON file contains invalid JSON, so that I can diagnose the problem without reading stack traces.
23. As a developer, I want the CLI to retry once on WebSocket failure before giving up, so that transient network issues don't fail my turn.
24. As a developer, I want a clear message when cookies appear to be expired, so that I know to re-export them from my browser.
25. As a developer, I want the CLI to work identically in Windows Terminal and WSL, so that I can use it in whichever environment I prefer.
26. As a developer, I want to set `LLM_COOKIES`, `LLM_HISTORY`, and `LLM_DEBUG` environment variables, so that I can configure defaults without typing flags every time.
27. As a developer, I want `--debug` output that shows the assembled context and WebSocket frames, so that I can diagnose unexpected LLM behavior.
28. As a developer, I want `--provider bing` to be the default, so that the tool works for Bing out of the box with no extra flags.
29. As a developer, I want the provider to be swappable via `--provider <name>`, so that when I want to try Gemini or another service I only change one flag.
30. As a developer, I want `-h` / `--help` to print the full flag reference, so that I can quickly look up usage without consulting documentation.

## Implementation Decisions

### Module breakdown

Six modules form the implementation. Context assembly and history persistence are separated to keep each testable in isolation.

**Prompt Loader**
Accepts either an inline string argument or a file path (`-f`). Supports `.txt` (entire file is the prompt) and `.json` (must contain a `"prompt"` field). Returns a plain string. Throws human-readable errors for missing files, invalid JSON, or missing `"prompt"` field.

**History Manager**
Owns all reads and writes of the history file. The file is a JSON array of `{"role": "USER"|"LLM", "content": "..."}` objects. Exposes two operations: read all turns, and append a complete turn (both USER and LLM entries) atomically. A partial turn is never written — if the LLM response fails, nothing is appended. Creates the file if it does not exist.

**Context Assembler**
A pure function. Accepts the system prompt string, the full turns array from the History Manager, the new prompt string, and the max-turns limit. Returns a `Message[]` array ready for the provider. Applies the rolling window: if the history exceeds max-turns, drops the oldest turns and emits a warning to stderr. The LLM never receives raw JSON — history is serialized into `USER: ...\nLLM: ...` prose before being included.

**Provider Interface**
A minimal contract that every provider must implement:
```
interface Provider {
  send(messages: Message[]): AsyncIterable<string>
}
```
`Message` is `{ role: string, content: string }`. The interface is intentionally thin — all transport, auth, and protocol concerns belong inside the provider.

**Bing Provider**
Implements the Provider interface for Bing Copilot. Internally:
- Loads and validates the cookie file (JSON array, Cookie Editor format). Validates that required cookies (e.g., `_U`) are present. Warns if the file has insecure permissions.
- Opens a WebSocket connection to `wss://sydney.bing.com/sydney/ChatHub`.
- Sends the initialization payload, then the assembled context.
- Yields response tokens as they arrive.
- Detects Bing's end-of-response markers to close the stream cleanly.
- Retries once on WebSocket failure before propagating the error.

Cookie loading is internal to the Bing Provider — it is Bing-specific auth and is not shared with other providers.

**CLI Entry Point**
Thin orchestrator. Parses flags (using `commander`), resolves config from flags → env vars → defaults, then calls the modules in order: load prompt → read history → assemble context → send to provider → stream tokens to stdout → append turn to history. Handles all top-level error formatting.

### Architectural decisions

- **Stateless context injection** (ADR-0001): Every invocation opens a fresh provider conversation. The History File is the sole source of conversational memory. Provider-specific conversation IDs are never persisted, making the model portable across providers.
- **JSON history format** (ADR-0002): The history file is a JSON array, not a delimited plain-text file. Plain text delimiters are fragile when LLM responses contain the delimiter string. JSON is reliable regardless of content.
- **Minimal provider interface from v1** (ADR-0003): Even though only Bing ships in v1, the provider interface is defined up front. Context assembly lives in the CLI core; providers only handle transport.
- **Cookie Editor JSON format only** (ADR-0004): Only the JSON array format exported by the "Cookie Editor" browser extension is supported in v1. A single well-documented format is simpler than auto-detection.

### CLI contract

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

## Testing Decisions

**What makes a good test:** Test only observable behavior, not implementation details. A test should remain valid even if a module is completely rewritten internally. For async streaming, test the sequence of tokens emitted, not how the WebSocket frames are parsed internally.

**Modules and their tests:**

- **Prompt Loader** — unit tests covering: inline string passthrough, `.txt` file read, `.json` file with `"prompt"` field, `.json` file missing `"prompt"` (error), invalid JSON (error), missing file (error).
- **History Manager** — unit tests covering: creates file on first write, reads empty history, appends a complete turn correctly, does not write on simulated failure, reads multiple turns in order. Use a temp directory per test.
- **Context Assembler** — unit tests covering: empty history produces system prompt + prompt only, history within limit produces correct message array, history exceeding limit drops oldest turns and emits warning, serialization format is `USER: ...\nLLM: ...`. Pure function — no I/O, no mocking needed.
- **Bing Provider** — integration-style unit tests with a mocked WebSocket: validates required cookies present (error if missing), connects and sends initialization payload, yields tokens from mocked frames, closes cleanly on end-of-response marker, retries once on connection failure. Cookie file permission check tested with a temp file.
- **CLI Entry Point** — end-to-end tests with all dependencies mocked: full turn succeeds and writes history, missing prompt errors cleanly, missing cookie file errors cleanly, `--max-turns` flag is respected.

All tests follow TDD: write a failing test first, implement the minimum to pass, refactor.

## Out of Scope

- No full agent framework (planning, tool use, retrieval).
- No local model inference.
- No GUI or web interface.
- No automatic cookie refresh — users must re-export cookies manually when they expire.
- No multiple provider support beyond Bing in v1 (interface is defined; no second implementation).
- No Netscape or Chrome DevTools cookie formats.
- No markdown rendering in the terminal.
- No conversation branching or editing of history entries.
- No telemetry or remote logging of any kind.
- No OpenAI-compatible local proxy server.

## Further Notes

- The tool is named `llm` to be provider-agnostic. The Bing-specific name used in early discussions (`bing`) was retired.
- The history file extension is `.json`, not `.txt`, to reflect its JSON structure and aid editor tooling.
- `~` in default paths should be resolved via `os.homedir()` to ensure cross-platform compatibility between Windows and WSL.
- The "Cookie Editor" extension is available for Chrome, Firefox, and Edge. Users should export cookies for `bing.com` after signing in.
- Bing Copilot's WebSocket protocol is reverse-engineered and may change without notice. The Bing Provider should isolate all protocol-specific details so they can be updated in one place.
