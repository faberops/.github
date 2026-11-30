# FaberOps

**Curated autonomous operations for Kubernetes.**

FaberOps builds **Faber**, a lean, Kubernetes-native remediation operator and bounded Go agent SDK, alongside the **FaberOps Catalog** of curated, eval-verified operational solutions.

## Repositories

- **[faberops/faber](https://github.com/faberops/faber)**: The Faber Kubernetes operator (`faberops.dev/v1alpha1`), `faberctl` CLI, Helm chart (`oci://ghcr.io/faberops/charts/faber`), zero-egress `faber-sandbox` image, and Apache-2.0 `pkg/engine` Go SDK.
- **`faberops/catalog`** *(coming soon)*: Versioned, Cosign-signed OCI catalog of curated Inputs, Tools, Outputs, and Recipes spanning Security & CVE Response, GitOps Self-Healing, Silent Failure Recovery, Platform Hygiene, and FinOps.

## Core Principles

- **Zero-cost healthy path**: Deterministic pre-checks and watches short-circuit healthy clusters for `$0.00`.
- **Zero-egress validation sandboxes**: Untrusted edits and offline manifest validation run inside isolated `kubernetes-sigs/agent-sandbox` pods with zero credentials and zero network egress.
- **Progressive autonomy**: Start in `Observe` or checkpointed `HITL` approvals and graduate proven workflows safely.
- **Documentation as product**: Every release ships with CI-verified reference docs, runnable samples, and real `kind` cluster E2E tests.

## Links

- Website: [faberops.dev](https://faberops.dev)
- Documentation: [faberops/faber/docs](https://github.com/faberops/faber/tree/main/docs) (publishing to `docs.faberops.dev`)
- Commercial licensing: `sales@faberops.dev`
