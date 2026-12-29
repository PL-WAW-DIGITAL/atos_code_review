# atos_code_review

This repository centralizes **GitHub Copilot custom instructions for security-focused code review**. The goal is to have every pull request checked for secret/data leaks and unsafe practices, as attacks on websites and portals (including AI-assisted ones) keep increasing.

It contains instructions only; there is no application code.

## What is in here

| File | Purpose |
|---|---|
| `.github/copilot-instructions.md` | General security findings and review behaviour (secrets, PII exposure, injection, authn/authz, deserialization, SSRF, crypto/TLS, CORS/CSRF, dependencies, prompt injection, CI permissions). Severity-labelled findings with suggested fixes. |
| `.github/instructions/java-security.instructions.md` | Java-specific risks |
| `.github/instructions/dotnet-security.instructions.md` | .NET / ASP.NET Core-specific risks |
| `.github/instructions/web-backend.instructions.md` | Common web/backend code risks |
| `.github/instructions/llm-ai.instructions.md` | LLM/GenAI code risks |
| `.github/instructions/ci-workflows.instructions.md` | GitHub Actions hardening |
| `.github/instructions/secrets-config-iac.instructions.md` | Secrets, configuration and infrastructure-as-code |
| `.github/instructions/angular-security.instructions.md` | Angular |
| `.github/instructions/spring-boot-security.instructions.md` | Spring Boot |
| `.github/instructions/magnolia-cms-security.instructions.md` | Magnolia CMS |
| `.github/instructions/openshift-kubernetes.instructions.md` | OpenShift / Kubernetes / pipelines |
| `.github/instructions/datagrid-amq.instructions.md` | Red Hat Data Grid and AMQ |
| `.github/instructions/axway-api.instructions.md` | Axway API Gateway / Manager |

Path-specific files use `applyTo` globs, so several can apply to the same file; their rules add up. Copilot code review reads only roughly the first 4,000 characters of each instruction file, so keep every file concise.

To reuse these rules, copy the `.github` folder into the target repository.

## Required manual setup

Automatic review of every PR cannot be enabled through files. A repository admin must configure it:

1. **Copilot code review ruleset**: Settings > Rules > Rulesets > New branch ruleset. Target the default branch, set enforcement to Active, and enable **Automatically request Copilot code review**, including **Review new pushes** and **Review draft pull requests**.
2. **Advanced Security**: Settings > Advanced Security (Code security) > enable secret scanning, push protection, and Dependabot alerts/security updates.
3. **CodeQL**: enable default setup once the repository contains code in a supported language (not needed for this instruction-only repository).
4. Make sure the Copilot licence/organization policy covers PR authors.

## Notes

Copilot review is an aid, not a replacement for a human security review. PRs touching authentication, cryptography, payments, or secret handling should still get a human security reviewer.

The history of how these files were introduced (pull requests #1, #2 and #3) is context only, not implementation detail; the files above are the source of truth.
