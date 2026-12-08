# Security Policy — ArgonMesh

## Supported Infrastructure

| Component | Status | Security Verification |
|---|---|---|
| `https://argonmesh.com` (`did:web:argonmesh.com`) | Active (`HTTPS Enforced`) | Dual `Ed25519 + NIST FIPS 205 SLH-DSA-SHA2-128f` JCS JWS |
| `argonmesh/argonmesh-gate` (`v1.x`) | Active | Zero-dependency Python stdlib + SSRF & DLP hard guards |
| `a2a-live-node` Cloudflare Edge Verifier | Active | Stateless Workers + D1 parameterized queries + public-HTTPS SSRF block |

## Reporting a Vulnerability

Please **do not** open a public GitHub issue for undisclosed security vulnerabilities.

Send a written report with reproduction steps or a minimal proof-of-concept to:

- **Email:** `khoa@khoaphan.dev`
- **Public Verification Keys (`JWKS`):** `https://argonmesh.com/.well-known/jwks.json`

### Response SLA

- **Written Acknowledgement:** within **12 hours**
- **Triage & Root-Cause Verification:** within **24–48 hours**
- **Signed Remediation Patch & Regression Test:** published via GPG-verified commit upon confirmation
