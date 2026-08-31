# Verifying `calls` edges with a language server

**Status:** external experiment, not part of the pipeline. Tool lives at
`/home/josh/lsp-edge-verify/` (outside this repo).
**Measured:** 2026-08-31, against the EpAIch graph built 2026-06-26.

## Why

`calls` edges are the only major edge type this pipeline **infers** rather than derives.
`agents/file-analyzer.md` says so directly:

> `calls` — A function in this file calls a function in another file
> (**infer from imports + function names when confident**) — weight `0.8`

That is unavoidable with tree-sitter alone: tree-sitter reads *syntax*, not *semantics*. It
can see that `save()` is a call; it cannot tell you **which** `save()` — yours, a library's,
or a different class with the same method name. `imports` edges are exact (resolved paths);
`calls` edges are the pipeline's weakest link.

A language server resolves exactly that. `textDocument/definition` at the call site returns
the real declaration.

## Result on a real graph

EpAIch: 3402 nodes, 7364 edges, 1473 of type `calls`. Of those, **1045** are verifiable
(both endpoints have `lineRange`, same language): 446 Python, 599 TypeScript/TSX.

| Verdict | Count | % |
|---|---:|---:|
| CONFIRMED — resolves to the declared target | 886 | 84.8% |
| no_callsite_found — symbol absent in the source `lineRange` | 98 | 9.4% |
| SAME_FILE_OFF_LINE — right file, wrong line | 50 | 4.8% |
| UNRESOLVED — server returned nothing | 5 | 0.5% |
| file_gone | 4 | 0.4% |
| WRONG_TARGET — resolved somewhere else entirely | **2** | 0.2% |

**Cost: 31s wall clock, 1016 definition requests, zero model calls, zero dollars.**

**The inference is good.** 2 wrong out of 1045. Treat this as a cheap safety net, not a
rescue — and note the check needs **no LLM at all**: `(file, line, symbol) -> definition ->
compare` is deterministic. Routing it to a model would make a certain answer probabilistic.

## Refreshing stale line numbers (`refresh.py`) — the bigger win

`documentSymbol` gives the true `lineRange` for every function/class node, so staleness is
fixable wholesale rather than case by case. On EpAIch: 1594 symbol nodes across 368 files,
**9.4s, zero model calls** — 1202 already correct, **371 refreshed (23.3%)**, 8 left alone
because the name appears twice in its file (a confident wrong fix is worse than a known-stale
value).

Re-running the edge check on the refreshed graph is the ground-truth test:

| | before refresh | after |
|---|---:|---:|
| CONFIRMED | 886 (84.8%) | **1018 (97.4%)** |
| SAME_FILE_OFF_LINE | 50 | **1** |
| no_callsite_found | 98 | **18** |
| WRONG_TARGET | 2 | 2 |

So the residuals were stale coordinates, not bad edges — and `WRONG_TARGET` held at 2, meaning
the line fix did not paper over the genuinely wrong ones. **Only 2 of 1045 `calls` edges in this
graph are actually incorrect.** The pipeline's inference is better than the raw pass suggested;
what it lacks is a way to keep coordinates current between full re-maps.

## The original finding: staleness detection

`SAME_FILE_OFF_LINE` is mostly **stale coordinates, not wrong edges**. Verified example: the
graph places `canonicalizeIntentDeclaration` at `canonical.ts:[296,305]`; it actually sits at
line 360, and that file last changed 2026-08-19 — after the 2026-06-26 map. The edge is
correct; the line numbers rotted.

So this doubles as a "which parts of the graph have gone stale" report, which `fingerprints.json`
answers only at file granularity.

`no_callsite_found` usually means an indirect call (alias, decorator, attribute chain, dynamic
dispatch). Those edges are *unproven*, not false.

## What the 2 genuinely-wrong edges turned out to be

A **name collision** — the failure tree-sitter structurally cannot avoid. `run_two_runner.ts`
defines a local `get` (HTTP helper, line 115). `buildMatrix` and `checkInvariants` both contain
the token `get`, but every occurrence is `Map.prototype.get` on maps declared at lines 85-87.
Neither ever calls the local `get`.

The pipeline also emitted the **correct** edge (`record -> get`, the only bare call, line 154),
so it over-generated rather than missed. After removing the two spurious edges: 7364 -> 7362
edges, WRONG_TARGET 2 -> 0, CONFIRMED unchanged at 1018.

**Both wrong edges in a 7364-edge graph came from one four-line pattern: a local function whose
name is also a common built-in method** (`get`, `set`, `has`, `add`, `map`, `filter`, `push`).
That is a cheap thing for the pipeline to guard: when a candidate `calls` target's name collides
with a built-in method and the call site is preceded by `.`, drop the edge.

## Two traps if anyone reimplements this

1. **TypeScript `textDocument/definition` returns the import alias, not the declaration.**
   On `validateIntentDeclaration(...)` tsserver answers with the local `import { ... }` binding
   in the *same* file; a second hop returns the same fixed point. The real declaration requires
   the tsserver-specific `workspace/executeCommand` -> `_typescript.goToSourceDefinition`.
   Fixing this moved WRONG_TARGET from **97 -> 2** on the TypeScript set (75% -> 88.8% confirmed).
2. **One server per project root, not per repo.** `tsconfig.json` lives in `EpAIch_Gateway/`,
   not the monorepo parent. Pointed at the parent, tsserver leaves every relative import
   unresolved and silently returns useless answers. Walk up to the nearest
   `tsconfig.json` / `jsconfig.json` / `package.json`.

Also: exclude `import`/`export` lines as candidate call sites, or an import statement sitting
inside a function's `lineRange` gets checked instead of the actual call.

## Why this is NOT proposed for the pipeline

The pipeline's tree-sitter approach needs **no install** and runs on any repo on any machine.
Language servers need the right binary present per language (`pyright-langserver`,
`typescript-language-server`, ...), and fail silently when absent. That portability is a
deliberate, defensible trade — this belongs as an **optional post-pass** that runs only when a
server is available and degrades to a no-op otherwise.

## Running it

```bash
cd /home/josh/lsp-edge-verify
python3 verify.py --lang all                       # py + ts
python3 verify.py --root /path/to/repo --limit 50  # any repo with a .understand-anything graph
```

Requires `pyright-langserver` and/or `typescript-language-server` on PATH.
Pin `typescript@5` — TypeScript 7 (the Go rewrite) ships no `tsserver.js` and breaks
`typescript-language-server` at initialize.

## Open

- Re-run against a freshly built graph to separate real defects from staleness.
- Cross-language edges (Python <-> TypeScript) are skipped; no single server resolves them.
- Reports only — does not write back to `knowledge-graph.json`.
