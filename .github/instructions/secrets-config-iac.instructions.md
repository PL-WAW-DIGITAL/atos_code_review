---
applyTo: "**/*.{env,json,yml,yaml,toml,ini,config,properties,tf,tfvars,bicep},**/Dockerfile*,**/docker-compose*,**/appsettings*,**/*.pem,**/*.key"
---
# Configuration, secrets and infrastructure review

- Flag any credential, token, private key, certificate, connection string, or SAS/signed URL committed in config, samples, or tests; recommend rotation and a secret manager (Key Vault, Secrets Manager, GitHub secrets).
- `.env`, `*.pem`, `*.pfx`, `*.key`, `terraform.tfstate`, and `appsettings.*.json` with real values must not be committed.
- Terraform/Bicep/CloudFormation: flag public storage, `0.0.0.0/0` ingress, wildcard IAM (`*` actions/resources), unencrypted storage/databases, disabled logging, hardcoded passwords.
- Dockerfiles: pin base images by digest/version, run as non-root, no secrets in `ENV`/`ARG`/layers, avoid `curl | sh`.
- Kubernetes: no privileged containers, `hostNetwork`, or secrets in plain manifests.
- Debug mode, verbose errors, default admin accounts, and permissive CORS must not be enabled in production configs.
- Dependency manifests: flag unpinned (`latest`, `*`) or non-HTTPS sources.
