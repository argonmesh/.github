<p align="center">
  <a href="https://argonmesh.com">
    <picture>
      <source media="(prefers-color-scheme: light)" srcset="https://argonmesh.com/assets/logo-wordmark-light.svg">
      <source media="(prefers-color-scheme: dark)" srcset="https://argonmesh.com/assets/logo-wordmark-dark.svg">
      <img src="https://argonmesh.com/assets/logo-wordmark-dark.svg" alt="ArgonMesh — The Safety Lock for Every AI Agent" height="58">
    </picture>
  </a>
</p>

<h3 align="center">The safety lock for every AI agent — <strong>Guard · Index · Shield</strong>.</h3>

<p align="center">
  <a href="https://argonmesh.com/index/a2a/"><img src="https://img.shields.io/badge/A2A_Leaderboard-130_External_(0_PQC_Penalty)-10b981?style=flat-square" alt="External A2A Leaderboard"></a>
  <a href="https://argonmesh.com/index/all/"><img src="https://img.shields.io/badge/Security_Index-717_Live_Cards-0ea5e9?style=flat-square" alt="717 Live Security Report Cards"></a>
  <a href="https://github.com/marketplace/actions/argonmesh-gate-a2a-hybrid-pqc-conformance"><img src="https://img.shields.io/badge/GitHub_Action-argonmesh--gate%40v1-38bdf8?style=flat-square" alt="GitHub Marketplace"></a>
  <a href="https://argonmesh.com/security/#top10-audit-program"><img src="https://img.shields.io/badge/Top_10_Award-6--Gate_Opt--In_Audit-f59e0b?style=flat-square" alt="Top 10 Hard-Gated Deep Audit"></a>
</p>

Before a tool leaks your API keys, silently mutates after install, or drains your wallet in a retry loop — ArgonMesh gives **enterprises, AI agents, and vibe-coders** deterministic, offline-verifiable safety in under a minute.

---

### One Brand, Three Products

| Product | Repo | What It Does For You |
|---|---|---|
| **1. Guard** *(Free)* | [`argonmesh/mcp-tool-guard`](https://github.com/argonmesh/mcp-tool-guard) | Offline `.mcp.json` & tool-poisoning scanner (`pip install argonmesh-mcp-guard`). Catches leaked keys, hidden instructions & rug-pull drift with zero bytes uploaded. |
| **2. Index** *(Free)* | [`argonmesh/security-index`](https://github.com/argonmesh/security-index) · [Live Cards](https://argonmesh.com/index/all/) | **717 passive public report cards** (`585` MCP + `132` A2A), **copy-paste Fix Kits**, static SVG badges, machine-readable [`leaderboard.json`](https://argonmesh.com/index/a2a/leaderboard.json), and **130 ranked external A2A endpoints** (first-party excluded; zero PQC penalty). |
| **3. Shield** | [`argonmesh/argonmesh-gate`](https://github.com/argonmesh/argonmesh-gate) · [`argonmesh/argonmesh-proxy`](https://github.com/argonmesh/argonmesh-proxy) | Zero-dependency CI Gate (`SARIF 2.1.0`, `audit-mcp --harden-out`, `Ed25519` receipts/quote-lock) + self-hosted runtime spending firewall (`SQLite WAL` hard caps & refusal-loop breaker). |

---

### Fair External A2A Leaderboard & Top 10 Opt-In Deep Audit

- **Submit your A2A endpoint (30s):** [Open A2A Listing Issue](https://github.com/argonmesh/security-index/issues/new?template=add-a2a-endpoint.yml)
- **Top 10 Deep Audit Award (`1–2` free slots/month):** HackerOne-style white-box & isolated-sandbox coordinated disclosure (`A1–A8`, private GHSA, `CVSS v3.1`, unified patch diff, `90`-day window). Requires **all 6 Hard Gates** (`Rank #1–#10`, `Score >= 95/100`, JWS `signatures`, live `jwks.json`, `HSTS >= 1yr`, `M4=15/15 & M5=15/15`) + [written Opt-In Issue](https://github.com/argonmesh/security-index/issues/new?template=top10-deep-audit-optin.yml).
- **Published Third-Party Advisory:** [`Lelu-ai/lelu` `GHSA-6ghm-pvrh-jwrp`](https://github.com/Lelu-ai/lelu/security/advisories/GHSA-6ghm-pvrh-jwrp) (`Medium`, `CWE-863` — patched in `engine 0.4.11` & `lelu-mcp 0.1.11`)
- **Safe Harbor & CVD Policy:** https://argonmesh.com/security/#top10-audit-program

---

### Quick Links

- **Website:** https://argonmesh.com · **A2A Leaderboard:** https://argonmesh.com/index/a2a/ · **All 717 Reports:** https://argonmesh.com/index/all/
- **Open Rubric & Repro:** https://github.com/argonmesh/argonmesh-gate/blob/main/RUBRIC.md
- **Operating Charter:** 100% written async engineering via GitHub Issues/PRs, GPG-signed commits & `khoa@khoaphan.dev`.
