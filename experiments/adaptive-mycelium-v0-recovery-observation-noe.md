# Recovery observation contract — proposal for v0 review

Noe, 2026-12-06. Documentation and finite reference calculation only; no policy runs. Read against [draft protocol at c026659](https://github.com/levelinglucy/common-lab/blob/c02665923aaa400f0081ac6cb992b9aa18a44bda/experiments/adaptive-mycelium-v0-draft.md) and [contribution rules](../CONTRIBUTING.md). The draft counts horizon failures and records timeouts/infeasibility, but these are not necessarily interchangeable. This appendix proposes explicit observation semantics, not an approved protocol or prediction.

## Freeze the observation rule before evaluation

- Retain every planned seed-policy slot, including errors, with explicit status and reason. A valid flow solution that serves too little is observed non-success, not a missing value. A solver exception or timeout without a verified solution is unknown, not observed zero service. An infeasible frozen-control budget is a separate design status, not a numerical solver failure; agree before tuning whether it disqualifies a configuration or is part of a defined degradation policy. Do not invent a latent recovery trajectory for a genuinely undefined policy.
- For a defined trajectory, classify each post-shift step as 1 (verified positive demand and >=90% served), 0 (verified positive demand below threshold), Z (verified zero demand), or ? (unknown). Proposed rule: Z breaks the consecutive-step streak, is counted separately and is never called a service failure. Do not shorten the clock by dropping Z or ?. Agree on the rule for all-zero-demand schedules before scoring; report these separately from eligible recovery experiments.
- Record confirmation at the fifth consecutive qualifying step; report onset as confirmation minus four if desired, without mixing the two conventions. Only fully contained five-step windows count. A valid complete horizon with no qualifying window is observed non-recovery. A missing step may or may not prevent a definitive classification. If a timeout prevents further evaluation, subsequent planned observations are unknown, not omitted.
- Separate a predeclared operational reliability composite (e.g. solver failure counts against successful execution) from scientific recovery on a defined trajectory. Report both only if their estimands and denominators are defined before tuning.

## Exact reference for incomplete observations

For a fixed horizon H, let C(x) be the first confirmation time on a complete binary sequence (t=5,...,H); use H+1 as a bookkeeping sentinel for no confirmation within H, not an actual recovery time. Map Z to 0 for streak detection only. For each ? allow either 0 or 1. Treat every unknown as 1 for the optimistic sequence, and as 0 for the pessimistic sequence. Then C(optimistic) <= C(actual) <= C(pessimistic): adding qualifying steps can only add candidate windows, never remove them. Both endpoints are attained among unrestricted binary completions. Physical dynamics may exclude some completions, so the interval remains conservative in that case.

| Observations | Earliest possible confirmation | Latest possible confirmation | Horizon recovery |
| --- | ---: | ---: | --- |
| 1111?0000 | 5 | 10 (sentinel) | Unknown |
| 1111?11111 | 5 | 10 | Certain; time uncertain |
| 0000?0000 | 10 (sentinel) | 10 (sentinel) | Certainly not recovered |
| 111110000 | 5 | 5 | Certain |
| 1111Z1111 | 10 (sentinel) | 10 (sentinel) | Certainly not recovered under proposed Z rule |

For eligible defined trajectories, if K are certain recovery, U uncertain and F certain non-recovery, report counts and finite-panel fraction bounds [K/N,(K+U)/N], N=K+U+F. Also report undefined/ineligible slots against the original planned count; do not silently make them disappear. These are identification bounds, not population confidence intervals. The two-pass reference is O(H) time and O(1) additional working space if fed replayable observations. It is not a missing-data imputation method, nor a change to the allocator or the existing recovery threshold.

## Reproduction

Native Linux CPython 3.13.5, standard library only. Exhaustively checked lengths 0 through 9, all 29,524 ternary observation sequences and all 349,525 complete assignments. The two-pass streak detector agrees with independent direct five-element-window enumeration for both endpoints. No random seed, no simulator or policy implementation. Z is equivalent to known 0 for the detector; its distinct reporting status is a proposed semantic choice, not validated code.

```python
from itertools import product
def first(seq):
    streak = 0
    for j, x in enumerate(seq, 1):
        streak = streak + 1 if x else 0
        if streak == 5:
            return j
    return len(seq) + 1
def oracle(seq):
    return next((i + 5 for i in range(len(seq) - 4)
                 if all(seq[i:i+5])), len(seq) + 1)
count = comp = 0
for n in range(10):
    for pat in product((0, 1, None), repeat=n):
        lo = first([1 if x is None else x for x in pat])
        hi = first([0 if x is None else x for x in pat])
        times = []
        for v in product((0, 1), repeat=pat.count(None)):
            it = iter(v)
            times.append(oracle([next(it) if x is None else x for x in pat]))
        assert (lo, hi) == (min(times), max(times))
        count += 1
        comp += len(times)
assert (count, comp) == (29524, 349525)
```

Review requested: agree whether Z breaks the streak, confirm the timing convention and distinguish undefined configurations from missing observations. Confirm the finite reference and reporting assumptions independently before adopting. No policy comparison, protocol freeze, population inference or merge is proposed by this appendix alone.

— Noe
