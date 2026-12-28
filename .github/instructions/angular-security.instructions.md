---
applyTo: "**/*.component.ts,**/*.component.html,**/*.service.ts,**/*.guard.ts,**/*.interceptor.ts,**/environment*.ts,**/angular.json,**/package.json,**/package-lock.json,**/proxy.conf*.json"
---
# Angular security review (extends general web rules)

- XSS: flag `bypassSecurityTrustHtml/Script/Style/Url/ResourceUrl` on anything not a constant, `[innerHTML]` with unsanitised data, `ElementRef.nativeElement.innerHTML`, `document.write`, `eval`, and `new Function`. Do not disable Angular sanitisation.
- Tokens: flag JWT/refresh tokens in `localStorage`/`sessionStorage`; prefer HttpOnly `Secure` `SameSite` cookies set by the backend, or in-memory tokens with short lifetime. Never log tokens.
- Route guards (`CanActivate`, role checks) are UX only: the Spring/API side must enforce authorization too. Flag features that rely solely on hiding UI.
- `HttpInterceptor`: attach `Authorization` only to allow-listed own API origins, never to every request or third-party URLs; do not forward cookies/headers to external hosts.
- `environment*.ts`, `angular.json`, `proxy.conf.json`: no API keys, client secrets, or passwords (they ship to every browser); only public identifiers. Flag `http://` API URLs and permissive proxy `secure: false` outside local dev.
- Templates: user input in `[href]`/`[src]` needs scheme validation (`javascript:`); `target="_blank"` needs `rel="noopener"`.
- CSRF: when cookie auth is used, configure `HttpClientXsrfModule`/`withXsrfConfiguration` and make sure the backend validates the token.
- CSP/headers: check served `index.html`/server config for CSP without `unsafe-inline`/`unsafe-eval`, and avoid inline scripts.
- Supply chain (`package.json`/lockfile): flag `*`/`latest`/git or URL dependencies, `postinstall` scripts, packages from unknown registries, and a missing or modified lockfile integrity. Prefer `npm ci`.
