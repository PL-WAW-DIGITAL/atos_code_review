---
applyTo: "**/*openapi*.{yaml,yml,json},**/*swagger*.{yaml,yml,json},**/api-definitions/**,**/apis/**,**/*axway*,**/*apigw*,**/*apimanager*,**/*api-manager*,**/policies/**,**/*.policy,**/*.apim.*"
---
# Axway API Gateway / API Manager review

- AuthN/AuthZ: every API/operation must declare a security scheme (OAuth2/OIDC with least-privilege scopes, mTLS); flag `security: []`, anonymous routes, missing scope checks per operation, API keys as the only protection for sensitive data, and "pass-through" authentication with no token validation (signature, expiry, issuer, audience).
- Secrets in requests: flag API keys/tokens in query strings or path (they land in logs); require headers. No keys, client secrets, passwords or certificates in definitions, policy exports, `.env`, or environment-specific config (use the secret store/encrypted properties).
- Throttling: apply rate limit/quota/spike-arrest and request size limits policies; flag APIs or applications with unlimited quota, or login/token endpoints without throttling.
- CORS: no `*` origin with credentials; origins, methods and headers should be explicit per API.
- Validation: request and response schema validation enabled (JSON Schema/XSD with DTD disabled); flag `additionalProperties: true` on sensitive inputs, missing `maxLength`/`pattern`/`format`, and unbounded arrays; reject unknown content types.
- Logging/tracing: policies and trace/transaction logging must not capture `Authorization`, cookies, tokens, passwords, or full payloads with PII; mask sensitive fields in access logs and "Trace" settings; disable verbose tracing in production.
- Backend calls: TLS verification must be on (flag "Do not validate server certificate", trust-all `Connect to URL` filters, plain `http://` backends, outdated TLS); use mTLS or signed tokens to backends.
- SSRF/routing: dynamic backend URLs/hosts built from request parameters or headers (`${http.querystring...}`, `Connect to URL` with variables) need allow-lists; block internal ranges and metadata IPs. Avoid open redirects.
- Exposure: API Manager UI/Admin ports (8075, 8085, Node Manager 8090), Policy Studio, and management APIs must be internal-only, use strong auth and no default `admin/changeme` credentials; separate admin and public listeners.
- Errors: fault handlers return generic messages, no stack traces, backend hostnames, or policy names.
- Governance: new/changed APIs should not be published with `state: published` to external orgs without owners and review.
