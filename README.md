# CodePath SU26 AI301 — Open Source Contribution Log

**Contributor:** Ruthvika ([@ruthvika-raj](https://github.com/ruthvika-raj))
**Program:** CodePath SU26 AI301 — Open Source AI/ML & Data Engineering
**Project:** [Eventual-Inc/Daft](https://github.com/Eventual-Inc/Daft) — high-performance Rust + Python data engine for AI/multimodal workloads
**Status:** ✅ Phase I Complete · ✅ Phase II Complete · ⬜ Phase III · ⬜ Phase IV

---

## Phase I — Issue Selection

### Issue
[Eventual-Inc/Daft #6885 — feat: Add `to_map` constructor function](https://github.com/Eventual-Inc/Daft/issues/6885)

### Why I Chose This Issue
Daft is a Rust-powered, Python-native data engine for AI and data-engineering workloads, which maps directly to my AI/ML and data-engineering profile goals. This issue asks for a `to_map()` constructor that builds a `Map[K, V]` column from key/value expression pairs — Daft already has the sibling constructors `to_struct()` and `to_list()`, but the `to_map` equivalent is missing, so users currently can't construct map columns from expressions. I chose it because it is tightly scoped (a single, well-specified function), it touches *both* layers of the codebase (Python API **and** Rust engine) so it's a genuine end-to-end learning opportunity rather than a doc tweak, and it carries an unusually rich context: it was scoped by a maintainer and a reference implementation already exists in the closed PR [#6887](https://github.com/Eventual-Inc/Daft/pull/6887). "Fixed" means `from daft.functions import to_map` works and `to_map((k1, v1), (k2, v2))` returns a `Map[K, V]` column, validated by tests.

I'm specifically interested because:
1. **Skill match + stretch:** I'm strong in Python (the API layer is approachable) and this is a controlled way to learn Rust (the engine layer) with a working reference to study.
2. **Self-contained scope:** one new function with clear acceptance criteria, modeled on two existing siblings — no architectural overhaul.
3. **Active, responsive maintainers:** the Daft team merged/closed several `good first issue`s in the weeks before I picked this (e.g. May 2026), so reviews are timely.
4. **Resume-relevant:** a merged contribution to a 5k+⭐ data engine is a strong AI/data-engineering portfolio signal.

### Issue Selection Checklist (6/6 passed)
| # | Check | Result |
|---|---|---|
| 1 | I understand the problem | ✅ One sentence: "Daft can't construct a `Map` column from expressions because there's no `to_map`, even though `to_struct`/`to_list` exist." |
| 2 | Scope fits 3–4 weeks | ✅ One new function across 5 files; bounded and well-specified. |
| 3 | Matches my skills (or learnable w/ AI) | ✅ Python-strong; Rust portion has a maintainer reference PR to learn from. |
| 4 | Active and claimable | ✅ `good first issue` label, **unassigned**, no open PR (the only linked PR, #6887, is closed-unmerged), maintainer activity within days. |
| 5 | Helpful context | ✅ Maintainer-written description with proposed API + a full reference implementation in #6887. |
| 6 | Clear setup docs | ✅ `AGENTS.md` + `CONTRIBUTING.md` + `Makefile` (`make .venv`, `make build`, `make test`). Built successfully. |

### Community Engagement
- **Fork:** https://github.com/ruthvika-raj/Daft
- **Issue comment:** Introduced myself and checked in with the only prior interested commenter (@prasadf18), who replied **"Hey, sure. Go ahead."** — so the issue is unambiguously clear to work on. ([comment thread](https://github.com/Eventual-Inc/Daft/issues/6885))

---

## Phase II — Reproduce & Plan

Since this is a **feature request, not a bug**, "reproducing" means demonstrating consistently that the feature is absent while its siblings exist.

### Understanding the Issue
Daft reads map columns from external sources and reads values via `map_get`, but offers no way to *construct* a map from expressions. The goal is `daft.functions.to_map(*pairs)`, taking `(key, value)` expression pairs and returning a `Map[K, V]` column — all keys sharing one type, all values sharing one type — mirroring `to_struct`/`to_list`.

### Reproduction Process

**Environment Setup** (macOS, Apple Silicon; ≈75 min, mostly the first Rust compile):
1. **No Rust toolchain** → installed `rustup` (`--default-toolchain none`); the repo pins `nightly-2025-09-03` via `rust-toolchain.toml`, auto-installed on first use. Verified `make check-toolchain` → "Toolchain is correct."
2. **System Python was 3.14 (too new)** → did not use it; `make .venv` uses `uv` to build an isolated venv on Python **3.11.15** (Makefile default), which `uv` fetched automatically.
3. **Apple Silicon `grpcio` hack** (`IS_M1` in Makefile) → not needed; default `make .venv` synced all deps via prebuilt wheels.
4. **First build** `make build` (`maturin develop`, ~570 crates) → `Finished dev profile in 5m 06s`, `Installed daft-0.3.0.dev0` (editable). Rebuilds after a Rust edit are incremental.

**Steps to Reproduce** (from repo root, dev venv):
1. `make build`
2. Run:
   ```bash
   DAFT_RUNNER=native .venv/bin/python -c "
   import daft
   from daft.functions import to_struct, to_list   # siblings import fine
   print('to_struct exists:', callable(to_struct))
   print('to_list   exists:', callable(to_list))
   from daft.functions import to_map               # the missing feature
   "
   ```
3. **Expected:** `to_map` imports and builds a `Map[K, V]` column.
4. **Actual:** `ImportError: cannot import name 'to_map' from 'daft.functions'`
5. Source cross-check: `grep -rn "to_map" daft/ src/` → no results, while `to_struct` is exported in `daft/functions/__init__.py`.

Reproduced 2×, identical → consistent.

**Reproduction Evidence**
- **Working branch:** https://github.com/ruthvika-raj/Daft/tree/feat-to-map-issue-6885
- Output:
  ```
  Daft version: 0.3.0-dev0
  to_struct exists: True
  to_list   exists: True
  ImportError: cannot import name 'to_map' from 'daft.functions'
  ```

### Solution Approach — Implementation Plan (UMPIRE)

- **Understand:** Add `to_map(*pairs)` returning a `Map[K, V]` column from `(key, value)` expression pairs.
- **Match:** `daft/functions/struct.py` (`to_struct` → `_call_builtin_scalar_fn("struct", ...)`); `src/daft-functions/src/to_struct.rs` (`ScalarUDF` impl); registration in `src/daft-functions/src/lib.rs` (lines 20 / 33 / 76); reference PR #6887.
- **Plan (files to touch):**
  1. `daft/functions/map.py` *(new)* — validate pairs, flatten to `[k1,v1,k2,v2,...]`, call `_call_builtin_scalar_fn("map", *flat)`; add doctest.
  2. `daft/functions/__init__.py` — export `to_map` in **alphabetical** order (the only nit raised on #6887).
  3. `src/daft-functions/src/to_map.rs` *(new)* — `ToMapFunction` (`ScalarUDF`): validate even input count, broadcast length-1 inputs, enforce key/value type consistency, transpose by-pair→by-row, build `StructArray`→`ListArray`(offsets)→`MapArray`; implement `get_return_field` → `Map[K, V]`.
  4. `src/daft-functions/src/lib.rs` — add `pub mod to_map;`, `use to_map::ToMapFunction;`, `parent.add_fn(ToMapFunction);`.
  5. `tests/dataframe/test_to_map.py` *(new)* — basic, single-pair, nulls, literal/broadcast, empty-input & bad-tuple errors, key/value type-mismatch errors, round-trip with `map_get`.
- **Implement:** *(Phase III)* on branch `feat-to-map-issue-6885`.
- **Review:** Conventional Commits PR title (`feat: add to_map constructor function`), body per `.github/pull_request_template.md`, run `pre-commit` / `rustfmt` / `clippy`, keep imports alphabetical.
- **Evaluate:** `make build`; `make test EXTRA_ARGS="-v tests/dataframe/test_to_map.py"`; `make doctests`; re-run reproduction (ImportError gone, Map column produced); broader `tests/dataframe/` slice for regressions.

---

## Phase III — Implementation
*(To be completed.)*
- **Testing Strategy:** _TBD_
- **Implementation Notes:** _TBD_

## Phase IV — Pull Request
*(To be completed.)*
- **PR Link:** _TBD_
- **Summary:** _TBD_
- **Maintainer Feedback Log:** _TBD_
