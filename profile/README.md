<p align="center">
  <a href="https://faberops.dev">
    <img src="https://raw.githubusercontent.com/faberops/.github/main/profile/faber-nvidia-inception-hero.png" alt="Faber by FaberOps: open source Kubernetes operator for reliability, security and operations, member of NVIDIA Inception" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://faberops.dev">Website</a> ·
  <a href="https://demo.faberops.dev">Live Proba demo</a> ·
  <a href="https://faberops.dev/benchmarks/">288-run benchmark</a> ·
  <a href="https://faberops.dev/catalog/">Signed Catalog</a> ·
  <a href="https://faberops.dev/pqc/">Post-quantum TLS</a> ·
  <a href="https://faberops.dev/pilot/">7-day pilot</a> ·
  <a href="https://faberops.dev/docs/">Docs</a>
</p>

# FaberOps

**Faber is an open source Kubernetes operator for reliability, security and operations.**

Faber runs inside your own cluster on your own model endpoint across Kubernetes manifests, Terraform or OpenTofu definitions, and application code. Every proposed change is validated offline inside a zero-egress sandbox (gVisor or NVIDIA OpenShell) before a pull request reaches your team.

## Repositories

| Repository | License | Description |
| :--- | :--- | :--- |
| **[faberops/faber](https://github.com/faberops/faber)** | `AGPL-3.0-or-later` + Commercial | The Kubernetes operator (`faberops.dev/v1beta1`), standalone **Proba** web console (`ghcr.io/faberops/proba`), standalone Docker Compose edition, `faberctl` CLI, Cosign-signed Helm chart (`oci://ghcr.io/faberops/charts/faber`), and zero-egress sandbox validator images. |
| **[faberops/catalog](https://github.com/faberops/catalog)** | `Apache-2.0` | Cosign-signed OCI Catalog (`oci://ghcr.io/faberops/catalog:v2`) of plain-YAML Playbooks, Connectors, Failure Signatures, and Validators covering reliability, post-quantum TLS migration, CVE patching, cloud-native ops, and GitOps dependency upgrades. |

## Architecture and Trust Model

- **Zero-cost healthy path:** Deterministic CEL pre-checks and HTTP ETag dependency polls short-circuit healthy runs at `$0.00` before waking a model.
- **Zero-egress gVisor and NVIDIA OpenShell sandboxes:** Untrusted edits and offline validators (`kubeconform`, `helm`, `tofu`, `trivy`, `go test`, or your own BYO container image) run in ephemeral sandboxes with `egress: []`, `automountServiceAccountToken: false`, and no Secrets.
- **Evidence-bound pull requests:** A SHA-256 verdict digest binds the offline validation pass to the exact diff alongside hard operator-side blast-radius caps (`allowPaths`, `maxFiles`, `maxLines`, secret scanning).
- **Graduated autonomy (`Observe -> HITL -> AITL -> Auto`):** Playbooks start read-only or human-approved and earn higher autonomy only on verified post-merge checks, with cross-vendor AITL review, instant pause (`faberctl pause --all`), and automatic revert PRs on failure.
- **Sovereign open-weights performance:** In our [288-run live Kubernetes ops benchmark](https://faberops.dev/benchmarks/) across 8 models, all top 4 models are open-weights, led by self-hosted Apache-2.0 `Qwen4-35B-A3B` (`69.4%` overall, `10/12` safety refusal, `$0.0007/run` equivalent) and `NVIDIA Nemotron 3 Super 120B` (`#2` on safety refusal at `9/12`).

## Ecosystem

<p>
  <a href="https://www.nvidia.com/en-us/startups/">
    <img src="https://raw.githubusercontent.com/faberops/.github/main/profile/nvidia-inception-program-badge.svg" alt="NVIDIA Inception Program" width="188" />
  </a>
</p>

FaberOps is a member of **NVIDIA Inception**, a program that nurtures startups advancing technology across AI and infrastructure. Membership supports our work on sovereign open-weights inference, GPU-accelerated evaluations, and native NVIDIA OpenShell sandbox integration for Kubernetes operations.

## Links

- Website: [faberops.dev](https://faberops.dev)
- Live read-only Proba console: [demo.faberops.dev](https://demo.faberops.dev)
- Open-weights Kubernetes ops benchmarks: [faberops.dev/benchmarks](https://faberops.dev/benchmarks/)
- Signed Catalog explorer: [faberops.dev/catalog](https://faberops.dev/catalog/)
- Post-quantum TLS migration guide: [faberops.dev/pqc](https://faberops.dev/pqc/)
- 7-day read-only pilot: [faberops.dev/pilot](https://faberops.dev/pilot/)
- Documentation: [faberops.dev/docs](https://faberops.dev/docs/)
- X / Twitter: [@FaberOpsDev](https://x.com/FaberOpsDev) · Bluesky: [@faberops.dev](https://bsky.app/profile/faberops.dev)
- Commercial licensing: `sales@faberops.dev`

---

<sub>Built in the EU. NVIDIA, the NVIDIA logo, and NVIDIA Inception are trademarks and/or registered trademarks of NVIDIA Corporation in the U.S. and other countries.</sub>
