---
applyTo: "**/*.java,**/pom.xml,**/build.gradle*,**/application*.properties,**/application*.yml,**/application*.yaml"
---
# Java / Spring security review (extends the general rules)

- Deserialization: flag `ObjectInputStream`/`readObject` on untrusted data (require `ObjectInputFilter` allow-list); Jackson `enableDefaultTyping`, `@JsonTypeInfo(use = Id.CLASS)`; SnakeYAML `new Yaml()` without `SafeConstructor`; XStream without allow-list.
- Log4Shell-style injection: flag Log4j 2 < 2.17.1, `InitialContext.lookup`/JNDI with user-controlled names, and logging raw user input with lookup-enabled patterns.
- JDBC/JPA: flag `Statement` with concatenation, JPQL/HQL/native queries built with `+` or `String.format`; require `PreparedStatement` or named parameters. Dynamic `ORDER BY` needs an allow-list.
- XXE: `DocumentBuilderFactory`, `SAXParserFactory`, `XMLInputFactory`, `TransformerFactory` must disable DOCTYPE/external entities and set `XMLConstants.FEATURE_SECURE_PROCESSING`.
- Spring Security: flag `csrf().disable()` on browser/session apps, `permitAll()` on broad patterns, `anyRequest().permitAll()`, `@CrossOrigin("*")`/`allowedOrigins("*")` with credentials, missing `@PreAuthorize`/method security on sensitive services, `NoOpPasswordEncoder`, hand-rolled JWT parsing.
- Actuator: `management.endpoints.web.exposure.include=*`, exposed `env`, `heapdump`, `shutdown`, or `/h2-console` without auth.
- Path traversal: `new File(base, userInput)` / `Paths.get` need `normalize()` plus a `startsWith(base)` check; beware Zip Slip when extracting archives.
- Randomness/crypto: `java.util.Random`/`Math.random` for tokens or keys (use `SecureRandom`); `Cipher.getInstance("AES")` (defaults to ECB), `DES`, `MD5`, `SHA-1`; custom `TrustManager`/`HostnameVerifier` that accepts all.
- Secrets in `application*.properties/yml`, `pom.xml`, `build.gradle` (passwords, repo credentials, `spring.datasource.password`); require env vars or a vault. Flag `http://` repositories and unpinned/SNAPSHOT dependency versions.
- Spring `@RequestMapping` binding to entities (mass assignment), SpEL/`ScriptEngine` evaluation of user input, `Runtime.exec`/`ProcessBuilder` with concatenated strings.
