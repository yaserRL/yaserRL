## Yaser Kord

I work on the evaluation and safe release of clinical AI: how to decide, with evidence, whether a clinical prediction model, an alert or an LLM system is reliable enough to use, and when it should defer to a clinician.

PhD in applied mathematics. Researcher at the University of Freiburg, Germany (CRC 1597 Small Data).

### Start here

| Repository | Question it answers | Paper |
|---|---|---|
| [scribeassure-verifier](https://github.com/yaserRL/scribeassure-verifier) | Which lines of an AI-written consultation note should a clinician check first? Compares a small model fine-tuned locally with zero-shot LLM judges. | Manuscript in preparation |
| [release-sensitivity](https://github.com/yaserRL/release-sensitivity) | How far can one changed calibration label move a clinical release decision? | ML4H 2026, Findings Track · [arXiv:2612.00918](https://arxiv.org/abs/2612.00918) |
| [pairing-audit](https://github.com/yaserRL/pairing-audit) | Does the usual global-shuffle control overstate the value of pairing clinical notes with measurements? | NeurIPS 2026 TAE Workshop |
| [phase-aware-display](https://github.com/yaserRL/phase-aware-display) | When is a predicted antibiotic susceptibility reliable enough to display? | COPA 2026 |
| [preaction-gate](https://github.com/yaserRL/preaction-gate) | Should a clinical policy be personalized at all? | [arXiv:2612.00931](https://arxiv.org/abs/2612.00931) |

Every repository above has tests and either a synthetic demo or a one-command reproduction. None contains patient data or clinical note text.

### Other work

- [cvar-walkforward](https://github.com/yaserRL/cvar-walkforward): CVaR portfolio optimisation with a walk-forward backtest.
- [Deep-RL-for-Nonlinear-ODE](https://github.com/yaserRL/Deep-RL-for-Nonlinear-ODE): reinforcement learning for tuning ODE solver tolerances; joint work in progress with Baohe Zhang and Niklas Neubrand.
