# Hi, I'm Aminah 👋

**Applied AI & Product Engineer** · Specializing in agent safety and reliability. I build the guardrails, enforcement layers, and deterministic verification systems that keep AI agents from breaking production.

> I build the layer between an agent's intent and the real world, where control, proof, and fail-closed defaults matter more than raw capability.

Currently, my focus is contributing to open-source and exploring Applied AI / Product Engineering roles where I can work directly with users to tackle their hardest problems.

## What I work on

I focus on the hard problems of applied AI: making sure agents behave predictably, safely, and verifiably when they touch real systems.

- **Agent Enforcement & Idempotency:** Designed a runtime checkpoint gateway to prevent destructive agent actions. Implemented SHA-256 effect keys for exactly-once execution, credential placeholder vaults, MCP tool pinning, and AST-based wiring audits to prevent provider bypass. *(Inspired by real production database deletions).*
- **OS-Level Agent Supervision:** Built a macOS-native computer-use harness from scratch, avoiding vendored black boxes. Features exclusive file-based session locks (`wx`), live Accessibility (AX) tree reference validation to prevent stale clicks, a deterministic safety gate (deny/ask/run modes), and a physical `Esc` key hardware interrupt for immediate revocation.
- **Deterministic Verification & Mutation Testing:** Created an LLM-free grading engine for self-healing monitoring checks. Uses SHA-256 sealed evidence bundles, traffic-shaping scene proxies (replay/inject modes), and mutant kill-rate adequacy scoring (threshold ≥ 0.7) to catch agents that "silence the alarm" instead of fixing the bug.
- **Guarded NL→SQL & Analytics:** Engineered a read-only analytics platform designed for messy, real-world data. Enforces `sqlglot` AST validation (allow-listed nodes, depth caps, injected `LIMIT`s), strict read-only transactions with statement timeouts, and local ONNX/pgvector retrieval strictly over metadata schemas (no user data in embeddings).

## Selected Projects

| Project | The Pull & The Build |
| :--- | :--- |
| **[Agent Action Gateway](https://github.com/GreyyDaze/agent-action-gateway)** · [Demo](https://jumpshare.com/share/0efWjRqlmH2PSqu3apdk) | **The Pull:** Real incidents of AI agents deleting production databases with no audit trail (e.g., Replit, PocketOS).<br>**The Build:** A fail-closed runtime checkpoint that enforces human approval, SHA-256 idempotency, and credential custody before any destructive tool call executes. |
| **[Supervised Computer Use](https://github.com/GreyyDaze/supervised-computer-use)** · [Demo](https://jumpshare.com/share/qZiS6I1XckHbyZEKui5B) | **The Pull:** Giving an agent unrestricted OS control is a liability. It needs to be useful, but strictly supervised. Seeing Claude's computer use was the spark that made me build this boundary from scratch.<br>**The Build:** A macOS-native harness built from scratch, featuring exclusive file-based session locks, live Accessibility (AX) tree validation, and a physical `Esc` key hardware kill-switch. |
| **[verify-fix](https://www.npmjs.com/package/verify-fix)** | **The Pull:** Checkly's self-healing approach raised a question: does an agent's repair actually catch the incident, or just weaken the test to silence the alarm?<br>**The Build:** A deterministic, LLM-free grading engine that uses sealed evidence bundles and mutation testing to prove a patch actually catches the incident. |
| **[Media Insights Platform](https://github.com/GreyyDaze)** · [Demo](https://jumpshare.com/share/G84LhGUHIHbdOWVBL1ZE) | **The Pull:** Naive Text-to-SQL breaks on messy, real-world data (missing revenue, skewed averages), making answers untrustworthy.<br>**The Build:** A read-only analytics platform with `sqlglot` AST validation, semantic glossaries, and deterministic confidence scoring so users can inspect and trust the exact SQL run. |
| **Orbit** · [Orbit Client](https://github.com/GreyyDaze/orbit-client) · [Orbit Server](https://github.com/GreyyDaze/orbit-server) · [Demo](https://jumpshare.com/share/W7uGFBRNKhuTVYOLQzw8) | **The Pull:** Named feedback is often polite, inhibited, and ultimately useless for getting the raw truth.<br>**The Build:** An anonymous, tactile feedback canvas using ghost IDs and admin secret links, removing login walls to gather uninhibited user feedback. |

## Writing & Sharing

I enjoy sharing what I learn and writing about the engineering problems I've explored. I also like discussing the ideas and decisions behind the things I build.

### Recent Threads

- **A runtime checkpoint for AI agents touching real systems:** How to enforce control, proof, and idempotency before an agent can execute destructive tool calls. ([Read on X](https://x.com/greyy_daze/status/2125580334091940055))
- **Safe desktop control:** 8 architectural choices for building a supervised, fail-closed macOS agent harness from scratch. ([Read on X](https://x.com/greyy_daze/status/2136809739594117323))
- **Stopping agents from silencing alarms:** A deterministic gate that grades AI bug fixes to ensure they actually fix the bug, rather than just weakening the monitoring check. ([Read on X](https://x.com/greyy_daze/status/2116930684845686806))
- **Text-to-SQL on real-world data:** 5 design decisions for handling messy data, skewed averages, and unsafe queries in analytics. ([Read on X](https://x.com/greyy_daze/status/2133211802054049952))

## Outside the code

I'm naturally curious about how systems are built and where they break. I enjoy exploring ideas that shift my perspective on software, because there's never a shortage of hard problems worth solving.

## Let's connect

If you're building agent infrastructure, working on difficult reliability problems, or looking for a product-minded engineer to help ship safe AI features, I'd love to talk.

[LinkedIn](https://www.linkedin.com/in/aminah-rashid/) · [X / Twitter](https://x.com/greyy_daze) · [GitHub](https://github.com/GreyyDaze)
