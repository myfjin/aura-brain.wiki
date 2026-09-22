# Connecting your own data

aura-brain ships **code, not a corpus**. Without data it cannot advise, because it has no
moves to surface and no outcomes to earn trust against. This page is the contract: what Brain
reads, where it reads it, and how to bootstrap it from your own record.

> **Status:** the paths and environment variables below were read from the code on
> 2026-09-22. The *bootstrap* steps are marked where they have not been verified end-to-end on
> a clean checkout — we would rather tell you which step is untested than have you find out.

---

## 1. Environment — the switches the code already honours

| variable | used for | default |
|---|---|---|
| `LAB_ROOT` | the lab root that Brain and the fire log hang off | the brain directory |
| `OUTCOMES_LEDGER` | override the append-only outcomes ledger path | `<brain dir>/outcomes.jsonl` |
| `BRAIN_OUT` | output directory for generated artifacts | — |
| `STATE_DB` | path to the mesh state database (optional) | — |
| `ANTHROPIC_API_KEY` | **only** the distiller/generator (LLM naming). Not needed for `advise`. | read from a `.env` |

Set `LAB_ROOT` first. Most paths are `Path.home()`-relative, so a clean deployment should set
`LAB_ROOT` (and, until the remaining files are generalized, run under the home directory the
code expects — that generalization is exactly what is being fixed to make this repo work for
someone who isn't us).

---

## 2. The data contract

### 2.1 The moves library — the thing `advise` actually surfaces

| file | role |
|---|---|
| `<brain dir>/patterns_library.jsonl` | **canonical, merged moves** — what recognition reads |
| `<brain dir>/reasoning_patterns.jsonl` | raw extracted moves (upstream of the merge) |
| `<brain dir>/concept_library.json` | concepts, formed from clusters in your dialogue |

Each move row carries a `name` and a `present_action` (the "do" line shown in advice). The
brain does **not** know what to notice — concepts are formed from clusters that emerge from
real dialogue, and naming happens *after*. This is the deepest sense of "deeper".

### 2.2 The ledgers — where trust is earned

| file | role |
|---|---|
| `<brain dir>/outcomes.jsonl` | **source of truth, append-only** — every close, with `held` / `conclusion` / `outcome` / `track` |
| `~/ai-lab/streams/brain/move-fires.jsonl` | the situation log — every fire (`caller`, `situation`, `move`, `fire`, `resolution`, `directive`). **Read-only** to the grader. |

`outcomes.jsonl` is never rewritten in place. Closes minus tombstones is what "closed" means.
A `fire_hash` must exist in `move-fires.jsonl` before a close can be written — otherwise the
grader raises and writes nothing.

### 2.3 The consult lanes — where the second opinion comes from

| directory | role |
|---|---|
| `~/ai-lab/patterns_ds/harvested/*.py` | the L3 **ds** lane registry |
| `~/ai-lab/patterns_r/harvested/*.R` | the R half of the ds lane |
| `~/ai-lab/patterns_new/validated/*.py` | the "prog" sphere |
| `~/aura-pattern-library/<sphere>` | the pattern library the lanes witness against |

**This is the trap that bit us.** If the registry directory does not exist,
`ds_need.PATTERNS_DIR` globs nothing and the lane dies on
`ValueError: need at least one array to concatenate` — it fails *open* (the consult still
answers), so **the lane silently never fires**. On our own mesh two of three consumers ran
that way for months before anyone looked. If you connect your own data: **verify each lane
actually fires, not just that the consult answers.**

### 2.4 The per-caller move spaces — the learned part

| file | role |
|---|---|
| `<caller>_moves.npy` + `<caller>_moves.json` | the learned move embedding space **per caller** |
| `advice_domains.npz` / `.json` | the domain clustering over moves |
| `keys_cache.npz`, `ds_keys_cache_*.npz` | embedding caches (rebuildable) |
| `resonance_embed_cache.npz` | resonance embedding cache (rebuildable) |

Per-caller spaces are why Brain is not one-size: *your* history of moves is *yours*. A
deployment creates these from its own dialogue.

---

## 3. Bootstrapping from your own record

The intended order (each step's output feeds the next). Steps marked ⚠️ are **not yet verified
on a clean checkout** — treat them as a map, not a promise.

1. **Put your corpus down.** Brain learns moves from a dialogue corpus (JSONL of your
   sessions). ⚠️ *the exact expected schema for the raw corpus is not yet documented here.*
2. **Extract moves** — `logic_extract*.py` / `distiller.py` turn the corpus into
   `reasoning_patterns.jsonl`. ⚠️ needs `ANTHROPIC_API_KEY`.
3. **Merge to the canonical library** — `merge.py` produces `patterns_library.jsonl`
   (this is what recognition reads).
4. **Build the move spaces + caches** — `resonance_engine.py` / `consolidator.py` build
   `<caller>_moves.npy` and the `.npz` caches.
5. **Build the lane registries** — the `patterns_ds` / `patterns_r` trees must exist and
   contain run-able patterns, or the lanes will not fire (§2.3).
6. **Smoke it** — start `brain_mcp.py`, call `advise(situation, caller="you")`, and check the
   consult lanes report `fired: true` (or an honest below-threshold `fired: false` with **no
   error**).

---

## 4. The smoke test that would have caught our own bug

```
1. fresh-spawn the MCP            -> initialize must return (no line = a code error)
2. call advise(caller="you")      -> must return advice AND a consult dict
3. read consult["ds"] and consult["logic"]
      fired false + error  -> BROKEN (registry missing / lane crashed)
      fired false, no error -> fine, genuinely below threshold
      fired true            -> the lane works
```

**A consult that answers with a silent lane error is worse than a consult that fails**, because
it looks like a measurement. That is the whole lesson of our missing registry.

🖖
