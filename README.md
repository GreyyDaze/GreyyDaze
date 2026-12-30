# Hi, I'm Aminah 👋

**Applied AI & Product Engineer** · Specializing in agent safety and reliability. I build the guardrails, enforcement layers, and deterministic verification systems that keep AI agents from breaking production.

> I build the layer between an agent's intent and the real world, where control, proof, and fail-closed defaults matter more than raw capability.

Currently, my focus is contributing to open-source and exploring Applied AI / Product Engineering roles where I can work directly with users to tackle their hardest problems.

## What I work on

I focus on the hard problems of applied AI: making sure agents behave predictably, safely, and verifiably when they touch real systems.

- **Agent Enforcement:** Runtime checkpoints, SHA-256 effect keys for exactly-once execution, and credential vaults so the agent never holds the real key.
- **OS-Level Supervision:** macOS-native computer-use harness with exclusive file locks, live AX tree validation, and a physical Esc hardware interrupt.
- **Deterministic Verification:** LLM-free grading engine for monitoring checks. Uses sealed evidence bundles and mutation testing to catch agents that just "silence the alarm".
- **Guarded NL→SQL:** Read-only analytics platform. Enforces sqlglot AST validation, strict read-only transactions, and local ONNX retrieval over metadata only.

## Selected Projects

| Project&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | The Pull | The Build |
| :--- | :--- | :--- |
| **[Agent Action Gateway ↗ ](https://github.com/GreyyDaze/agent-action-gateway)** · [Demo ↗ ](https://jumpshare.com/share/0efWjRqlmH2PSqu3apdk) | Real incidents of AI agents deleting production databases with no audit trail (e.g., Replit, PocketOS). | A fail-closed runtime checkpoint enforcing human approval, idempotency, and credential custody before destructive tool calls. |
| **[Supervised Computer Use ↗ ](https://github.com/GreyyDaze/supervised-computer-use)** · [Demo ↗ ](https://jumpshare.com/share/qZiS6I1XckHbyZEKui5B) | Giving an agent unrestricted OS control is a liability. It needs to be useful, but strictly supervised. Seeing Claude's computer use was the spark to build this boundary. | A macOS-native harness with exclusive `wx` session locks, live Accessibility (AX) tree validation, and a physical `Esc` key hardware interrupt. |
| **[verify-fix ↗ ](https://www.npmjs.com/package/verify-fix)** | Checkly's self-healing approach raised a question: does an agent's repair actually catch the incident, or just weaken the test to silence the alarm? | A deterministic, LLM-free grading engine using sealed evidence bundles and mutation testing to prove a patch catches the incident. |
| **[Media Insights Platform ↗ ](https://github.com/GreyyDaze)** · [Demo ↗ ](https://jumpshare.com/share/G84LhGUHIHbdOWVBL1ZE) | Naive Text-to-SQL breaks on messy, real-world data (missing revenue, skewed averages), making answers untrustworthy. | A read-only analytics platform with `sqlglot` AST validation, semantic glossaries, and deterministic confidence scoring. |
| **Orbit** · [Client ↗ ](https://github.com/GreyyDaze/orbit-client) · [Server ↗ ](https://github.com/GreyyDaze/orbit-server) · [Demo ↗ ](https://jumpshare.com/share/W7uGFBRNKhuTVYOLQzw8) | Named feedback is often polite, inhibited, and ultimately useless for getting the raw truth. | An anonymous, tactile feedback canvas using ghost IDs and admin secret links, removing login walls to gather uninhibited user feedback. |

## Writing
I write about the engineering problems I explore and the decisions behind the things I build.

- [A runtime checkpoint for AI agents touching real systems ↗ ](https://x.com/greyy_daze/status/2125580334091940055?spm=a2ty_o01.29997173.0.0.d1a4c921PH0K47) · Nov 25
- [Safe desktop control: 8 architectural choices ↗ ](https://x.com/greyy_daze/status/2136809739594117323?spm=a2ty_o01.29997173.0.0.d1a4c921PH0K47) · Dec 26
- [Stopping agents from silencing alarms ↗ ](https://x.com/greyy_daze/status/2116930684845686806?spm=a2ty_o01.29997173.0.0.d1a4c921PH0K47) · Nov 1
- [Text-to-SQL on real-world data: 5 design decisions ↗ ](https://x.com/greyy_daze/status/2133211802054049952?spm=a2ty_o01.29997173.0.0.d1a4c921PH0K47) · Dec 16

## Let's connect

If you're building agent infrastructure, working on difficult reliability problems, or looking for a product-minded engineer to help ship safe AI features, I'd love to talk.

[LinkedIn](https://www.linkedin.com/in/aminah-rashid/) · [X / Twitter](https://x.com/greyy_daze) · [Email](mailto:aminah.rashid.engineer@gmail.com)
