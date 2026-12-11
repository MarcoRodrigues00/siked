# 🕸️ siked

[![CI](https://github.com/MarcoRodrigues00/siked/actions/workflows/ci.yml/badge.svg)](https://github.com/MarcoRodrigues00/siked/actions/workflows/ci.yml)
[![Security gates](https://github.com/MarcoRodrigues00/siked/actions/workflows/security-gates.yml/badge.svg)](https://github.com/MarcoRodrigues00/siked/actions/workflows/security-gates.yml)

🇧🇷 [Versão em português](README.pt-BR.md)

> *"Thought it was an easy target? Sike. You walked into the trap."*

**siked** is a **real, secure web app** that deliberately exposes **invisible decoys** (low-interaction honeypots and honeytokens). A legitimate user never reaches a decoy, so every touch is adversary activity. Each event is **captured → normalized → correlated by deterministic rules → mapped to MITRE ATT&CK (Adversarial Tactics, Techniques, and Common Knowledge) → shown on a live WebSocket dashboard**. The same repo runs a **DevSecOps (Development, Security and Operations) pipeline** with security gates on every push and pull request.

**In one line:** I build a secure app, automate security in the pipeline and detect whoever tries to attack it, in real time. Half Blue Team, half DevSecOps.

The `d` stands for *daemon* (`sshd`, `httpd`): `siked` is the process listening for whoever knocks on the wrong door.

![SOC console with live alerts mapped to MITRE ATT&CK](docs/img/soc-console.png)

*SOC (Security Operations Center) console during a local traffic-generator run: 12 alerts across 4 ATT&CK techniques, each with a suggested MITRE D3FEND countermeasure.*

## What this demonstrates

| Skill | Where to look |
|---|---|
| Detection engineering mapped to MITRE ATT&CK | [`detection/`](detection/), [`mappings/`](mappings/) |
| Deception (honeypots, honeytokens) | [`deception/`](deception/) |
| Secure coding (Helmet, Zod, rate limiting, body cap, no stack traces) | [`app/`](app/) |
| Network containment and hardened containers | [`docker-compose.yml`](docker-compose.yml), [`docs/CONTAINMENT.md`](docs/CONTAINMENT.md) |
| Tamper-evident evidence (SHA-256 hash chain) | [`ingest/`](ingest/) |
| DevSecOps security gates in CI (Continuous Integration) | [`.github/workflows/`](.github/workflows/), [`security/`](security/) |

## Architecture (multi-service, network-contained)

```
┌──────── siked_edge (exposed in the demo) ────────┐      ┌──── siked_mgmt ────┐
│  app (real, secure)   deception (decoys)         │      │  dashboard (SOC UI) │
└───────────────┬──────────────────────────────────┘      └──────────▲──────────┘
                │ POST /events (single authenticated channel)        │ WS push
┌───────────────▼──────── siked_core (internal: no egress) ──────────┴──────────┐
│  ingest → [Redis bus] → detection → dashboard    + redis  + ollama (opt-in)   │
│  store: append-only JSONL (chained SHA-256) + SQLite index                    │
└───────────────────────────────────────────────────────────────────────────────┘
```

- **Isolation:** the `siked_core` network is `internal: true`, with no route to the internet. The edge talks to the core through one channel (`POST /events`), authenticated by a token compared in constant time. See [`docs/CONTAINMENT.md`](docs/CONTAINMENT.md).
- **Chain of custody:** every event goes into an append-only JSONL (JSON Lines) file with a chained SHA-256 hash. Tampering with one line breaks the chain, and `/custody/verify` points to where.
- **Deterministic detection:** declarative YAML signatures (Sigma/Suricata style) plus time-window correlation. AI, when enabled, only enriches an alert; it never decides.
- **Hardened containers:** every service runs as non-root; edge-facing services (app and decoys) and Redis use a read-only filesystem; long-running services have a HEALTHCHECK; runtime images use Node 22 LTS (Long-Term Support) without npm or devDependencies.

Decisions and trade-offs live in the ADRs (Architecture Decision Records) in [`docs/adr/`](docs/adr/README.md).

## Status

| Sprint | Deliverable | Status |
|---|---|---|
| 0 | Secure app (Helmet, Zod, rate limiting, body cap, errors without stack traces) and tested network containment | ✅ |
| 1 | Decoys (`/admin`, `/.env`, `/api/v1/keys`, `/backup.zip`, `/phpmyadmin` and any unknown route), honeytokens, ingest with secret sanitization and SHA-256 custody | ✅ |
| 2 | Detection engine (signatures and correlation), ATT&CK mapping, WebSocket dashboard and traffic generator | ✅ |
| 3 | CI pipeline and security gates | ✅ |
| 3 | 10 planted vulnerabilities to prove each gate catches its own | ⏳ |
| 4 | Simulated response (D3FEND and SOAR, Security Orchestration, Automation and Response), local AI enrichment and coverage matrix | ⏳ |

Techniques detected today: **T1595** Active Scanning, **T1190** Exploit Public-Facing Application (SQLi, path traversal, LFI, command injection), **T1110** Brute Force and **T1078** Valid Accounts (honeytoken use). MTTD (Mean Time to Detect) is measured on every alert.

## DevSecOps pipeline

Two workflows run on every push and pull request. Any red gate fails the pipeline.

| Gate | Tool | What it blocks | Config |
|---|---|---|---|
| Tests | Vitest + supertest | functional and security regressions (headers, 413, 400, no stack traces) | [`ci.yml`](.github/workflows/ci.yml) |
| Secrets | Gitleaks | credentials in the code or anywhere in git history | [`security/gitleaks`](security/gitleaks/gitleaks.toml) |
| SAST (Static Application Security Testing) | Semgrep | OWASP (Open Worldwide Application Security Project) Top 10, JS/TS/Node rules and 4 custom rules (stack trace in response, template-built SQL, `exec`, `eval`) | [`security/semgrep`](security/semgrep/siked.yml) |
| Dependencies | Trivy fs + `npm audit` | high/critical CVEs (Common Vulnerabilities and Exposures) with a fix available | [`security-gates.yml`](.github/workflows/security-gates.yml) |
| Images | Trivy image | high/critical CVEs in the 6 service images | [`security-gates.yml`](.github/workflows/security-gates.yml) |
| Dockerfile and CI | Hadolint + Checkov | Dockerfile anti-patterns and insecure workflows | [`security/hadolint`](security/hadolint/hadolint.yaml), [`security/checkov`](security/checkov/config.yaml) |

The pipeline follows its own rules: actions pinned by SHA, tools pinned with verified SHA-256 checksums, `permissions: contents: read` and checkout without persisted credentials. When a gate fails, each finding becomes a PR annotation with file and line.

Gitleaks only allows, by exact regex, the fake honeytoken and one synthetic JWT (JSON Web Token) used in a test. A real AWS key with the same format still fails the build. Semgrep and Checkov exceptions live in the code, with a justification.

## Tests

69 automated tests:

| Service | Tests | What they cover |
|---|---|---|
| `ingest` | 23 | normalization, secret/PII (Personally Identifiable Information) sanitization, chain of custody and authenticated endpoint |
| `detection` | 14 | signatures, correlation and engine invariants |
| `deception` | 13 | decoys, honeytokens and event emission |
| `app` | 9 | security headers, body limit, validation and errors without stack traces |
| `traffic-generator` | 6 | scenarios and target guardrail |
| `shared` | 4 | canonical event schema |

```bash
cd ingest && npm ci && npm test     # same command in each service
```

## Run the demo

```bash
cp .env.example .env                                 # change INGEST_TOKEN
docker compose up --build                            # app, decoys, ingest, detection, dashboard and redis
docker compose --profile demo up traffic-generator   # fires the synthetic attack scenarios
# SOC console: http://localhost:8080
```

## Frameworks

- **MITRE ATT&CK:** every detection mapped to tactic and technique (T1595, T1190, T1110, T1078).
- **MITRE Engage:** adversary engagement and deception (expose → elicit → collect).
- **MITRE D3FEND (Detection, Denial, and Disruption Framework Empowering Network Defense):** a suggested countermeasure on every alert, tying detection to response.
- **OWASP:** Honeypot Project and Top 10.
- **NIST (National Institute of Standards and Technology) SP 800-53 Rev. 5:** controls SI-4, RA-5, CM-6 and the AU family.
- **The Honeynet Project:** the classic honeypot reference.

## Ethics

Low-interaction decoys only. Nothing is exposed to the public internet, no decoy holds a real secret, and the traffic generator has a guardrail that only allows targeting the local, isolated siked.

## Docs

[ADRs](docs/adr/README.md) · [Containment](docs/CONTAINMENT.md) · [Sprints](docs/SPRINTS.md) · [Architecture plan](docs/PLANO.md)

---

Built by **Marco Rodrigues** · [github.com/MarcoRodrigues00](https://github.com/MarcoRodrigues00) · CompTIA Security+ · [MIT License](LICENSE)
