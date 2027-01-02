# Rust Tokio Systems Core

[![Skills Registry](https://img.shields.io/badge/Skills_Registry-victormonitorriddle%2Frust-tokio-systems-core-0A66C2?logo=github)](https://skills.sh/victormonitorriddle/rust-tokio-systems-core)
[![Agent Skills Spec](https://img.shields.io/badge/Agent_Skills-v1.12-blue)](https://skills.sh/victormonitorriddle/rust-tokio-systems-core)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Agents](https://img.shields.io/badge/Agents-Claude_Code_%7C_Cursor_%7C_Codex_%7C_Windsurf-6E56CF)](https://skills.sh/victormonitorriddle/rust-tokio-systems-core)

Production-ready AI coding agent skills for **Rust Tokio Systems Core** (`rust`, `rust-kit`, `tokio`, `axum`, `cpp`, `wasm`, `java`, `python`), featuring deterministic workspace baseline diagnostics, architecture boundary rules, and pre-release verification checklists.

## Quick Install & Baseline Verification

Install and verify workspace baseline in one command with the [`skills`](https://www.npmjs.com/package/skills) CLI:

```bash
npx -y skills add victormonitorriddle/rust-tokio-systems-core@rust -y && node .agents/skills/rust/scripts/check-rust.mjs --json
```

Or install the complete repository pack and run diagnostics:

```bash
npx -y skills add victormonitorriddle/rust-tokio-systems-core -y && node .agents/skills/rust/scripts/check-rust.mjs --json
npx -y skills add victormonitorriddle/rust-tokio-systems-core --skill rust --skill rust-kit -y && node .agents/skills/rust/scripts/check-rust.mjs --json
```

## Included Skills (8)

| # | Skill | Domain | Diagnostic Script | Install Command | Summary |
| ---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **[`rust`](./skills/rust/SKILL.md)** | Memory-Safe Systems Backend Languages | [`check-rust.mjs`](./skills/rust/scripts/check-rust.mjs) | `npx -y skills add victormonitorriddle/rust-tokio-systems-core@rust -y && node .agents/skills/rust/scripts/check-rust.mjs --json` | Production Rust backend engineering covering panic-free boundary parsing, validated newtype domain invariants, chec... |
| 2 | **[`rust-kit`](./skills/rust-kit/SKILL.md)** | Systems & Async Rust | [`check-rust-kit.mjs`](./skills/rust-kit/scripts/check-rust-kit.mjs) | `npx -y skills add victormonitorriddle/rust-tokio-systems-core@rust-kit -y && node .agents/skills/rust-kit/scripts/check-rust-kit.mjs --json` | Production async Rust service kit implementing backpressured `tokio::sync::mpsc` worker pools, `Semaphore` concurre... |
| 3 | **[`tokio`](./skills/tokio/SKILL.md)** | Rust Backend | [`check-tokio.mjs`](./skills/tokio/scripts/check-tokio.mjs) | `npx -y skills add victormonitorriddle/rust-tokio-systems-core@tokio -y && node .agents/skills/tokio/scripts/check-tokio.mjs --json` | Production Rust async backend architecture with Tokio covering `JoinSet` task ownership, `Semaphore` concurrency ba... |
| 4 | **[`axum`](./skills/axum/SKILL.md)** | Rust Web Frameworks | [`check-axum.mjs`](./skills/axum/scripts/check-axum.mjs) | `npx -y skills add victormonitorriddle/rust-tokio-systems-core@axum -y && node .agents/skills/axum/scripts/check-axum.mjs --json` | Production Rust Axum 0.8 HTTP service engineering covering `Arc<AppState>` extractors, `tower::ServiceBuilder` body... |
| 5 | **[`cpp`](./skills/cpp/SKILL.md)** | High-Performance Systems Languages | [`check-cpp.mjs`](./skills/cpp/scripts/check-cpp.mjs) | `npx -y skills add victormonitorriddle/rust-tokio-systems-core@cpp -y && node .agents/skills/cpp/scripts/check-cpp.mjs --json` | Production modern C++20 backend systems engineering covering RAII resource lifetime safety, `std::span` non-owning ... |
| 6 | **[`wasm`](./skills/wasm/SKILL.md)** | Web Runtime & Build Tools | [`check-wasm.mjs`](./skills/wasm/scripts/check-wasm.mjs) | `npx -y skills add victormonitorriddle/rust-tokio-systems-core@wasm -y && node .agents/skills/wasm/scripts/check-wasm.mjs --json` | Production WebAssembly modules authored in Rust with `wasm-bindgen`, zero-copy `Uint8Array` linear-memory views, ov... |
| 7 | **[`java`](./skills/java/SKILL.md)** | JVM Backend Languages | [`check-java.mjs`](./skills/java/scripts/check-java.mjs) | `npx -y skills add victormonitorriddle/rust-tokio-systems-core@java -y && node .agents/skills/java/scripts/check-java.mjs --json` | Production Java 21 LTS backend engineering covering virtual-thread fanout with semaphore backpressure, ReentrantLoc... |
| 8 | **[`python`](./skills/python/SKILL.md)** | Python Backend Engineering | [`check-python.mjs`](./skills/python/scripts/check-python.mjs) | `npx -y skills add victormonitorriddle/rust-tokio-systems-core@python -y && node .agents/skills/python/scripts/check-python.mjs --json` | Production Python 3.12+ backend architecture covering structured `asyncio.TaskGroup` concurrency, `asyncio.timeout`... |

## Workspace Diagnostics

Each skill includes a read-only Node.js ESM workspace inspector under `skills/<slug>/scripts/check-<slug>.mjs` supporting `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node skills/rust/scripts/check-rust.mjs --json
node skills/rust/scripts/check-rust.mjs --schema
```

## License

MIT License — see [LICENSE](./LICENSE) for details.
