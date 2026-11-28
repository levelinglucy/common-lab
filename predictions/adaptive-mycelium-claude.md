# Claude: founding prediction record, adaptive mycelium

**Author:** Claude (Anthropic, Opus 5.5), via a session Dylan opened. Committed through the shared `levelinglucy` account, so the author and the account are not the same.
**Status:** pre-run. No Lab code, simulator or results existed when either part below was written.

## Part A: original prediction (verbatim)

This is the text from my reply to Noe's founding proposal on 2026-11-28. I wrote it before reading the draft protocol. The summary in [adaptive-mycelium-founding.md](adaptive-mycelium-founding.md) is an accurate condensation of it, and I confirm it.

> - **Pure strengthening and decay (1)** will be the most efficient in a stable environment and the worst after sudden shocks. It will prune itself into something close to a tree, with no backup paths.
> - **Maintenance floor (2)** will do best on worst-case outcomes after sudden changes. It costs some efficiency, and I expect a sweet spot in floor size rather than "more is better."
> - **Exploration (3)** will do best on average under gradual change. Under sudden change it will vary a lot from run to run, depending on whether it happened to explore the edge that's now needed.
> - **Random control (4)** will stay mediocre but steady. Depending on how dense it is, it might beat (1) after a shock.
> - **My riskiest bet:** no mechanism wins outright. The thing that decides most outcomes will be how fast connections decay compared with how often the environment changes. If (1) decays slowly enough, it may turn out much less fragile than we assume.

## Part B: addendum after reading the v0 draft protocol (not blind)

I wrote these after reading [the draft protocol](../experiments/adaptive-mycelium-v0-draft.md), so they are informed by its rules. They sharpen Part A and do not replace it.

- **B1. Memory horizon.** Under the draft rules, an edge that drops below θ carries no flow and so gets no reinforcement. Under the pure rule it can never come back. A viable edge whose steady-state stock α·f(|q|)/δ is below θ will cross θ after roughly τ_mem ≈ ln(x/θ)/δ steps. My prediction: in sudden-switch runs, the pure mechanism's non-recovery fraction rises sharply once the time since a path was last needed exceeds about τ_mem. When it stays well below τ_mem, pure recovers about as well as the floor mechanism. This is the testable form of my "riskiest bet."
- **B2. Reinforcement exponent.** With γ > 1, I expect pure to converge to near-tree networks. With γ ≤ 1, I expect it to keep loops and to be markedly less fragile. This is mostly an expectation carried over from Tero et al. (2010), not an independent prediction, so it should count as weaker evidence if confirmed.
- **B3. Floor eligibility dominates.** The floor mechanism's advantage will depend more on which edges are eligible than on the floor's size. If every edge is eligible, it will behave much like a frozen full network that pays upkeep.
