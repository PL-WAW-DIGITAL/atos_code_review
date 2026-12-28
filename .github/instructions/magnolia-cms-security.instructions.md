---
applyTo: "**/light-modules/**,**/magnolia*/**,**/*.ftl,**/*.ftl.html,**/*.dialog.yaml,**/*.template.yaml,**/*.definition.yaml,**/mgnl-bootstrap/**,**/mgnl-files/**,**/magnolia.properties,**/WEB-INF/config/**"
---
# Magnolia CMS security review

- Freemarker: auto-escaping must stay on. Flag `<#ftl output_format="plainText">` on HTML templates, `?no_esc`, `<#noautoesc>`, `?html` omitted, and `${content.xyz}` rendered into scripts/attributes/URLs without `?js_string`/URL encoding. Raw output of author-editable fields is stored XSS.
- Template scripts/models: flag `?eval`, `new()` / `?api` exposure, `Runtime`/`ProcessBuilder` in template models, and Groovy/script components callable from the web.
- JCR queries: SQL2/XPath built by concatenating request parameters or node properties (`QueryManager.createQuery`); require bind variables (`setBindValue`) or escaping with `Text.escapeIllegalJcrChars`/`ISO9075`. Never pass `mgnl:` paths from user input to `getNode`.
- Permissions: flag changes to the `anonymous` role/ACLs granting `website`, `dam`, `config`, `users` or `userroles` workspace access beyond read of public content; wildcard permissions (`/*` Read/Write); roles granting `config`/`/modules` write to editors.
- Credentials: default `superuser/superuser` or any default/author account passwords in bootstrap XML/YAML; passwords or tokens in `magnolia.properties`, `mgnl-bootstrap`, JAAS/LDAP config. Require rotation and secret injection.
- Author vs public: author instance (`/.magnolia`, `/.rest`, `/.resources`, `/.imaging`) must not be reachable from the internet; flag public instance config enabling author endpoints, `magnolia.bootstrap.authorInstance` mismatches, and security filter chain/`filters` changes that remove `login`/`uriSecurity`/`multipartRequest` filters.
- REST endpoints (`rest-*` definitions, `@Path` classes): `security.requireAuth`/role restrictions must be explicit; anonymous write or export/import endpoints are a finding; validate and limit input.
- Forms/uploads (form, Data modules): validate file type, size, and extension; store outside served paths; no execution; CAPTCHA/rate limits on public forms; escape submitted data when rendered or emailed.
- Dialogs/apps/commands: flag commands executing shell/Groovy with user-supplied values and `activation` of unreviewed workflows.
- Redirect/virtual URI mappings: validate targets to avoid open redirects.
