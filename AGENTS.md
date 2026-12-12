# lmpdf agent guide

This is the public repository of lmpdf, a Rust lmcode host for lmscript that generates PDF documents and slide decks with the same typed calls as `lmoffice docx` and `lmoffice pptx` (Typst layout, tagged PDF/A-2b and PDF/UA-1, deterministic output). Implementation source is private (`lmctlhq/lmpdf`); this repo holds the README, docs, examples, release qualification tests, budgets and release policy.

## Relationships

```repo-map
repo: lmctl-ai/lmpdf
depends_on: lmctl-ai/lmcode, lmctl-ai/lmctl
dependents: lmctl-ai/lmgallery
```


## Start here

- Read `durable-memory/index.md` first (overview, build/test, status).
- `README.md` has install and usage; `docs/host-protocol.md` and `docs/release-pipeline.md` describe the protocol and qualification.
- Layout: `examples/` lmscript examples, `tests/` protocol, conformance and release tests, `scripts/` release and verification helpers, `release/` budgets and baselines, `release-policy.json` and `release-state.json` release identity.

## Test

CI is `.github/workflows/public-ci.yml` plus the qualification workflows. Locally: install `@lmctl-ai/lmctl` (version pinned in the workflows), run `bash scripts/install-hosts.sh`, then the Python tests under `tests/` (for example `python3 tests/install-hosts.test.py`, `tests/test_release_pipeline.py`).

## Rules for agents

- Releases are produced by the private repo and promoted automatically after qualification; never create tags or releases by hand.
- `REVOKED`, `release-state.json`, `release-policy.json` and `release/` baselines change only through the release process.
- Examples pin the qualified release (`install="github:lmctl-ai/lmpdf@vX.Y.Z"`); keep README and examples consistent with it.
- Do not touch `.github/workflows` unless the task is about CI. Never commit secrets.
- Keep `durable-memory/` current: Markdown only, one h1 per file, no emoji, no secrets, no transcripts.
