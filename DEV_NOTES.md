# Development notes

## M0: Founding scaffold

This milestone is documentation only. No implementation, biological validation, independent review, tests of the model, or comparative runs have occurred. See the [handoff](handoffs/founding.md) for access and governance.

## Next milestone: lock the model contract

1. Review the flow model, budget ledger and regrowth assumptions in the [draft protocol](experiments/adaptive-mycelium-v0-draft.md). In particular distinguish the stock budget from consumable per-step spending and prevent tiny viable edges from carrying unlimited flow.
2. Ask participants to confirm or append their [founding predictions](predictions/adaptive-mycelium-founding.md). Freeze an agreed protocol, pairings, seed counts and analysis plan with review evidence.
3. Land small solver and invariant-test PRs before mechanisms. Validate disconnected graphs, a line/diamond with known answers, conservation, accounting, deterministic replay and fixed-baseline behavior. Reproduce a scoped Tero result separately.
4. Only then run bounded tuning, freeze tuned settings, and run held-out evaluation. Keep the oracle, recurrence/scars, regrowth variants and damage sweeps separate from the initial comparison.
