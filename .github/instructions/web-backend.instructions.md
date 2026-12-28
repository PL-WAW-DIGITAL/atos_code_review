---
applyTo: "**/*.{cs,java,kt,py,js,jsx,ts,tsx,php,go,rb,vb,html,cshtml,razor,vue}"
---
# Web / backend code security review

- Every endpoint, controller, or handler: verify authentication and per-object authorization (ownership/tenant checks), not just role checks.
- Database access: parameterised queries or ORM bindings only; flag string-built SQL, `FromSqlRaw`, `Statement.execute(concat)`, `$where`.
- Never build shell commands, file paths, URLs, or templates from user input without allow-listing/canonicalisation.
- Encode output for its context; flag `innerHTML`, `v-html`, `dangerouslySetInnerHTML`, `Html.Raw`, `|safe`.
- Outbound HTTP to user-controlled URLs requires an allow-list and blocks private/link-local/metadata IPs (SSRF).
- Flag `eval`, `exec`, `pickle.loads`, `BinaryFormatter`, `yaml.load`, `TypeNameHandling` other than None, and unsafe XML parsers (XXE).
- CORS: no `*` or reflected origin with credentials. CSRF tokens or SameSite cookies on state-changing requests. Cookies `HttpOnly; Secure`.
- Logging and errors: no PII, tokens, passwords, or full payloads; return generic errors to clients.
- Uploads: validate type, size, and name; store outside web root.
- TLS: never disable certificate or hostname validation.
