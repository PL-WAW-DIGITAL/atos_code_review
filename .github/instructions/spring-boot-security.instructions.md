---
applyTo: "**/*Controller.java,**/*Config*.java,**/*Security*.java,**/*Repository.java,**/*Filter.java,**/application*.properties,**/application*.yml,**/application*.yaml,**/bootstrap*.yml"
---
# Spring Boot security review (extends java-security rules)

- `SecurityFilterChain`: flag `anyRequest().permitAll()`, broad `permitAll()`/`requestMatchers("/**")`, matcher order that lets a permissive rule win, `csrf.disable()` with cookie/session auth, `httpBasic` defaults, `frameOptions.disable()`. Require `@EnableMethodSecurity` plus `@PreAuthorize` on sensitive services and object-level checks (owner/tenant) in handlers.
- JWT/OAuth2 resource server: require issuer, audience, expiry and signature validation; flag custom `JwtDecoder` that skips them, symmetric keys hardcoded, and `alg` taken from the token.
- Actuator: `management.endpoints.web.exposure.include=*`, unauthenticated `env`, `configprops`, `heapdump`, `threaddump`, `loggers`, `jolokia`; separate management port or auth required. `show-values`/`show-details=always` leaks secrets.
- Mass assignment: `@RequestBody`/`@ModelAttribute` bound directly to JPA entities; require DTOs and field allow-lists. Validate with `@Valid` and size limits.
- SpEL/injection: `SpelExpressionParser`/`@Value`/`@PreAuthorize` expressions built from user input; Spring Data `@Query` or `JdbcTemplate` with `+`/`String.format` (use `:named` params); Spring Cloud Function routing expressions from headers.
- CORS: `allowedOrigins("*")` or `allowedOriginPatterns("*")` with `allowCredentials(true)`; scattered `@CrossOrigin("*")`.
- Open redirects: `redirect:` + request parameter, `sendRedirect(param)`, unvalidated `returnUrl`/`RelativeRedirect` targets.
- Profiles/properties: secrets in `application*.properties/yml` (incl. `application-prod`), `spring.datasource.password`, `jwt.secret`, `spring.cloud.config` creds; use env/Vault/OpenShift secrets. Flag `spring-boot-devtools` outside dev scope, `spring.h2.console.enabled=true`, `server.error.include-stacktrace=always`, `debug=true`, `spring.jpa.show-sql` with PII, `server.ssl` disabled.
- Error handling: `@ControllerAdvice` must not return exception messages/stack traces; `ResponseEntity` should not echo input.
- Keep Spring Boot/Framework on supported versions (flag known-vulnerable Spring4Shell-era versions).
