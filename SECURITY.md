# Security Policy

FaberOps takes security seriously across the Faber operator, `faber-sandbox` images, Helm charts, and catalog packs.

## Reporting a Vulnerability

Please **do not** open a public GitHub issue for security vulnerabilities.

Instead, report vulnerabilities via:
1. GitHub Private Vulnerability Reporting on the affected repository (`Security -> Advisories -> Report a vulnerability`), or
2. Email `security@faberops.dev` with reproduction steps, affected versions, and impact.

We aim to acknowledge reports within 48 hours and provide a coordinated remediation timeline.

## Supported Versions

Security fixes are released on the latest minor release line (`v1.3.x`). Container images and OCI Helm charts are published with keyless Cosign signatures, SBOMs, and SLSA provenance attestations.
