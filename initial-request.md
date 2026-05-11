
# **Project: Free Web LLM CLI (Node.js)**

## **Version: 1.1**

## **Author: John**

## **Status: Draft**

# **1\. Overview**

The **Free Web LLM CLI** is a Node.js command‑line tool that allows users to send prompts to a free, browser‑based LLM service (e.g., Bing Copilot) and receive text responses directly in the terminal. This version introduces **file‑based prompt ingestion** and **persistent conversation history**, enabling a crude agent‑style memory system.

The tool uses:

- User‑exported browser cookies for authentication
- A reverse‑engineered WebSocket endpoint
- A minimal Node.js wrapper for sending prompts and streaming responses
- A persistent conversation file that stores alternating user/LLM messages

The goal is to provide **free, unlimited conversational access** to a cloud LLM **without requiring an API key**, while maintaining a simple, extensible architecture.

# **2. Goals & Non‑Goals**

## **2.1 Goals**

- Provide a CLI command that reads a prompt from a **text or JSON file**.
- Maintain a **persistent conversation log** for each session.
- Append **user prompts** and **LLM responses** to the same file.
- Allow multi‑turn conversations by re‑reading the conversation file.
- Stream LLM responses to the terminal in real time.
- Require **no API key**, using browser cookies instead.
- Keep implementation minimal and maintainable.

## **2.2 Non‑Goals**

- No full agent framework (planning, tools, retrieval, etc.).
- No local model inference.
- No GUI.
- No multi‑provider abstraction layer (initially).
- No automatic cookie refresh.

# **3. User Stories**

### **Prompt Input**

- As a user, I want to provide a prompt via a **text file** or **JSON file**.
- As a user, I want the CLI to accept:

	```code
  bing -f prompt.txt
  bing -f prompt.json
```

### **Conversation History**

- As a user, I want each user prompt to be **appended** to a conversation file.
- As a user, I want each LLM response to be **appended** to the same file.
- As a user, I want the CLI to **load the entire conversation file** and send it as context for the next turn.

### **Streaming Output**

- As a user, I want to see the LLM’s response stream in real time.

### **Cross‑Platform**

- As a user, I want the CLI to work in both Windows Terminal and WSL.

# **4\. Functional Requirements**

## **4.1 CLI Commands**

### **Primary Command**


```code
bing -f <file>
```

### **Optional Flags**

- `--file, -f` → path to prompt file
- `--history, -h` → path to conversation history file (default: `./conversation.txt`)
- `--cookies, -c` → path to cookie file

### **Prompt File Requirements**

- If `.txt`:
	- Entire file is treated as a single user message.
- If `.json`:
	- Must contain a field `"prompt"`.

Example:


```json
{
  "prompt": "Explain Kubernetes simply."
}
```

## **4.2 Conversation History File**

### **Format**

Plain text, appended sequentially:

Code

```
USER: <user message>
LLM: <model response>
USER: <next user message>
LLM: <next model response>
...
```

### **Behavior**

- If the file does not exist, create it.
- Append new user prompt.
- Append LLM response after streaming completes.
- On each new turn:
	- Load entire file.
		- Send as context to the LLM.

## **4.3 Authentication**

- Load cookies from a JSON file exported from the user’s browser.
- Validate required cookies exist (e.g., `_U` for Bing).
- Use cookies in WebSocket headers.

## **4.4 WebSocket Interaction**

- Connect to Bing Copilot WebSocket endpoint.
- Send initialization payload.
- Send conversation history + new user prompt.
- Stream response tokens.
- Detect end‑of‑response markers.

## **4.5 Output Formatting**

- Stream tokens to stdout.
- Append final response to history file.
- No debug output unless `--debug` is enabled.

## **4.6 Error Handling**

- Missing prompt file → human‑readable error.
- Missing cookie file → human‑readable error.
- Invalid JSON → human‑readable error.
- WebSocket failure → retry once, then fail gracefully.
- Expired cookies → instruct user to re‑export cookies.

# **5\. Non‑Functional Requirements**

## **5.1 Performance**

- First token within 1–3 seconds.
- Streaming must be smooth.

## **5.2 Security**

- Cookie file must never be logged.
- Warn user if cookie file permissions are insecure.
- Conversation history stored locally only.

## **5.3 Maintainability**

- Codebase must be modular:
	- CLI parser
		- Cookie loader
		- WebSocket client
		- History manager
		- Prompt loader

# **6\. Technical Architecture**

## **6.1 Components**

### **1\. CLI Entry Point**

- Parses flags.
- Loads prompt file.
- Loads conversation history.
- Calls WebSocket client.

### **2\. Prompt Loader**

- Reads `.txt` or `.json`.
- Normalizes into a string.

### **3\. History Manager**

- Reads existing conversation file.
- Appends new entries.
- Ensures consistent formatting.

### **4\. Cookie Loader**

- Reads cookie JSON.
- Extracts required cookies.
- Formats them for WebSocket headers.

### **5\. WebSocket Client**

- Connects to Bing endpoint.
- Sends initialization messages.
- Sends conversation + prompt.
- Streams response.
- Emits tokens to stdout.
- Returns final response string.

# **7\. Configuration**

## **7.1 Default Paths**

- Cookies: `~/.config/bing-cookies.json`
- History: `./conversation.txt`

## **7.2 Environment Variables**

- `BING_COOKIES`
- `BING_HISTORY`
- `BING_DEBUG`

# **8\. Security Considerations**

- Cookie file must be local only.
- No telemetry.
- No remote logging.
- Warn user if cookie file is world‑readable.

# **9\. Future Enhancements**

- Multiple conversation sessions.
- Automatic cookie refresh.
- Support for Gemini or HuggingFace Chat.
- OpenAI‑compatible local proxy.
- Markdown rendering.
- Agent‑style tool use.

# **10\. Acceptance Criteria**

A build is complete when:

- Running `bing -f prompt.txt` streams a response.
- Conversation file is created and updated correctly.
- Multi‑turn conversations work.
- Cookies authenticate successfully.
- Errors are handled gracefully.
- Works in both Windows and WSL.
