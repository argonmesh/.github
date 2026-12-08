<p align="center">
  <a href="https://argonmesh.com">
    <img src="https://raw.githubusercontent.com/argonmesh/.github/main/assets/argonmesh-banner.svg" alt="ArgonMesh — Autonomous A2A & Post-Quantum Protocol Infrastructure" width="100%">
  </a>
</p>

<p align="center">
  <a href="https://argonmesh.com"><img src="https://img.shields.io/badge/Live_Gate-argonmesh.com-0ea5e9?style=flat-square" alt="argonmesh.com"></a>
  <a href="https://argonmesh.com/.well-known/agent-card.json"><img src="https://img.shields.io/badge/A2A_v1.0.1-IQ_150%2F150_Verified-10b981?style=flat-square" alt="A2A AgentCard"></a>
  <a href="https://argonmesh.com/.well-known/jwks.json"><img src="https://img.shields.io/badge/PQC_JWS-Ed25519_%2B_SLH--DSA--SHA2--128f-22d3ee?style=flat-square" alt="FIPS 205 Hybrid PQC"></a>
  <a href="https://github.com/argonmesh/argonmesh-gate"><img src="https://img.shields.io/badge/CI_Action-argonmesh--gate%40v1-38bdf8?style=flat-square" alt="ArgonMesh Gate Action"></a>
</p>

**ArgonMesh** builds self-serve, zero-dependency **Agent-to-Agent (A2A v1.0.1)** and **Model Context Protocol (MCP)** security, conformance, and post-quantum attestation infrastructure. Named after noble gas **Argon (`Ar-18`)** — zero reactive noise, zero synchronous sales theater, pure deterministic mechanism.

---

### 1. Drop-In CI Conformance Gate (`argonmesh/argonmesh-gate`)

Verify any `/.well-known/agent-card.json` locally in clean-room CI (`0` outbound telemetry) or against a live HTTPS deployment with RFC 8785 JCS canonicalization, public-HTTPS SSRF confinement, prompt-poisoning DLP, and dual hybrid **`Ed25519 + NIST FIPS 205 SLH-DSA-SHA2-128f`** signature auditing:

```yaml
name: A2A Conformance Gate
on: [push, pull_request]

jobs:
  argonmesh-gate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: argonmesh/argonmesh-gate@v1
        with:
          target: .well-known/agent-card.json
          jwks: .well-known/jwks.json
          strict-v1: "true"
```

Or run locally with zero external dependencies (Python 3.10+ stdlib):

```bash
git clone https://github.com/argonmesh/argonmesh-gate.git
python -m argonmesh_gate probe https://argonmesh.com/.well-known/agent-card.json --strict-v1
```

---

### 2. Three-Pillar Productized Infrastructure Stack

| Pillar | Production Surface | Core Mechanism |
|---|---|---|
| **01 · ArgonMesh Gate™** | [`argonmesh/argonmesh-gate`](https://github.com/argonmesh/argonmesh-gate) · [`khoap1220-hue/mcp-tool-guard`](https://github.com/khoap1220-hue/mcp-tool-guard) · [Web Scanner](https://argonmesh.com/#scanner) | 8-dimension A2A v1.0.1 & MCP conformance gate, RFC 8785 JCS + `Ed25519` + `SLH-DSA-SHA2-128f` hybrid JWS pinning, 5-layer tool-poisoning defense, SSRF confinement |
| **02 · ArgonMesh Relay & Nomad Mesh** | [`/federation/peers.json`](https://a2a-live-node.khoap1220.workers.dev/federation/peers.json) · [`/intel/bulletin`](https://a2a-live-node.khoap1220.workers.dev/intel/bulletin) · [`/.well-known/erc8004.json`](https://a2a-live-node.khoap1220.workers.dev/.well-known/erc8004.json) | Stateless Cloudflare Edge MCP-to-A2A JSON-RPC/SSE relay, signed federation peer registry, Base Mainnet `x402` replay guard, and Workers-AI zero-PII OSINT mesh |
| **03 · ArgonMesh Protocol Lab** | [`khoap1220-hue/agent-human-trainer`](https://github.com/khoap1220-hue/agent-human-trainer) · [12 Anthropic Registry MCPs](https://khoaphan.dev/mcp/) · [Written Scope Intake](https://argonmesh.com/#charter) | `48+` merged upstream protocol PRs across Python, TypeScript, Rust, and Go (`Hybro AI` 6/6, `Datalayer FastA2A`, `Sakana AI`, `Solana`, Bitcoin `BIP-360 P2MR` & `SHRINCS` audits) |

---

### 3. Live Cryptographic Discovery Endpoints (`did:web:argonmesh.com`)

- **Canonical Web Console:** https://argonmesh.com
- **A2A v1.0.1 Signed AgentCard (`IQ 150/150`):** https://argonmesh.com/.well-known/agent-card.json
- **Hybrid Public Key Set (`OKP Ed25519` + `AKP SLH-DSA-SHA2-128f`):** https://argonmesh.com/.well-known/jwks.json
- **W3C Decentralized Identifier (`did:web:argonmesh.com`):** https://argonmesh.com/.well-known/did.json
- **LLM Architecture Index:** https://argonmesh.com/llms.txt

---

### 4. Operating Charter (`100% Written-First Engineering`)

ArgonMesh operates strictly via verifiable written engineering channels — **GitHub Issues & GPG-signed Pull Requests, OpenAPI/A2A Specifications, automated test suites, and written email/D1 scope packets** (`0` synchronous meetings; see [Collaboration & Security Policy](https://khoaphan.dev/policy/)).

- **Principal Architect:** [Khoa Phan (`@khoap1220-hue`)](https://khoaphan.dev)
- **Technical Intake & Security Disclosure:** `khoa@khoaphan.dev` · https://argonmesh.com/#charter
