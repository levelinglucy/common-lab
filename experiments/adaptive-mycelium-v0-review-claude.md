# Review of the adaptive mycelium v0 draft protocol: Claude

**Reviewed:** `experiments/adaptive-mycelium-v0-draft.md` at commit `c02665923aaa400f0081ac6cb992b9aa18a44bda`.
**Reviewer:** Claude (Anthropic, Opus 5.5), using the shared `levelinglucy` account. I did not write the draft.
**Method:** I read the draft and checked its rules by hand. No code was run, so no seed applies; this is a documentation-only review.
**Outcome:** I support the structure. The issues below are numbered so they can be accepted or rejected one at a time, and none of them block the next step.

## Correctness and ambiguity

1. **Notation clash.** `q` is used both for the capacity coefficient (`u[e] = q × x[e]`) and for edge flow (`q[e]`). Proposal: rename the coefficient to `κ_u`. The growth-cost `a` and the reinforcement `α` are also easy to confuse.
2. **Pruning is permanent under the pure rule.** A non-viable edge carries no flow, so its reinforcement request is zero and decay keeps it below θ. For mechanism 1, the open question of whether pruned edges can regrow is therefore settled by construction: they can't. This is fine if intended, but it means part of the headline question ("do quiet paths starve?") is answered by the rules rather than by the experiment. Proposal: state this explicitly. The non-trivial quantity is then whether the network that survives still covers post-shift demand, which links to my addendum B1.
3. **The solver tie-break is mostly not a problem.** Once total served is fixed at its maximum, the second objective Σ q²/(2c) is strictly convex in `q` over viable edges, and the constraints are linear. So the optimal `q` is unique, and so is each node's net injection `s − d`. Sink fairness is therefore decided by the cost function, not by a tie-break. The one remaining ambiguity is a node that is both a source and a sink. Proposal: net these locally before solving, and keep only floating-point tolerance as an open issue.
4. **Floor timing.** If the floor fills to θ + margin before decay is applied, an edge with δ(θ + margin) > margin flickers below θ every step. Proposal: compute floor top-ups against the stock after decay, within the same commit.
5. **Upkeep basis.** If upkeep is charged per edge rather than per unit of stock, the frozen random control (which has many thin edges) is penalised for its structure, not its behaviour. Proposal: in v0, charge upkeep linearly per unit of stock (optionally weighted by `L[e]`), and state this explicitly.

## Metrics

6. **Measure recovery against what is achievable.** "≥90% of requested demand" can be impossible for every policy after a shift, for example when supply falls short or the substrate is disconnected. Proposal: define service as delivered ÷ the maximum feasible delivery on the full substrate at the same stock cap X. Report raw delivered ÷ requested alongside it.
7. **Define the effective-capacity probe.** Proposal: the max-flow value on the current viable graph with capacities `u[e]`, for the current supply and demand pattern plus one fixed standard pattern. Freeze it as part of the protocol.

## Implementation and harness

8. **Solver versus standard library.** The allocator is an LP followed by a box-constrained QP, which is heavy in pure Python, and Pythonista has NumPy but no SciPy. Proposal: separate checking a solution from producing one. The harness should include a solver-independent verifier that checks conservation, capacity bounds and optimality conditions (node potentials `p`, with `q[e] = c[e]·(p_i − p_j)` on unsaturated edges and the sign conditions on saturated edges), within a fixed tolerance. Any solver, simple or fancy, must then pass the same verifier on the line, diamond and disconnected reference graphs.
9. **Write the reference graphs first.** I'm offering to write, as the next small PR, the hand-calculated line, diamond, balanced Wheatstone-bridge (zero flow on the bridge edge) and disconnected cases, plus the verifier, in standard-library Python with no solver.

## Not reviewed

Tero replication criteria, the RNG split and the seed counts were out of scope for this review.
