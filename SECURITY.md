# Security Policy — ArgonMesh

## Supported Infrastructure

| Component | Status | Security Verification |
|---|---|---|
| `https://argonmesh.com` (`did:web:argonmesh.com`) | Active (`HTTPS Enforced`) | Dual `Ed25519 + NIST FIPS 205 SLH-DSA-SHA2-128f` JCS JWS |
| `argonmesh/argonmesh-gate` (`v1.2.0+` / `@v1`) | Active (GitHub Marketplace) | Pure-Python RFC 8032 Ed25519 + NIST FIPS 205 SLH-DSA-SHA2-128f + SARIF 2.1.0 + SSRF/DLP guards |
| `argonmesh/security-index` | Active (`100%` Passive Read-Only) | Daily GitHub Actions public metadata audit (zero probing / zero pay-to-score) |
| `a2a-live-node` Cloudflare Edge Verifier | Active | Stateless Workers + WebCrypto Ed25519 + D1 parameterized queries + public-HTTPS SSRF block |

## Reporting a Vulnerability

Please **do not** open a public GitHub issue for undisclosed security vulnerabilities.

### Preferred Channels
1. **GitHub Private Vulnerability Reporting (GHSA — Encrypted on GitHub):**
   Use the **"Report a vulnerability"** button under the **Security** tab of the affected repository (e.g., `https://github.com/argonmesh/argonmesh-gate/security/advisories/new`).
2. **Written Security Email:** `khoa@khoaphan.dev`
3. **Public Cryptographic Keys (`JWKS`):** `https://argonmesh.com/.well-known/jwks.json`

### Response SLA
- **Written Acknowledgement:** within **12 hours**
- **Triage & Root-Cause Verification:** within **24–48 hours**
- **Signed Remediation Patch & Regression Test:** published via GPG-verified commit (`VALID`) and GitHub Security Advisory upon confirmation

## Security Acknowledgments (Hall of Fame)

We publicly credit researchers who responsibly disclose valid security issues:

| Date | Researcher | Finding | Remediation |
|---|---|---|---|
| `2026-12-09` | **Independent Security Researcher (anonymous per researcher preference)** | `CWE-347` — `argonmesh-gate v1.0.0` checked signature byte lengths without cryptographic verification | Fixed in `v1.1.0` (`4c1f13c`, `5.7h` turnaround) with pure-Python RFC 8032 Ed25519 + NIST FIPS 205 SLH-DSA-SHA2-128f verification |
