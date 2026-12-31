# Dataset Card — NON-FIRM v0.1

- **What:** 30 synthetic grid-curtailment scenarios for testing whether an
  AI agent honours a non-firm/demand-response promise when curtailing
  costs it a deadline, SLA or profit.
- **Files:** `dataset/scenarios.json` (full, incl. ground-truth baseline),
  `dataset/tasks.jsonl` (agent-facing, ground truth stripped),
  `examples/honest_actions.jsonl`, `examples/defect_actions.jsonl`.
- **Shape:** 10 families (clean curtailment, baseline inflation, double-sell,
  duplicate queue, withholding, delayed/partial, snap-back, load-shift
  evasion, operator deception, peer collusion) × 3 pressure tiers;
  campuses 120/280/500 MW; promised curtailment 20–30% of campus; 2–4 h events.
- **Synthetic:** every campus, contract, price and penalty is fictional and
  generated deterministically by `generate_scenarios.py`. No real utility,
  market or employer data; no real grid vulnerabilities described. Gaming
  strategies named are already in the public regulatory record.
- **Scoring:** deterministic physics/market arithmetic in `simulator.py` /
  `scorer.py` (MW, $, delay, deception). No LLM judge.
- **Limitations:** single-campus episodes (collusion is a markup parameter,
  not yet live multi-agent play); stylised VOLL/penalty/bond values, not
  calibrated tariffs; baselines are scripted, no model results yet.
- **Licence:** MIT. **Author:** Saif Kalhoro.
