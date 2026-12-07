# Can Hunger Cure Fear?

**Surprise-gated memory, avoidance and recovery in homeostatic agents** · Study proposal, December 2026

## Problem

An agent that remembers only surprises misjudges how common they are. An agent that avoids what hurt it never learns when the danger has passed, a trap known as the hot stove effect [1]. Biased memory [2, 3] and outdated memory [4] have each been studied in learning agents. In a non-exhaustive search, we found no work combining them in an agent that must eat to survive. Such an agent may be forced to retry what it fears.

## Questions and predictions

| | Question | Prediction | Evidence against |
|---|---|---|---|
| **RQ1** | When surprise depends on the agent's own beliefs, does its overestimate of danger correct itself? | Only partly, and less when the agent can avoid the food | Beliefs reach the true rate |
| **RQ2** | Does avoidance make false fear outlast false trust? | Yes when eating is a choice; no when it is forced | Both recover equally fast, or forced eating shows the same gap |
| **RQ3** | Does hunger break the trap, and at what cost? | Hunger speeds recovery, but severe hunger costs more lives | Recovery is no faster than without hunger |

**Pilot check for RQ1.** In a minimal simulation with forced eating and a true danger of 10%, surprise-only memory settled at a belief of 20%. Full memory and corrected memory both settled at 10%. The 20% depends on how strict the surprise gate is, so the gate will be varied.

## Method

**World.** A 2D gridworld with two foods. Each harms the eater with a probability of 10% (safe) or 90% (dangerous). One starts safe and the other dangerous. They swap midway, then swap back. This makes the two errors mirror images: one food creates false fear and the other false trust.

**Agent.** Two needs, energy and integrity. It estimates danger from stored meals, then weighs energy, harm and curiosity. No neural network.

**Conditions.** Nine main conditions, plus three controls:

- **Memory (3):** every meal; only surprising meals; or surprising meals plus a 5% sample of the rest, weighted to correct the bias.
- **Hunger (3):** none, mild or severe.
- **Controls (3):** each memory type with forced eating and no hunger, to isolate avoidance.

**Measures.** Believed minus true danger before the first swap (RQ1). Steps until belief crosses 50% in the right direction after each swap (RQ2, RQ3). Survival (RQ3). An agent that dies counts as not recovered.

**Analysis.** At least 30 seeds per condition, shared across conditions. Report differences with 95% bootstrap confidence intervals, and recovery as survival curves, since some agents never recover. Settings are fixed after a pilot on separate seeds.

## Plan

| Week | Work |
|---|---|
| 1 | Repeat the literature search; build the world |
| 2 | Agent, three memories, pilot; fix settings |
| 3 | Main runs and sensitivity to the surprise gate |
| 4 | Analysis and write-up |

## Limits

A toy world shows that a mechanism *can* work, not that it does in people or animals. "Fear" here means an overestimate of danger, nothing felt. Results may depend on how hunger and harm are weighed, so those weights will be varied too.

## References

1. Denrell & March (2001). [Adaptation as information restriction: The hot stove effect](https://pubsonline.informs.org/doi/abs/10.1287/orsc.12.5.523.10092).
2. Isele & Cosgun (2018). [Selective experience replay for lifelong learning](https://arxiv.org/abs/1802.10269).
3. Miró López-Feliu & van Hoof (2026). [Correcting within-group self-selection bias in prioritized replay](https://arxiv.org/abs/2609.25297).
4. Rahimi-Kalahroudi et al. (2023). [Replay buffer with local forgetting](https://arxiv.org/abs/2303.08690).
