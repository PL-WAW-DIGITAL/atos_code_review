---
applyTo: "**/*.cs,**/*.cshtml,**/*.razor,**/*.csproj,**/Directory.Packages.props,**/appsettings*.json,**/web.config,**/app.config"
---
# .NET / ASP.NET Core security review (extends the general rules)

- Deserialization: flag `BinaryFormatter`, `NetDataContractSerializer`, `SoapFormatter`, `LosFormatter`; Json.NET `TypeNameHandling` other than `None` (or a custom `SerializationBinder` missing); `JavaScriptSerializer` with type resolvers.
- SQL: flag string concatenation/interpolation into `SqlCommand.CommandText`, `FromSqlRaw`, `ExecuteSqlRaw`, Dapper queries; require parameters or `FromSqlInterpolated`/`FromSql`.
- AuthZ: controllers/minimal APIs without `[Authorize]`/`RequireAuthorization()`, unintended `[AllowAnonymous]`, role-only checks without resource ownership, missing `FallbackPolicy`. Flag JWT options with `ValidateIssuer/Audience/Lifetime/IssuerSigningKey = false` or `RequireSignedTokens = false`.
- CSRF/XSS: state-changing cookie-auth actions need `[ValidateAntiForgeryToken]` or `AutoValidateAntiforgeryToken`; flag `Html.Raw`, `@Html.Raw`, `MarkupString`, `HtmlString` built from user input, and Blazor `BuildRenderTree` raw markup.
- CORS: `AllowAnyOrigin()` combined with `AllowCredentials()`, or `SetIsOriginAllowed(_ => true)`.
- Process/path: `Process.Start` with user-influenced file name or arguments (use `ArgumentList`, allow-list); `Path.Combine` with user input without `GetFullPath` + prefix check; `Assembly.Load*` from untrusted paths; `File` APIs on upload names.
- Crypto: `MD5`, `SHA1`, `DES`, `TripleDES`, `RC2`, `Rfc2898DeriveBytes` with low iterations or the SHA1 default, `AesManaged` ECB mode/static IV, `new Random()` for tokens (use `RandomNumberGenerator`); `ServerCertificateCustomValidationCallback = ... => true`, `ServicePointManager.ServerCertificateValidationCallback` returning true, `SecurityProtocolType.Tls/Tls11/Ssl3`.
- XML: `XmlDocument`/`XmlReader` with `DtdProcessing.Parse` or `XmlResolver` set; `XslCompiledTransform` with script enabled.
- Config: connection strings, `Password=`, SAS tokens, JWT keys, client secrets in `appsettings*.json`, `web.config`, `app.config`, or `launchSettings.json`; require user-secrets for dev and Key Vault/managed identity for prod. Flag `"AllowedHosts": "*"` with host-based logic, `UseDeveloperExceptionPage` outside Development, `customErrors mode="Off"`, `debug="true"`, `RequireHttpsMetadata = false`.
- Logging: `ILogger` calls that include tokens, passwords, or whole request/user objects; log injection from unsanitised input.
- Packages in `*.csproj`: floating versions (`*`, `1.*`), non-HTTPS NuGet sources, packages with known advisories.
