# Contributing to ArgonMesh

We welcome technical contributions across all ArgonMesh repositories (`argonmesh-gate`, `argonmesh-proxy`, `security-index`, and protocol tooling).

## Engineering Standards

1. **Zero-Dependency Core**: Keep runtime components (`argonmesh-gate`, `argonmesh-proxy`) free of unnecessary third-party dependencies so enterprises can audit every line.
2. **Fail-Closed Cryptography & SSRF Safety**: Never accept unverified signatures, byte-length-only checks (`CWE-347`), `alg:none`, `b64:false`, or private/metadata egress targets.
3. **Tests Before Merge**: Include deterministic unit tests (including adversarial negative tests) and verify `pytest` passes cleanly before opening a PR.
4. **Written-First Workflow**: All technical reviews, RFCs, and security discussions happen asynchronously in GitHub Issues, PRs, and Discussions (zero synchronous meetings required).

## Security Vulnerabilities

Do **not** open a public Issue for security bugs. Report privately via GitHub Security Advisories (GHSA) or `security@argonmesh.com` — see `SECURITY.md`.
