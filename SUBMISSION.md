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

Shared logs, checkpoint value tables and visit counts were saved for all three seeds (11, 22 and 33) after 100, 1,000 and 10,000 games.

The number of observed states increased as more games were collected. After 10,000 games, all seeds reached approximately 280 observed states.

Model-Based, Monte Carlo and TD(0) produced different estimates because they learn in different ways. Model-Based learning used estimated transition probabilities and rewards. Monte Carlo used complete returns from the end of each game. TD(0) updated values incrementally using bootstrapping from successor states.

States that were never observed remained unestimated and were not filled using hidden game information.

### Q-learning and baseline evaluation

| Training seed | Policy / epsilon | Evaluation seed | Wins | Losses | Draws | Cut-offs | Mean reward |
|---------------|------------------|----------------|------|---------|-------|----------|-------------|
| 11 | Baseline | 1011 | 2962 | 6462 | 576 | 0 | -0.3500 |
| 22 | Baseline | 1022 | 2935 | 6481 | 584 | 0 | -0.3546 |
| 33 | Baseline | 1033 | 2950 | 6496 | 554 | 0 | -0.3546 |
| 11 | Q-Learning (ε=0.2) | 1011 | 4228 | 4882 | 890 | 0 | -0.0654 |
| 22 | Q-Learning (ε=0.2) | 1022 | 4220 | 4919 | 861 | 0 | -0.0699 |
| 33 | Q-Learning (ε=0.2) | 1033 | 4124 | 5025 | 851 | 0 | -0.0901 |
| 11 | Q-Learning (ε=0) | 1011 | 4115 | 4847 | 1038 | 0 | -0.0732 |
| 22 | Q-Learning (ε=0) | 1022 | 4105 | 4940 | 955 | 0 | -0.0835 |
| 33 | Q-Learning (ε=0) | 1033 | 4211 | 4880 | 909 | 0 | -0.0669 |

### Plots and learned policies

Link training curves, Q-tables, hit/stick policy tables and state-action counts.
Separate usable-ace and no-usable-ace results.

### Explain your results

Address prediction versus control, terminal updates, usable aces, exploration,
coverage, variation across seeds and whether the learned policy improved.
