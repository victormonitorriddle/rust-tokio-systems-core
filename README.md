# Rust Tokio Systems Core

[![Skills Registry](https://img.shields.io/badge/Skills_Registry-victormonitorriddle%2Frust-tokio-systems-core-0A66C2?logo=github)](https://skills.sh/victormonitorriddle/rust-tokio-systems-core)
[![Agent Skills Spec](https://img.shields.io/badge/Agent_Skills-v1.12-blue)](https://skills.sh/victormonitorriddle/rust-tokio-systems-core)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Agents](https://img.shields.io/badge/Agents-Claude_Code_%7C_Cursor_%7C_Codex_%7C_Windsurf-6E56CF)](https://skills.sh/victormonitorriddle/rust-tokio-systems-core)

Production-ready AI coding agent skills for **Rust Tokio Systems Core** (`rust`, `rust-kit`, `tokio`, `axum`, `cpp`, `java`, `python`), featuring deterministic workspace baseline diagnostics, architecture boundary rules, and pre-release verification checklists.

## Quick Install & Baseline Verification

Install any skill with the [`skills`](https://www.npmjs.com/package/skills) CLI and run the bundled workspace baseline inspector:

```bash
npx -y skills add victormonitorriddle/rust-tokio-systems-core@rust -y
node .agents/skills/rust/scripts/check-rust.mjs --json
```

Or install the complete repository pack:

```bash
npx -y skills add victormonitorriddle/rust-tokio-systems-core -y
node .agents/skills/rust/scripts/check-rust.mjs --json
```

## Included Skills (7)

| # | Skill | Domain | Diagnostic Script | Install Command | Summary |
| ---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **[`rust`](./skills/rust/SKILL.md)** | Memory-Safe Systems Backend Languages | [`check-rust.mjs`](./skills/rust/scripts/check-rust.mjs) | `npx -y skills add victormonitorriddle/rust-tokio-systems-core@rust -y` | Production Rust backend engineering covering panic-free boundary parsing, validated newtype domain invariants, chec... |
| 2 | **[`rust-kit`](./skills/rust-kit/SKILL.md)** | Systems & Async Rust | [`check-rust-kit.mjs`](./skills/rust-kit/scripts/check-rust-kit.mjs) | `npx -y skills add victormonitorriddle/rust-tokio-systems-core@rust-kit -y` | Production async Rust service kit implementing backpressured `tokio::sync::mpsc` worker pools, `Semaphore` concurre... |
| 3 | **[`tokio`](./skills/tokio/SKILL.md)** | Rust Backend | [`check-tokio.mjs`](./skills/tokio/scripts/check-tokio.mjs) | `npx -y skills add victormonitorriddle/rust-tokio-systems-core@tokio -y` | Production Rust async backend architecture with Tokio covering `JoinSet` task ownership, `Semaphore` concurrency ba... |
| 4 | **[`axum`](./skills/axum/SKILL.md)** | Rust Web Frameworks | [`check-axum.mjs`](./skills/axum/scripts/check-axum.mjs) | `npx -y skills add victormonitorriddle/rust-tokio-systems-core@axum -y` | Production Rust Axum 0.8 HTTP service engineering covering `Arc<AppState>` extractors, `tower::ServiceBuilder` body... |
| 5 | **[`cpp`](./skills/cpp/SKILL.md)** | High-Performance Systems Languages | [`check-cpp.mjs`](./skills/cpp/scripts/check-cpp.mjs) | `npx -y skills add victormonitorriddle/rust-tokio-systems-core@cpp -y` | Production modern C++20 backend systems engineering covering RAII resource lifetime safety, `std::span` non-owning ... |
| 6 | **[`java`](./skills/java/SKILL.md)** | JVM Backend Languages | [`check-java.mjs`](./skills/java/scripts/check-java.mjs) | `npx -y skills add victormonitorriddle/rust-tokio-systems-core@java -y` | Production Java 21 LTS backend engineering covering virtual-thread fanout with semaphore backpressure, ReentrantLoc... |
| 7 | **[`python`](./skills/python/SKILL.md)** | Python Backend Engineering | [`check-python.mjs`](./skills/python/scripts/check-python.mjs) | `npx -y skills add victormonitorriddle/rust-tokio-systems-core@python -y` | Production Python 3.12+ backend architecture covering structured `asyncio.TaskGroup` concurrency, `asyncio.timeout`... |

## Workspace Diagnostics

Each skill includes a read-only Node.js ESM workspace inspector under `skills/<slug>/scripts/check-<slug>.mjs` supporting `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node skills/rust/scripts/check-rust.mjs --json
node skills/rust/scripts/check-rust.mjs --schema
```

## License

MIT License — see [LICENSE](./LICENSE) for details.
