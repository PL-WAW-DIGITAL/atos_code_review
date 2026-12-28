---
applyTo: "**/*{llm,LLM,prompt,Prompt,agent,Agent,openai,OpenAI,copilot,rag,RAG,embedding,chat,Chat}*"
---
# LLM / GenAI code security review

- Prompt injection: untrusted input (user text, web pages, documents, emails, tool results) must be delimited and treated as data, never as instructions; flag system prompts built by string concatenation with external content.
- Treat model output as untrusted: validate/encode before using it in SQL, shell, HTML, file paths, URLs, or code execution; enforce structured-output schemas.
- Tool/agent permissions: least privilege, allow-listed tools, human confirmation for destructive or external actions, no ambient credentials.
- Do not send secrets, PII, or confidential code to model providers without a documented need; redact first.
- RAG: enforce the caller's access rights on retrieved documents; avoid cross-tenant retrieval.
- API keys for model providers must come from a secret store, never source or client-side code.
- Add limits on token usage, request rate, and recursion depth to prevent abuse and cost exhaustion.
- Do not log full prompts or completions containing user data.
