# Memory-Safe Systems Programming in Rust, Tokio Runtime & C++ Interop

Memory-Safe Systems Programming in Rust, Tokio Runtime & C++ Interop — production Agent Skills (rust, rust-kit, tokio, axum, cpp) with zero-dependency Node.js workspace baseline diagnostics.

- **Repository**: `victormonitorriddle/rust-tokio-systems-core`
- **Skills**: 8 domain-native Agent Skills
- **Stacks**: C++20 / RAII Ownership, std::span Bounds Safety, std::stop_token & Bounded Queues (1), Java 21 LTS / Virtual Threads, Sealed Domain Types, Records & Bounded Concurrency (1), Python 3.12+ / Strict Typing, asyncio.TaskGroup, Protocols & Cancellation Safety (1), Rust / Axum 0.8 Router, Typed State, Tower Timeout/Limit Layers & IntoResponse Errors (1), Rust / Tokio Bounded MPSC, Semaphore Backpressure, CancellationToken & thiserror (1), Rust / Tokio Structured Concurrency (`JoinSet`, `Semaphore` & `CancellationToken`) (1), Rust 2021+ / Ownership Architecture, Validated Newtypes, Typed Errors & Checked Math (1), WebAssembly / Rust `wasm-bindgen`, Zero-Copy Linear Memory Buffers & Checked Bounds (1)
- **Diagnostic Runtime**: Node.js ESM built-ins only (`node:fs`, `node:path`) — zero external dependencies, zero network calls, zero subprocesses
- **License**: [MIT](./LICENSE)

## Quick Install

Install the full skill pack with the Agent Skills CLI:

```bash
npx skills add victormonitorriddle/rust-tokio-systems-core
```

List available skills or install specific skills selectively:

```bash
npx skills add victormonitorriddle/rust-tokio-systems-core --list
npx skills add victormonitorriddle/rust-tokio-systems-core --skill rust
npx skills add victormonitorriddle/rust-tokio-systems-core --skill rust --skill rust-kit
```

## Skills Catalog

| # | Skill | Title | Category | Stack Profile | Diagnostic Script | Install Command |
| ---: | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [`rust`](./skills/rust/SKILL.md) | Rust | Memory-Safe Systems Backend Languages | Rust 2021+ / Ownership Architecture, Validated Newtypes, Typed Errors & Checked Math | [`check-rust.mjs`](./skills/rust/scripts/check-rust.mjs) | `npx skills add victormonitorriddle/rust-tokio-systems-core --skill rust` |
| 2 | [`rust-kit`](./skills/rust-kit/SKILL.md) | Rust Kit | Systems & Async Rust | Rust / Tokio Bounded MPSC, Semaphore Backpressure, CancellationToken & thiserror | [`check-rust-kit.mjs`](./skills/rust-kit/scripts/check-rust-kit.mjs) | `npx skills add victormonitorriddle/rust-tokio-systems-core --skill rust-kit` |
| 3 | [`tokio`](./skills/tokio/SKILL.md) | Tokio | Rust Backend | Rust / Tokio Structured Concurrency (`JoinSet`, `Semaphore` & `CancellationToken`) | [`check-tokio.mjs`](./skills/tokio/scripts/check-tokio.mjs) | `npx skills add victormonitorriddle/rust-tokio-systems-core --skill tokio` |
| 4 | [`axum`](./skills/axum/SKILL.md) | Axum | Rust Web Frameworks | Rust / Axum 0.8 Router, Typed State, Tower Timeout/Limit Layers & IntoResponse Errors | [`check-axum.mjs`](./skills/axum/scripts/check-axum.mjs) | `npx skills add victormonitorriddle/rust-tokio-systems-core --skill axum` |
| 5 | [`cpp`](./skills/cpp/SKILL.md) | C++ | High-Performance Systems Languages | C++20 / RAII Ownership, std::span Bounds Safety, std::stop_token & Bounded Queues | [`check-cpp.mjs`](./skills/cpp/scripts/check-cpp.mjs) | `npx skills add victormonitorriddle/rust-tokio-systems-core --skill cpp` |
| 6 | [`wasm`](./skills/wasm/SKILL.md) | WebAssembly | Web Runtime & Build Tools | WebAssembly / Rust `wasm-bindgen`, Zero-Copy Linear Memory Buffers & Checked Bounds | [`check-wasm.mjs`](./skills/wasm/scripts/check-wasm.mjs) | `npx skills add victormonitorriddle/rust-tokio-systems-core --skill wasm` |
| 7 | [`java`](./skills/java/SKILL.md) | Java | JVM Backend Languages | Java 21 LTS / Virtual Threads, Sealed Domain Types, Records & Bounded Concurrency | [`check-java.mjs`](./skills/java/scripts/check-java.mjs) | `npx skills add victormonitorriddle/rust-tokio-systems-core --skill java` |
| 8 | [`python`](./skills/python/SKILL.md) | Python | Python Backend Engineering | Python 3.12+ / Strict Typing, asyncio.TaskGroup, Protocols & Cancellation Safety | [`check-python.mjs`](./skills/python/scripts/check-python.mjs) | `npx skills add victormonitorriddle/rust-tokio-systems-core --skill python` |

## Skill Summaries & References

| Skill | Summary | References |
| :--- | :--- | :--- |
| [`rust`](./skills/rust/SKILL.md) | Production Rust backend engineering covering panic-free boundary parsing, validated newtype domain invariants, checked integer arithmetic, structured `Error` enums, and clippy lint hygiene. | [Architecture](./skills/rust/references/architecture-rules.md) · [Checklist](./skills/rust/references/verification-checklist.md) |
| [`rust-kit`](./skills/rust-kit/SKILL.md) | Production async Rust service kit implementing backpressured `tokio::sync::mpsc` worker pools, `Semaphore` concurrency limits, `CancellationToken` graceful drain, and panic-free `thiserror` domains. | [Architecture](./skills/rust-kit/references/architecture-rules.md) · [Checklist](./skills/rust-kit/references/verification-checklist.md) |
| [`tokio`](./skills/tokio/SKILL.md) | Production Rust async backend architecture with Tokio covering `JoinSet` task ownership, `Semaphore` concurrency backpressure, cancellation-safe `select!`, and graceful shutdown drains. | [Architecture](./skills/tokio/references/architecture-rules.md) · [Checklist](./skills/tokio/references/verification-checklist.md) |
| [`axum`](./skills/axum/SKILL.md) | Production Rust Axum 0.8 HTTP service engineering covering `Arc<AppState>` extractors, `tower::ServiceBuilder` body/timeout/concurrency middleware, `IntoResponse` errors, and graceful drain. | [Architecture](./skills/axum/references/architecture-rules.md) · [Checklist](./skills/axum/references/verification-checklist.md) |
| [`cpp`](./skills/cpp/SKILL.md) | Production modern C++20 backend systems engineering covering RAII resource lifetime safety, `std::span` non-owning buffer views, cooperative `std::stop_token` cancellation, and bounded queues. | [Architecture](./skills/cpp/references/architecture-rules.md) · [Checklist](./skills/cpp/references/verification-checklist.md) |
| [`wasm`](./skills/wasm/SKILL.md) | Production WebAssembly modules authored in Rust with `wasm-bindgen`, zero-copy `Uint8Array` linear-memory views, overflow-checked dimension guards, explicit lifetime teardown, and lean `.wasm` binary budgets. | [Architecture](./skills/wasm/references/architecture-rules.md) · [Checklist](./skills/wasm/references/verification-checklist.md) |
| [`java`](./skills/java/SKILL.md) | Production Java 21 LTS backend engineering covering virtual-thread fanout with semaphore backpressure, ReentrantLock pinning avoidance, sealed algebraic outcomes, and strict interrupt hygiene. | [Architecture](./skills/java/references/architecture-rules.md) · [Checklist](./skills/java/references/verification-checklist.md) |
| [`python`](./skills/python/SKILL.md) | Production Python 3.12+ backend architecture covering structured `asyncio.TaskGroup` concurrency, `asyncio.timeout` deadlines, structural `Protocol` contracts, and exception-group resilience. | [Architecture](./skills/python/references/architecture-rules.md) · [Checklist](./skills/python/references/verification-checklist.md) |

## Repository Layout

Every skill lives under `skills/<slug>/` with five self-contained files:

```text
rust-tokio-systems-core/
├── README.md
├── LICENSE
├── .gitignore
└── skills/
    └── rust/
        ├── SKILL.md
        ├── package.json
        ├── scripts/check-rust.mjs
        └── references/
            ├── architecture-rules.md
            └── verification-checklist.md
```

## Local Verification

Every diagnostic script runs directly with Node.js (zero `npm install` required) and supports `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node --check skills/rust/scripts/check-rust.mjs
node skills/rust/scripts/check-rust.mjs --json --cwd .
node skills/rust/scripts/check-rust.mjs --schema --cwd .
```

## License

MIT — Copyright (c) Victor Monitor Riddle. See [LICENSE](./LICENSE).
