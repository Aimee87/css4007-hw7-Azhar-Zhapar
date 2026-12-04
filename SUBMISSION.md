# HW7 submission — Blackjack

## AI-use declaration

Microsoft Copilot was used for coding assistance and checking some formulas and calculations.

## Setup and reproduction

Record dependency versions, installation steps and exact commands for the
paper replay, training and frozen-policy evaluation.

## Part A — Count states and actions

See Part A.docx for paper answers and the comparison table.

## Part B — Paper calculations

See Part B.docx for the complete paper calculations of Model-Based Learning, Monte Carlo, TD(0), and Q-Learning.

## Part C — Reproduce the calculations

| Method | State / action | Sweep / pass / update | Paper result | Program result | Difference | Explanation |
|----------|----------|----------|----------|----------|----------|----------|
| Model-Based | V1(A) | Sweep 1 | -0.333333 | -0.333333 | 0 | Match |
| Model-Based | V2(A) | Sweep 2 | -0.333333 | -0.333333 | 0 | Match |
| Monte Carlo | A | Pass 1 | -0.333333 | -0.333333 | 0 | Match |
| TD(0) | A | Pass 2 | -0.14003 | -0.14003 | 2.775558e-17 | Floating-point precision |
| TD(0) | B | Pass 2 | -0.0181 | -0.0181 | 3.469447e-18 | Floating-point precision |
| Q-Learning | Q(A,hit) | Pass 2 | -0.13922 | -0.13922 | 0 | Match |
| Q-Learning | Q(B,stick) | Pass 2 | -0.0181 | -0.0181 | 3.469447e-18 | Floating-point precision |

No significant discrepancies were found. Program results matched the paper calculations. Small differences are caused by floating-point precision.

## Part D — Simulated games

### Fixed-policy value estimates

Link the shared logs, checkpoint value tables and visit counts. Explain
missing states and differences among model-based, Monte Carlo and TD estimates.

### Q-learning and baseline evaluation

| Training seed | Policy / epsilon | Evaluation seed | Wins | Losses | Draws | Cut-offs | Mean reward |
| --- | --- | --- | --- | --- | --- | --- | --- |

### Plots and learned policies

Link training curves, Q-tables, hit/stick policy tables and state-action counts.
Separate usable-ace and no-usable-ace results.

### Explain your results

Address prediction versus control, terminal updates, usable aces, exploration,
coverage, variation across seeds and whether the learned policy improved.
