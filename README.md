# Alexis Devos — AI Agent Engineer

I build **LLM agents that act on real data and real tools without going off the rails**: tool calling, approvals, evals, observability, and the guardrails that make an agent safe to put in front of a customer.

Self-taught. I designed and built **[Astrée](https://astree.online)**, a production-ready AI product for law firms, from architecture to operations.

📍 Paris · 🟢 **Open to a full-time AI agent / LLM engineer role** (Paris, hybrid or remote) · 🇫🇷 🇬🇧

[LinkedIn](https://www.linkedin.com/in/alexis4astree/) · [astree.online](https://astree.online)

---

## What I can do for your team

| | |
| --- | --- |
| **Ship agents to production** | Tool calling over a closed catalog, human approval for anything with an external effect, idempotent background jobs, retries that never replay an effect twice |
| **Make them measurable** | Prompt regression suites (promptfoo) including prompt injection hidden in documents and citation grounding; evals on a synthetic customer; LLM cost tracking with a hard stop |
| **Make them safe** | "The model proposes, the gateway decides": untrusted content is data, never an instruction; approvals bound to one exact action; hash-chained audit log; tenant isolation with PostgreSQL row-level security |
| **Run them** | Sentry with PII scrubbing, Prometheus metrics, Grafana, runbooks, releases and rollbacks |
| **Build fast with coding agents** | I run my own development as a pipeline of parallel coding agents (Claude Code), gated by tests, model-routed code review and a merge train I designed |

## Featured work

### [Astrée](https://github.com/AlexisDevos/astree-case-study) — AI document intelligence for law firms · *production-ready*

Next.js · TypeScript · PostgreSQL · Prisma · Redis/BullMQ · LLM APIs

- Agents that triage Gmail, import Google Drive (OAuth + push webhooks), extract deadlines to the calendar and write a morning briefing, run as ~20 background job types.
- Application-level encryption of client documents, SSO and passkeys, row-level security with cross-tenant integration tests.
- 11 promptfoo regression suites; 800+ test files including Playwright end-to-end.

### [Astrée Agent](https://github.com/AlexisDevos/astree-agent-case-study) — a legal agent that cannot act alone · *functional*

Rust · Tauri 2 · TypeScript · SQLite · local models

- An always-on desktop agent: a TypeScript engine plans and proposes tool calls; a separate **Rust gateway** is the only process allowed to act (validate → classify → policy → audit → allow / ask / deny).
- Every external action needs a single-use approval bound to its exact digest; content from emails taints the turn; no effect runs without an audit record.
- Evaluated on a synthetic law firm; 45 ADRs, architecture written before code.

### [dsh-remote-vps](https://github.com/AlexisDevos/dsh-remote-vps) — remote tools for an open-source agent harness · *MIT*

Rust · gRPC/Protobuf · systemd · SSH

- Gives a coding agent read / write / grep / exec on a remote server through a hardened daemon: loopback only, SSH tunnel, exec disabled by default with an allowlist, sandboxed systemd unit.
- Versioned releases with SHA-256 verified binaries for Linux and macOS.

## How I work with coding agents

I don't just use AI to write code; I engineer the system around it. My delivery kit takes work from an approved backlog to a merged pull request:

- each task built in its own isolated worktree and database;
- targeted tests during the day, the full suite at night;
- security-sensitive changes reviewed by a stronger model, the rest in a grouped review;
- a merge train that re-verifies the exact merged tree before publishing;
- anything outside a task's scope is parked for a human, never worked around;
- cost measured per model and per task, so model routing is a measured choice.

Result: about 210 pull requests merged on Astrée in two weeks, each one through the same gates.

## Open source

- **[Command Code #371](https://github.com/CommandCodeAI/command-code/issues/371)** — found and diagnosed an MCP process leak: Python MCP servers orphaned on every closed terminal session (60 processes, 1.52 GB), traced to `detached: true` + `.unref()`. Confirmed by the maintainers and fixed in the next release (MCP servers now shut down on `SIGINT`/`SIGTERM`/`SIGHUP`).
- **[T3 Code #7331](https://github.com/pingdotgg/t3code/issues/7331)** — designed and prototyped a DeepSeek Harness provider (driver, adapter, JSON-RPC runtime, streaming, model discovery), [code here](https://github.com/AlexisDevos/deepseek-harness-integrations/tree/main/t3code-dsh-provider); backed by 40 community members on the issue and 37 upvotes on the follow-up discussion.
- **[DeepSeek Harness #2888](https://github.com/deepseek-ai/deepseek-harness/discussions/2888)** — specified and implemented the SDK session lifecycle (`session/cancel`, `session/close`), 107/107 tests, lint and typecheck green, [code here](https://github.com/AlexisDevos/deepseek-harness-integrations/tree/main/dsh-sdk-session-lifecycle).

## Stack

**Languages:** TypeScript · Rust · Python · SQL
**AI:** LLM APIs (Anthropic, OpenAI-compatible) · tool calling · MCP · RAG · promptfoo evals · prompt-injection defense
**Backend:** Next.js · Node.js · PostgreSQL · Prisma · Redis/BullMQ · gRPC
**Desktop & infra:** Tauri · Docker · Linux/systemd · Sentry · Prometheus · Grafana · GitHub Actions

---

*Most of my code lives in private repositories (Astrée is a commercial product). I'm happy to walk you through it live — [send me a message](https://www.linkedin.com/in/alexis4astree/).*
