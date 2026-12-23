# Tanmay Joddar

Backend engineer and IT undergrad (B.E IT) . 
I build systems that sit at the intersection of backend infrastructure, Web3, and AI — things that are useful to run in production, not just impressive in a demo.

Currently contributing to [GreedyBear](https://github.com/intelowlproject/GreedyBear) under The Honeynet Project. GSoC 2026 applicant (Project #6 — Injection/Event Collector API).

---

### Projects

**[HookPrism](https://github.com/tanmayjoddar/hookprism)**  
Real-time webhook inspector, replay engine, and chaos testing platform for debugging event-driven backends. Captures live payloads over Socket.IO, supports `edit-then-replay` with automatic header cleanup, and runs `dual-replay` across two targets at once (like Staging vs. Production) with side-by-side status, latency, header, and body diffs. The key design decision: isolating outbound replays behind DNS-level SSRF checks that block `127.0.0.1`, private, CGNAT, and link-local IPs alongside `10s` timeouts and rate limits. Includes configurable chaos mocking (delays, status codes, random failures) and constant-time HMAC SHA-256 verification for GitHub and Stripe signatures. Stack: React 18 + Express + Java + Socket.IO + PostgreSQL (Neon) + Cloudflare Workers + Docker.

**[VigilCore](https://github.com/tanmayjoddar/vigilcore)**  
Cross-platform Linux & Windows Server monitoring, patching, and DNS/DHCP/AD auditing suite with zero external agent dependencies. Uses a bounded `ThreadPoolExecutor` (`8` workers) to cut 20-check fleet probe latency by **74.88%** (**6,147.91 ms → 1,544.41 ms**, **3.98x** speedup) and a SQLite telemetry engine (`audit_snapshots` + `incidents`) that deduplicates recurring alerts (**0 duplicate `OPEN` rows**) and auto-resolves faults with **MTTR** tracking. Key design decision: unifying native **Bash** (`systemd`, `apt`/`dnf`, `dig`, `dhcpd.leases`) and **PowerShell** (`Get-HotFix`, `Resolve-DnsName`, DHCPv4, AD/CIM) under one threshold config and dry-run-safe patch pipeline, backed by a live `/api/status` dashboard, Prometheus `/metrics` exporter, incident SOPs, and **5 passing `pytest` tests** on GitHub Actions CI. Stack: Python 3.11 + Bash + PowerShell + SQLite + Prometheus + Docker + pytest.

**[wa-agent](https://github.com/tanmayjoddar/waautomation)**  
Multi-tenant AI automation engine running background reasoning pipelines over WhatsApp Cloud API with zero external queue dependencies. Uses PostgreSQL `FOR UPDATE SKIP LOCKED` for atomic worker claims, a 3-strike circuit breaker against retry storms, and deterministic post-checks that reject ungrounded prices or prompt leaks in code before dispatch. The key design decision: at-most-once delivery via pre-send `(job_id, part_index)` indexing, so crashes resume without re-running the LLM or duplicating customer messages. Hardened across 13 tables with 14 RLS policies, timing-safe HMAC auth, and 280 passing tests alongside a 27-case eval suite. Stack: TypeScript + PostgreSQL (Supabase) + Express + Zod + Vitest.

**[RegTriage](https://github.com/tanmayjoddar/RegTriage)**  
AI-driven regression automation agent that autonomously triages PCIe RTL simulation failures down to the root-cause source line. Ingests cocotb XML and UVM/Verilator logs, clustering duplicate failures via Jaccard signature hashing to eliminate redundant debugging. The interesting design decision: **machine-checked evidence validation** — cited source lines, quotes, and git commit SHAs are verified against git blobs before acceptance (2 retries before falling back to `unverified`), ensuring automated AI reports never hallucinate code. Hardened with 300+ tests at 92% coverage, 14 adversarial review fixes, and an append-only egress audit log. Built with Python 3.11 + Pydantic + Typer + Claude/Gemini.

**[apidrift-cli](https://github.com/tanmayjoddar/apidrift)**  
CLI tool that snapshots API response *shapes* — field names and types, never actual data — and diffs them across versions, environments, or deploys. One command catches a `userId: string → number` before it silently breaks clients at 3am. CI-native: exits with code 1 on breaking changes, so it gates deploys without extra config. Published on npm.

**[CuraBlock](https://github.com/tanmayjoddar/CuraBlock-ETHGlobal)**  
Web3 security wallet with an AI fraud detection model scanning 18 dimensions of wallet behavior, a quadratic voting DAO (voting power = √tokens staked, so whales can't dominate), and soulbound on-chain reputation stored as Base64-encoded JSON directly in the contract — no IPFS, no server dependency. The interesting design decision: `getDAOScamBoost()` feeds community-confirmed scam addresses back into the ML model's risk scoring, so the system improves with every vote. 8 production Solidity contracts on Monad Testnet. Full-stack: React + Go (Gin) + PostgreSQL + Python/scikit-learn.

**[CodeCrafter](https://github.com/tanmayjoddar/Muweb)**  
Real-time collaborative code execution platform where multiple users can edit and run code simultaneously using CRDT-based synchronization and WebSocket communication. Code runs inside isolated Docker sandboxes with distributed RabbitMQ workers, Redis-backed session sync, and multi-language execution support (JS, Python, Java, C++, Go, Rust). Designed like “Google Docs for code” but with secure containerized execution, scalable worker orchestration, and production-style observability using Prometheus + Grafana.

**[FloodMesh](https://github.com/tanmayjoddar/FloodMesh-Disaster-Resilient-Messaging)**  
Disaster-resilient mesh messaging that routes over Bluetooth and Wi-Fi Direct when the internet is down. E2E encrypted, offline-first, deployed to Vercel (26 production deployments).

---

## Open Source Contributions 
-Contributed to the open-source project [GreedyBear](https://github.com/intelowlproject/GreedyBear) with multiple merged pull requests focused on bug fixes, data extraction reliability, GeoIP enrichment, IOC merging logic, and testing improvements.

### Merged Pull Requests

| PR | Contribution |
|---|---|
| [#1217](https://github.com/intelowlproject/GreedyBear/pull/1217) | Fixed Cowrie timestamp parsing using `parse_timestamp()` to ensure proper session event extraction |
| [#1178](https://github.com/intelowlproject/GreedyBear/pull/1178) | Fixed GeoIP enrichment bug by scanning all hits in `iocs_from_hits()` |
| [#1010](https://github.com/intelowlproject/GreedyBear/pull/1010) | Added sorting guard in `_update_days_seen` to prevent corrupted `days_seen` ordering |
| [#1005](https://github.com/intelowlproject/GreedyBear/pull/1005) | Added test coverage for `ClusterCommandSequences.run()` |
| [#974](https://github.com/intelowlproject/GreedyBear/pull/974) | Improved IOC merging logic using proper `first_seen` and `last_seen` semantics |
| [#933](https://github.com/intelowlproject/GreedyBear/pull/933) | Propagated `firehol_categories` correctly in `_merge_iocs` |
| [#885](https://github.com/intelowlproject/GreedyBear/pull/885) | Replaced regex-based IP validation with Python `ipaddress` standard library |

### Highlights
- 7 merged pull requests
- Contributions approved and merged by project maintainers
- Worked on cybersecurity-focused backend and enrichment pipelines
- Submitted a GSoC 2026 proposal for the Injection/Event Collector API (Project #6)

🔗 View all merged PRs:  
https://github.com/intelowlproject/GreedyBear/pulls?q=is%3Apr+is%3Amerged+author%3Atanmayjoddar

---

### Stack

**Backend** — Node.js · Python (Django · DRF · FastAPI) · Go (Gin) · PHP (Laravel)  
**Infra** — Docker · Kubernetes · AWS · Redis · RabbitMQ · GitHub Actions · Nginx  
**Web3** — Solidity · OpenZeppelin · ethers.js · IPFS · Hardhat  
**DB** — PostgreSQL · MongoDB · MySQL  

---

[Email](mailto:tanmayjoddar17@gmail.com) · [LinkedIn](https://www.linkedin.com/in/tanmay-joddar-67107427a/) · [GitHub](https://github.com/tanmayjoddar) · [Twitter](https://x.com/joddar_tan8236)
