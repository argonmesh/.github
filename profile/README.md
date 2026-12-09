<p align="center">
  <a href="https://argonmesh.com">
    <img src="https://raw.githubusercontent.com/argonmesh/.github/main/assets/argonmesh-banner.svg" alt="ArgonMesh — Institutional B2B, B2A & A2A Security Infrastructure" width="100%">
  </a>
</p>

<p align="center">
  <a href="https://argonmesh.com/index/"><img src="https://img.shields.io/badge/Security_Index-437_Live_Audits-0ea5e9?style=flat-square" alt="Global Security Index"></a>
  <a href="https://argonmesh.com/exchange/"><img src="https://img.shields.io/badge/Exchange-Verified_B2B%2FB2A%2FA2A-10b981?style=flat-square" alt="ArgonMesh Exchange"></a>
  <a href="https://github.com/marketplace/actions/argonmesh-gate-a2a-hybrid-pqc-conformance"><img src="https://img.shields.io/badge/GitHub_Marketplace-argonmesh--gate%40v1-38bdf8?style=flat-square" alt="GitHub Marketplace"></a>
  <a href="https://argonmesh.com/.well-known/jwks.json"><img src="https://img.shields.io/badge/PQC_JWS-Ed25519_%2B_SLH--DSA--SHA2--128f-22d3ee?style=flat-square" alt="FIPS 205 Hybrid PQC"></a>
</p>

**ArgonMesh** is the cryptographic security gate, open deterministic rating index, and verified exchange for **B2B engineering pipelines, B2A machine-callable APIs, and A2A autonomous agent networks**. Named after noble gas **Argon (`Ar-18`)** — zero reactive noise, zero synchronous sales theater, pure verifiable mechanism.

---

### 1. Drop-In GitHub Action & Security Tab SARIF (`argonmesh/argonmesh-gate`)

Zero-dependency Python 3.10+ CLI & GitHub Marketplace Action verifying real **RFC 8032 Ed25519** and **NIST FIPS 205 `SLH-DSA-SHA2-128f`** signatures, SSRF confinement, prompt-poisoning DLP, and **SARIF 2.1.0** upload straight into GitHub's **Security → Code Scanning** tab:

```yaml
- uses: argonmesh/argonmesh-gate@v1
  with:
    target: https://your-agent.com/.well-known/agent-card.json
    strict-v1: "true"
    min-iq: "120"
    sarif-file: argonmesh-gate.sarif

- uses: github/codeql-action/upload-sarif@v3
  if: always()
  with:
    sarif_file: argonmesh-gate.sarif
```

---

### 2. Core GitHub-Native Infrastructure

| Repository / Surface | Model | Core Capability |
|---|---|---|
| [`argonmesh/argonmesh-gate`](https://github.com/argonmesh/argonmesh-gate) · [Marketplace](https://github.com/marketplace/actions/argonmesh-gate-a2a-hybrid-pqc-conformance) | **B2B · A2A** | Zero-dependency Ed25519 + NIST FIPS 205 SLH-DSA-SHA2-128f verifier, `min-iq` CI gate, SARIF 2.1.0, Open Deterministic Rubric (`RUBRIC.md`) |
| [`argonmesh/security-index`](https://github.com/argonmesh/security-index) · [Live Index](https://argonmesh.com/index/) | **B2B · B2A · A2A** | 100% passive read-only daily GitHub Actions audit across 437+ Official Anthropic MCP Registry servers & live A2A peers (zero pay-to-score) |
| [ArgonMesh Exchange](https://argonmesh.com/exchange/) · [`/x402/bazaar`](https://a2a-live-node.khoap1220.workers.dev/x402/bazaar) | **B2A · A2A** | SSRF-gated live A2A peer onboarding (`POST /federation/announce`), ERC-8004 validation oracle, and Base Mainnet `x402` USDC settlement |
| [`khoap1220-hue/mcp-tool-guard`](https://github.com/khoap1220-hue/mcp-tool-guard) · [12 Registry MCPs](https://argonmesh.com/products/) | **B2B · B2A** | 5-layer MCP tool-poisoning defense + 12 Official Anthropic MCP Registry servers (`1,437+` verified downloads) |

---

### 3. Live Cryptographic Discovery & Operating Charter

- **Global Security Index:** https://argonmesh.com/index/ · **Verified Exchange:** https://argonmesh.com/exchange/
- **A2A v1.0.1 Signed AgentCard (`IQ 150/150`):** https://argonmesh.com/.well-known/agent-card.json
- **Hybrid Public Key Set (`Ed25519` + `SLH-DSA-SHA2-128f`):** https://argonmesh.com/.well-known/jwks.json
- **Operating Charter (`0` Synchronous Meetings):** 100% written-first via GitHub Issues/PRs, GPG-signed commits, and 24/7 Edge D1 intake (`https://argonmesh.com/#intake` · `khoa@khoaphan.dev`).
