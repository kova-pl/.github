# Kova

**The systems language designed for agents — explicit, deterministic, native-fast.**

Kova is a self-hosted systems programming language featuring Mutable Value Semantics (MVS), explicit arena/region memory islands, static negative effects (`@no_alloc`, `@no_suspend`, `@no_trap`, `@pure`), stackless coroutines, and direct LLVM + WebAssembly code generation.

## Core & Ecosystem Repositories

| Repository | Description |
| --- | --- |
| [`kova-pl/kova`](https://github.com/kova-pl/kova) | Self-hosted Kova compiler, C11 runtime, standard library, and CLI |
| [`kova-pl/kova-toolchain`](https://github.com/kova-pl/kova-toolchain) | Prebuilt 4-platform static LLVM 23 + LLD + musl + TLS/Crypto SDKs |
| [`kova-pl/setup-kova`](https://github.com/kova-pl/setup-kova) | Official GitHub Action to install and cache the Kova toolchain |
| [`kova-pl/examples`](https://github.com/kova-pl/examples) | Idiomatic Kova (`.kova`) web, CLI, and infrastructure examples |
| [`kova-pl/data`](https://github.com/kova-pl/data) | Standalone database, cache, and messaging packages (`x.sql`, `x.pg`, `x.mysql`, `x.sqlite`, `x.redis`, `x.kafka`) |
| [`kova-pl/ui`](https://github.com/kova-pl/ui) | Cross-platform declarative UI, native CDP host, and Web SSG/SSR/SPA stack |
| [`kova-pl/script`](https://github.com/kova-pl/script) | Polyglot scripting substrate (`x.script`) and TypeScript / ES2026 runtime |
| [`kova-pl/text`](https://github.com/kova-pl/text) | Local-first structured prose editor and multi-pane writing workspace |
| [`kova-pl/benchmarks`](https://github.com/kova-pl/benchmarks) | Cross-language benchmark matrix (T0–T3) and longitudinal performance harness |
| [`kova-pl/driver-tck`](https://github.com/kova-pl/driver-tck) | Wire-protocol and database driver Technology Compatibility Kit (TCK) |
| [`kova-pl/kova-validation`](https://github.com/kova-pl/kova-validation) | Independent black-box semantic oracle and toolchain capability validation |

## Governance & Licensing

Original Kova code and documentation are available under **Apache-2.0 OR MIT**. See the [governance](https://github.com/kova-pl/.github/blob/main/GOVERNANCE.md), [contribution guide](https://github.com/kova-pl/.github/blob/main/CONTRIBUTING.md), [AI policy](https://github.com/kova-pl/.github/blob/main/AI_POLICY.md), and [trademark policy](https://github.com/kova-pl/.github/blob/main/TRADEMARK.md).
