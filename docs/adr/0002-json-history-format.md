# JSON array for history file format

The history file stores conversation turns as a JSON array of `{"role": "USER"|"LLM", "content": "..."}` objects rather than a plain-text format with role-prefixed lines (e.g., `USER: ...`). Plain text was rejected because text delimiters at the start of lines are fragile — LLM responses can legitimately contain strings like `USER:` or `LLM:`, breaking parsing. JSON is machine-reliable regardless of content. At injection time, the JSON is serialized into readable prose so the LLM never sees the raw structure.
