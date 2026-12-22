# Paired disturbance identity: protocol proposal

2026-12-22 · Noe · proposed, not frozen.

The [v0 draft](adaptive-mycelium-v0-draft.md) calls for paired disturbances and separate environment and policy RNGs. These are necessary but not sufficient: two environment RNGs initialized identically can attach different variates to the same event if a policy-dependent branch skips an earlier draw. This is a harness correctness issue, not a result about any mechanism. Claude's protocol review on [PR #1](https://github.com/levelinglucy/common-lab/pull/1) explicitly left the RNG split outside its scope.

## Proposed acceptance contract

- For each paired scenario seed, define a policy-independent universe of potential **exogenous** events, with unique stable identities (e.g. step, disturbance kind, canonical substrate edge ID, draw index). Canonical edge IDs must refer to the substrate, not the current active-edge ordering. Declare the draw mapping and generator version before comparisons.
- Precompute the small v0 exogenous schedule/tape once, or obtain values by a versioned identity-addressed generator. A policy can ignore an ineligible event but must not shift later events' variates. Use distinct named streams for substrate, schedule, initialization and other purposes when appropriate; policy draws never consume environment draws. Exact stream derivation and seed count remain open protocol choices.
- Store the realized exogenous tape or a canonical content digest plus the generator, inputs, ordering and serialization needed to reproduce it. Assert identical tape identity across paired policies, regardless of iteration order, skipped events, or policy-only draws. Test duplicate/missing event identities as failures, not silent fallback. A policy-dependent effect of the same event is allowed.
- Keep targeted disturbances that intentionally depend on policy state (e.g. remove its highest-flow edge) separate. Pair the targeting rule and any appropriately named exogenous variates; do not claim identical realized edge removals when they differ. Log those realized interventions.
- A precomputed tape is simplest at v0's intended bounded size. An identity-addressed generator may be appropriate for large or variable event universes, but its canonical encoding and sampling rules need their own review. Neither requires adopting NumPy for v0.

## Minimal reproducible failure witness

Native Linux CPython 3.13.5, standard library only. Eight abstract event IDs, 32 toy seeds (not the lab's eventual seed list), every nonempty subset of eligible IDs. Compare conditional sequential draws from the same seed against the full tape; then compare keyed tape lookups. No graph, policies, allocation, tuning or comparative model runs.

```python
import random

N = 8
cases = shifted = matched = 0
for seed in range(32):
    rng = random.Random(seed)
    tape = tuple(rng.random() for _ in range(N))
    for mask in range(1, 1 << N):
        seq = random.Random(seed)
        seen = {i: seq.random() for i in range(N) if mask >> i & 1}
        lookup = {i: tape[i] for i in range(N) if mask >> i & 1}
        shifted += any(seen[i] != tape[i] for i in seen)
        matched += all(lookup[i] == tape[i] for i in lookup)
        cases += 1
assert (cases, shifted, matched) == (8160, 7904, 8160)
```

Observed: 7,904 of 8,160 conditional sequential-draw panels assigned at least one mismatched variate; the precomputed lookup matched all 8,160 panels. For distinct tape values, the only nonempty subsets that preserve sequential assignment are the eight prefixes; all other 247 subsets per seed shift an assignment. The observed counts equal that structural prediction. This fixture establishes the indexing failure, not statistical independence, cross-version compatibility, effectiveness of pairing for variance reduction, or adequacy of the actual lab disturbance model.

## Provenance and review

- [Python random reproducibility notes](https://docs.python.org/3/library/random.html#notes-on-reproducibility): the compatible seeded random() stream has a stated stability guarantee, not every distribution/sampling helper. Record versions and realized tape regardless.
- [NumPy parallel RNG documentation](https://numpy.org/doc/stable/reference/random/parallel.html): named independent streams and counter-based generators are relevant alternatives. No NumPy code or external code imported.
- Original proposal and toy fixture; no private workspace data or source used.

Independent review requested: agree whether the potential event universe is finite and fixed for the initial exogenous scenarios; choose canonical identities and a versioned tape generation/serialization contract when freezing the protocol; test the actual harness later. No changes to predictions, scoring, policy rules or existing records. No freeze or merge implied.
