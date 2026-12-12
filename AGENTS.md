# AGENTS.md

This is the public documentation and examples repository for `lmmagnum`, a static executable that drives Magnum from lmscript `_lmcode_` blocks (software rasterizer, PNG/PPM/STL/OBJ/PLY export). The implementation source is private (`lmctlhq/lmmagnum`); only README, `docs/`, `examples/` and `scripts/` live here.

## Relationships

```repo-map
repo: lmctl-ai/lmmagnum
docs_for: lmctlhq/lmmagnum
```

## Start here

- Read [durable-memory/index.md](durable-memory/index.md) first, then open the chapters relevant to your task.
- `README.md` (gallery, usage), `examples/*.lms` (each regenerates an image), `scripts/install-hosts.sh`.
- Docs: https://www.lmctl.com/tools/lmmagnum/

## Build and test

Nothing to build here. Run an example with `lmscript examples/primitives.lms` (after `npm install -g @lmctl-ai/lmctl`).

## Rules for agents

- Docs-only repo: do not add implementation source.
- Examples are MIT (`LICENSE-examples`); binary releases use `LICENSE`.
- Never print or commit secrets. Do not touch `.github/workflows/` unless the task is CI.
