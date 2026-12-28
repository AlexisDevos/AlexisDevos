# Alexis Devos — Full-Stack & AI Systems Engineer

I build **production full-stack products, reliable AI systems, and native developer tools** — from PostgreSQL isolation and Rust backend services to React interfaces, native macOS/Swift audio pipelines, and Linux production operations.

Self-taught. Based in Paris. Designed, built, and operated **[Astrée](https://astree.online)** (multi-tenant AI document platform for legal teams) and **[Murmure](https://github.com/AlexisDevos/murmure)** (native Swift + Rust + Metal 2 voice dictation & companion deck).

📍 Paris · 🟢 **Open to full-time Full-Stack / AI / Forward Deployed Engineer roles** (Paris, hybrid or remote) · 🇫🇷 🇬🇧

[LinkedIn](https://www.linkedin.com/in/alexis4astree/) · [astree.online](https://astree.online)

---

## Featured Work

### [Murmure + ConsoleDeck](https://github.com/AlexisDevos/murmure) — Native macOS Voice Dictation, Metal 2 Engine & Tablet Companion · *Apache-2.0*

Swift · Rust · Metal 2 · CoreAudio · whisper.cpp · Android (Java) · Bluetooth HID

- **6.37 MiB cold idle RAM · 0.008% idle CPU · 0 background helpers** — native macOS 15+ menu-bar app with zero Electron, zero Tauri, and zero non-system dylibs.
- **Lock-free Rust audio core** (`2.15 ns/frame` p50 ring buffer over CoreAudio AUHAL), 100% offline local Whisper + BYOK cloud providers (Groq, OpenAI, Mistral EU, Deepgram), hands-free MCP desktop agent (Skydive), screen capture, and Apple Vision OCR.
- **60 fps Metal 2 visual companions** + standalone browser **Web Pack Studio** for custom `.murmurepack` themes.
- **ConsoleDeck Android tablet companion (`companion/consoledeck`)**: native Java launcher with Bluetooth HID trackpad/keyboard, remote Mac & tablet dictation, and live multi-agent desk monitor backed by local Swift & Python Mac bridges.

### [Astrée](https://github.com/AlexisDevos/astree-case-study) — AI Document Intelligence SaaS for Law Firms · *case study (private code)*

TypeScript · Next.js 16 · React 19 · PostgreSQL 16 (RLS + pgvector) · Redis/BullMQ · Rust

- Multi-tenant production SaaS (`178` API routes, `134` migrations, `1,092` test files including `41` Playwright E2E specs, `28` BullMQ worker job types).
- Real customer integrations: **Gmail**, **Google Drive** (OAuth + push webhooks), **Microsoft 365 Graph** (Outlook Mail + bidirectional Calendar), **IMAP**, and HMAC/OTP-protected client document collection.
- Application-level **AES-256-GCM / HKDF** encryption bound to `(tenant, field, record)`, PostgreSQL **Row-Level Security**, `11` **promptfoo** LLM regression & prompt-injection suites, and a standalone **Rust auth sidecar (`astree-auth`)** deployed in production (OAuth 2.1, WebAuthn passkeys, 2FA TOTP).

### Astrée MJPM & Rust Core *(private)* — Regulated Legal-Financial & HDS Architecture

Rust (Axum 0.8, SQLx 0.9, utoipa 6) · React 19 · Vite · TanStack Query · PostgreSQL 16

- `31` domain crates (`#![forbid(unsafe_code)]`, `unwrap_used = deny`) with end-to-end OpenAPI 3.1 typed clients (`openapi-fetch`), integer-cent accounting (`i64`), SEPA `pain.001` XSD validation with 4-eyes IBAN anti-fraud, isolated HDS health vault (separate PG pools, zero cross-schema joins), Typst + veraPDF PDF/A-2b generation, and network-isolated OCR workers.

### [DeepSeek Harness Integrations](https://github.com/AlexisDevos/deepseek-harness-integrations) — Protocol Provider & SDK Session Lifecycle · *MIT*

TypeScript · Effect-TS · JSON-RPC

- Native DeepSeek Harness provider for **T3 Code** (`DshAdapter`, `DshRuntime`, single-flight subprocess lifecycle, reference-counted runtimes, serial event fiber, integration tests against a real scripted subprocess).
- Wire protocol implementation of `session/cancel` and `session/close` for the DeepSeek Harness SDK (`107/107` tests green).

### [dsh-remote-vps](https://github.com/AlexisDevos/dsh-remote-vps) — Hardened Remote File & Exec Daemon · *MIT (archived)*

Rust · gRPC / Protobuf · systemd · SSH

- Loopback-only gRPC daemon (`0 unwrap()`, path traversal & symlink confinement, explicit `Exec` allowlist, sandboxed `systemd` unit) for safe remote server operations over SSH tunnels.

---

## Open Source

- **[Command Code #371](https://github.com/CommandCodeAI/command-code/issues/371)** — diagnosed an MCP process leak (60 orphaned Python MCP servers, 1.52 GB RAM) traced to `detached: true` + `.unref()`. Confirmed by maintainers and fixed upstream (`SIGINT`/`SIGTERM`/`SIGHUP` shutdown).
- **[T3 Code #7331](https://github.com/pingdotgg/t3code/issues/7331)** — designed and implemented a native DeepSeek Harness provider ([code](https://github.com/AlexisDevos/deepseek-harness-integrations/tree/main/t3code-dsh-provider)).
- **[DeepSeek Harness #2888](https://github.com/deepseek-ai/deepseek-harness/discussions/2888)** — specified and implemented SDK `session/cancel` & `session/close` lifecycle methods ([code](https://github.com/AlexisDevos/deepseek-harness-integrations/tree/main/dsh-sdk-session-lifecycle)).

---

## Engineering Approach

- **Invariants in code, not docs:** database-enforced tenant isolation (PostgreSQL RLS), typed end-to-end API contracts (OpenAPI 3.1 / JSON Schema), fail-closed startup checks for encryption keys and external endpoints.
- **Observable & testable AI:** deterministic tools over closed catalogs, word-for-word citation grounding, automated LLM regression & prompt-injection evals (`promptfoo`), and hard cost/rate limits.
- **Pragmatic production operations:** reproducible Docker Compose & hardened `systemd` deployments, pre-migration encrypted backups with rollback tags, PII-scrubbed Sentry, Prometheus metrics, and Grafana/Loki dashboards.

---

## Stack

**Languages:** TypeScript · Rust · Swift · Python · SQL · Java (Android)
**Frontend & Desktop:** React 19 · Next.js · Vite · Tailwind CSS · TanStack Router & Query · Metal 2 · CoreAudio · Tauri
**Backend & Data:** Node.js · Axum · SQLx · Prisma · PostgreSQL 16 (RLS, pgvector) · Redis / BullMQ · gRPC / Protobuf · OpenAPI 3.1
**AI & Integrations:** LLM tool calling · RAG & citation grounding · promptfoo evals · MCP · whisper.cpp · OAuth 2.1 / WebAuthn · Gmail / Google Drive / Microsoft 365 Graph / IMAP / Stripe / SEPA
**Infra & Ops:** Linux · Docker Compose · Nginx · systemd · Sentry · OpenTelemetry · Prometheus · Grafana / Loki

---

*Commercial Astrée repositories are private — happy to walk through architecture and code live. [Reach out on LinkedIn](https://www.linkedin.com/in/alexis4astree/).*
