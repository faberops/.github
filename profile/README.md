<p align="center">
  <a href="https://faberops.dev">
    <img src="https://faberops.dev/og-card.png" alt="Faber by FaberOps: open source Kubernetes operator for reliability, security and operations" width="100%" />
  </a>
</p>

# FaberOps

**Faber is an open source Kubernetes operator for reliability, security and operations.**

Faber runs inside your cluster and works across Kubernetes manifests, Terraform or OpenTofu definitions, and application code. Every proposed change is validated offline in a zero-egress gVisor sandbox before a pull request reaches your team.

## Repositories

- **[faberops/faber](https://github.com/faberops/faber)** (`AGPL-3.0-or-later` + Commercial): The Kubernetes operator (`faberops.dev/v1beta1`), standalone **Proba** web console (`ghcr.io/faberops/proba`), `faberctl` CLI, Helm chart (`oci://ghcr.io/faberops/charts/faber`), and zero-egress sandbox validator images.
- **[faberops/catalog](https://github.com/faberops/catalog)** (`Apache-2.0`): Cosign-signed OCI Catalog (`oci://ghcr.io/faberops/catalog:v2`) of plain-YAML playbooks, connectors, failure signatures, and sandbox validators covering reliability, post-quantum TLS readiness and migration, CVE patching, and GitOps upgrades.

## Security and Trust Model

- **Zero-cost healthy path:** Deterministic CEL pre-checks and HTTP ETag dependency polls short-circuit healthy runs at `$0.00` before any model call.
- **Zero-egress gVisor sandboxes:** Untrusted edits and offline validators (`kubeconform`, `helm`, `go test`, or your own validator image) run in ephemeral pods with `networkPolicy.egress: []`, `automountServiceAccountToken: false`, and no Secrets.
- **Evidence-bound pull requests:** A SHA-256 verdict digest binds the validator pass to the exact diff alongside hard operator-side blast-radius caps (`allowPaths`, `maxFiles`, `maxLines`, secret scanning).
- **Graduated trust:** Playbooks start at read-only `Observe` or human-in-the-loop (`HITL`) and earn higher autonomy (`AITL`, `Auto`) only on verified post-merge outcomes, with instant pause (`faberctl pause --all`) and automatic revert PRs on failure.

## Links

- Website and live Proba preview: [faberops.dev](https://faberops.dev)
- Post-quantum TLS migration guide: [faberops.dev/pqc](https://faberops.dev/pqc/)
- 7-day read-only pilot: [faberops.dev/pilot](https://faberops.dev/pilot/)
- Signed Catalog explorer: [faberops.dev/catalog](https://faberops.dev/catalog/)
- Documentation: [faberops.dev/docs](https://faberops.dev/docs/)
- Commercial licensing: `sales@faberops.dev`
