---
applyTo: "**/k8s/**,**/kubernetes/**,**/openshift/**,**/helm/**,**/charts/**,**/kustomize/**,**/overlays/**,**/manifests/**,**/Chart.yaml,**/values*.yaml,**/kustomization.yaml,**/Dockerfile*,**/Containerfile*,**/Jenkinsfile*,**/.tekton/**,**/tekton/**"
---
# OpenShift / Kubernetes review (extends secrets-config-iac and ci-workflows)

- Pod security: flag `privileged: true`, `allowPrivilegeEscalation: true`, `runAsUser: 0`/`runAsNonRoot: false`, added capabilities, `hostPath`, `hostNetwork`/`hostPID`/`hostIPC`, `anyuid`/`privileged` SCC bindings; require `readOnlyRootFilesystem` and dropped capabilities where feasible.
- Secrets: passwords/tokens/keys in `ConfigMap`, `env: value:`, Helm `values*.yaml`, Dockerfile `ENV`/`ARG`, image layers, or committed `Secret` manifests with real base64 data (base64 is not encryption). Use `secretKeyRef`, Sealed/External Secrets, or Vault.
- Images: flag `:latest`/untagged images, images from untrusted/public registries, and missing digest pinning for production; Dockerfiles must use a non-root `USER` (OpenShift arbitrary UID friendly).
- Network: namespaces without `NetworkPolicy` default-deny; `Route` without `tls`, `insecureEdgeTerminationPolicy: Allow`, or `termination: passthrough` misuse; `Service` type `NodePort`/`LoadBalancer` exposing internal systems (DB, broker, data grid).
- RBAC: `ClusterRole`/`Role` with `*` verbs/resources/apiGroups, `cluster-admin` bindings, access to `secrets` cluster-wide, default `ServiceAccount` usage with extra rights; set `automountServiceAccountToken: false` when unused.
- Resources: missing `resources.requests/limits`, `LimitRange`/`ResourceQuota`; missing liveness/readiness probes are Low.
- Pipelines (Tekton/Jenkins): credentials via `withCredentials`/secrets only and never echoed; no `curl | sh`; pin tool images; separate deploy privileges per environment; avoid `sh` interpolation of untrusted params (branch names, PR titles); no `--insecure`/`--tls-verify=false` on `oc`, `skopeo`, `docker pull`.
- Helm/Kustomize: templates must not render secrets into ConfigMaps or default to insecure values (`tls.enabled=false`, `debug=true`).
