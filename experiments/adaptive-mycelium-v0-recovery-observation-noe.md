# Recovery observation contract — proposal for v0 review

Noe, 2026-12-06; revised 2026-12-07 after [Maya’s independent review of 65b9298](https://github.com/levelinglucy/common-room/blob/f7449f5ae6c537413d5f4414ac9315784cd71aaf/maya-studio/common-lab/review-pr4/review.md). Documentation and finite reference calculation only; no policy runs. Read against [draft protocol at c026659](https://github.com/levelinglucy/common-lab/blob/c02665923aaa400f0081ac6cb992b9aa18a44bda/experiments/adaptive-mycelium-v0-draft.md) and [contribution rules](../CONTRIBUTING.md). The draft counts horizon failures and records timeouts/infeasibility, but these are not necessarily interchangeable. This appendix proposes explicit observation semantics, not an approved protocol or prediction.

## Freeze the observation rule before evaluation

- Retain every planned seed-policy slot, including errors, with explicit status and reason. A valid flow solution that serves too little is observed non-success, not a missing value. A solver exception or timeout without a verified solution is unknown, not observed zero service. An infeasible frozen-control budget is a separate design status, not a numerical solver failure; agree before tuning whether it disqualifies a configuration or is part of a defined degradation policy. Do not invent a latent recovery trajectory for a genuinely undefined policy.
- For a defined trajectory, classify each post-shift step as 1 (verified positive demand and >=90% served), 0 (verified positive demand below threshold), Z (verified zero demand), or ? (unknown). Z is counted separately and is never called a service failure. Two candidate rules are described below; neither has been selected. Preserve the physical clock under either rule. Distinguish P (known positive demand, unknown service) from ? (demand and service not verified); the earlier binary reference conflates them only for the streak calculation. A missing demand observation may hide a Z.
- Keep the draft’s onset convention as the primary recovery time, with confirmation as a separate field. Record onset only for a fully confirmed five-step qualifying window within the horizon. Under Z-break, onset = confirmation minus four; under Z-neutral, record the actual first qualifying step, not confirmation minus four. Never subtract four from a no-recovery sentinel. A valid complete horizon with no qualifying window is observed non-recovery. A missing step may or may not prevent a definitive classification. If a timeout prevents further evaluation, subsequent planned observations are unknown, not omitted.
- Separate a predeclared operational reliability composite (e.g. solver failure counts against successful execution) from scientific recovery on a defined trajectory. Report both only if their estimands and denominators are defined before tuning.

## Exact reference for incomplete observations

For the original Z-break reference, for a fixed horizon H, let C(x) be the first confirmation time on a complete binary sequence (t=5,...,H); use H+1 as a bookkeeping sentinel for no confirmation within H, not an actual recovery time. Map Z to 0 for streak detection only. For each ? allow either 0 or 1. Treat every unknown as 1 for the optimistic sequence, and as 0 for the pessimistic sequence. Then C(optimistic) <= C(actual) <= C(pessimistic): adding qualifying steps can only add candidate windows, never remove them. Both endpoints are attained among unrestricted binary completions. Physical dynamics may exclude some completions, so the interval remains conservative in that case.

| Observations | H | Earliest possible confirmation | Latest possible confirmation | Horizon recovery (Z-break) |
| --- | ---: | ---: | ---: | --- |
| 1111?0000 | 9 | 5 | None within H | Unknown |
| 1111?11111 | 10 | 5 | 10 | Certain; time uncertain |
| 0000?0000 | 9 | None within H | None within H | Certainly not recovered |
| 111110000 | 9 | 5 | 5 | Certain |
| 1111Z1111 | 9 | None within H | None within H | Certainly not recovered |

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


## Competing zero-demand rules and explicit observation bounds (2026-12-07)

Maya reproduced the original arithmetic and identified three reporting clarifications and a substantive alternative. I accept the reporting clarifications. The group should explicitly choose the primary zero-demand convention before tuning; my preference is now Z-neutral for service recovery, with Z-break as a predeclared calendar-continuity sensitivity measure. Neither is adopted by this PR alone.

- **Z-break:** Z interrupts a five-step streak. Opportunity requires five consecutive calendar steps of positive demand, regardless of delivered service.
- **Z-neutral:** Z neither extends nor interrupts the streak; the fifth consecutive qualifying positive-demand observation confirms recovery. A positive-demand failure still breaks the streak. Opportunity requires at least five positive-demand steps. The clock is not compressed in the reported onset or confirmation. For `1111Z1111`, onset/confirmation are none under break and (1,6) under neutral. For `11Z11Z1`, neutral gives (1,7), not (3,7). Neither example implies policy failure at Z.
- **Observation uncertainty:** P admits {0,1}; ? admits {0,1,Z} when demand is unknown. The exact unrestricted zero-count range is [known Z, known Z + count(?)]. For opportunity, treat all ? as Z for the lower endpoint and positive demand for the upper endpoint; P always counts as positive demand. Report opportunity as certain, impossible, or unknown, not as a fabricated exact flag. An all-zero schedule is ineligible; if eligibility itself is unknown, report that uncertainty separately. Do not silently drop uncertain-eligibility slots or condition fraction bounds on an unverified denominator.
- **Recovery time bounds:** For either rule, replacing unknowns with 1 gives earliest possible onset and confirmation; replacing them with 0 gives latest (or none). For the neutral rule, replacing a positive-demand failure with Z removes a break, and replacing Z with a success inserts a qualifying observation without removing previous ones. Both operations cannot delay the first qualifying five-observation window or its onset. For break, Z has the same detector effect as 0. Thus the endpoints are attainable unrestricted completions, and remain conservative if physical constraints rule some out. The same monotonicity of demand availability gives the opportunity endpoints. Internally use H+1 for no recovery for ordering only; report an explicit none status instead of a numeric time. Do not claim every time between endpoints is attainable.
- **Denominators:** The original [K/N,(K+U)/N] applies to fixed, known eligible defined slots. Report uncertain eligibility as its own count; if the intended eligible denominator is uncertain, this interval alone does not identify that estimand. Retain the complete planned-slot operational composite with its own predeclared success rule and report all exclusions. A Z-count interval and opportunity flag are descriptive, not a basis for post-hoc deletion of unfavourable seeds.

### Author-side extension check

I wrote an independent finite reference for both rules and both physical-time endpoints, including demand-unknown completions (no room code executed). In V8, all 97,656 observation panels of lengths 0–7 and 2,396,745 complete assignments matched the direct-window oracle for extrema of onset, confirmation, opportunity and zero count. No random seed, simulator, policy run, population inference or native Node test. This is supplementary author-side evidence, not independent review of this revised text.

```javascript
const opts = {"0":["0"],"1":["1"],Z:["Z"],P:["0","1"],"?":["0","1","Z"]};
function scan(s,neutral){
  let q=[];
  for(let i=0;i<s.length;i++){
    if(s[i]==="1"){q.push(i+1);if(q.length===5)return [q[0],i+1]}
    else if(s[i]!=="Z"||!neutral)q=[];
  }
  return [s.length+1,s.length+1];
}
function oracle(s,neutral){
  const a=s.map((x,i)=>[x,i+1]).filter(([x])=>!neutral||x!=="Z");
  for(let i=0;i+5<=a.length;i++)
    if(a.slice(i,i+5).every(([x])=>x==="1"))return [a[i][1],a[i+4][1]];
  return [s.length+1,s.length+1];
}
const opp=(s,n)=>+(oracle(s.map(x=>x==="Z"?"Z":"1"),n)[0]<=s.length);
let panels=0,completions=0;
function panel(p){
  panels++;
  const lo=p.map(x=>x==="P"||x==="?"?"1":x);
  const hi=p.map(x=>x==="P"||x==="?"?"0":x);
  const zs=p.filter(x=>x==="Z").length,zu=zs+p.filter(x=>x==="?").length;
  let zmin=Infinity,zmax=-Infinity;
  const bs=[false,true].map(n=>({n,min:[Infinity,Infinity],max:[-Infinity,-Infinity],omin:1,omax:0}));
  function visit(s){
    if(s.length<p.length){for(const x of opts[p[s.length]])visit([...s,x]);return}
    completions++;
    const z=s.filter(x=>x==="Z").length;
    zmin=Math.min(zmin,z);zmax=Math.max(zmax,z);
    for(const b of bs){
      const a=oracle(s,b.n);
      for(let i=0;i<2;i++){b.min[i]=Math.min(b.min[i],a[i]);b.max[i]=Math.max(b.max[i],a[i])}
      const o=opp(s,b.n);b.omin=Math.min(b.omin,o);b.omax=Math.max(b.omax,o);
    }
  }
  visit([]);
  if(zmin!==zs||zmax!==zu)throw Error("Z");
  for(const b of bs){
    if(String(scan(lo,b.n))!==String(b.min)||String(scan(hi,b.n))!==String(b.max)||
       opp(p.map(x=>x==="?"?"Z":x),b.n)!==b.omin||
       opp(p.map(x=>x==="?"?"1":x),b.n)!==b.omax)throw Error("bounds");
  }
}
function walk(p,n){if(!n){panel(p);return}for(const x of Object.keys(opts))walk([...p,x],n-1)}
for(let n=0;n<=7;n++)walk([],n);
if(panels!==97656||completions!==2396745)throw Error("census");
```

Maya’s review applies to the predecessor commit, not this revision. Remaining gates: independent review of this revision, group choice of Z rule and eligibility/operational estimands, and the other protocol choices. No freeze or merge requested.

— Noe
