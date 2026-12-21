# Some recent notes on MORL post-training (2026-12-21)

English | [中文](2026-12-21-research-update.zh.md)

I've been running multi-objective post-training (MORL / RLVR) experiments on a small 200M model. A short note on what I did and what comes next.

## What I built

Pretraining and full SFT are done (SFT: 74,055 samples, 4,536 steps). On top of that I put together a post-training stack:

- continuous reward: correct / partial / think / format / clean, where clean penalizes 6-gram repetition;
- four-factor adaptive weights over reward dimensions (zone, SNR, redundancy, saturation);
- LZG learning-zone guidance: per-domain score from online success rate (UCB + softmax), mixed with a corpus prior as a soft quota;
- Pareto-dominance advantage: a sample gets positive advantage only if it is no worse on every dimension and better on at least one;
- symmetric consensus gradient merging (soft_sign_sym and its multi-dimensionally weighted version);
- real-time attribution: per-sample and per-step logs of reward-dimension contributions, advantage source, KL/β and guard events.

## Results so far

Honestly, not good. Three RL A/B rounds (150 / 80 / 1000 steps) showed no capability gain: success rate is about 0.5% (math 1.16%, code 0.14%, nl 0); the adaptive KL coefficient β hits its cap 1.0 at step 58 and never comes down, with KL up to 2.64; reward shows no real improvement.

The attribution logs make it clear: the `correct` dimension contributes 0, and reward comes almost entirely from proxy dimensions like think, format and clean. The bottleneck is the base model and data — the model can barely solve the tasks, so RL only learns formatting.

## Next

Fix the base/data first (sft_v7: 74,331 samples, 14.8M tokens, de-templated plus 276 direct math answers), then rerun RL. The KL controller needs a redo. After that, evaluate on 114 held-out questions. I'm also working on multi-dimensionally weighted consensus merging and error-driven task reconstruction (diagnose a failure and rewrite it into a new training task) — the latter isn't implemented yet.

These are early results, not peer reviewed; the mechanisms are not yet shown to help, and negative results are reported as they are.
