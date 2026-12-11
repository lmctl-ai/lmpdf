# Overview

lmpdf is a Rust lmcode host (Typst layout) that generates tagged PDF/A-2b and PDF/UA-1 documents and slide decks with the same calls as lmoffice.

- The public repo holds README, docs, examples, qualification tests, scripts and release policy. The implementation source and its history live in the private repo `lmctlhq/lmpdf`.
- Binary releases are built privately, sealed as a public draft, qualified here on five native platforms (linux-x64, linux-arm64, macos-arm64, macos-x64, windows-x64) and promoted automatically. See `docs/release-pipeline.md`.
- Examples are MIT (`LICENSE-examples`); binary releases use `LICENSE`.
- Entry points: `README.md`, `AGENTS.md`, `release-policy.json`, `release-state.json`, `REVOKED` (append-only list of revoked tags).
