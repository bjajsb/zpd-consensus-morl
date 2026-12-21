# Pareto-dominance advantage and real-time attribution

English | [中文](pareto-advantage-and-attribution.zh.md)

Pareto-dominance advantage: each sample in a group has a D-dimensional reward vector (correct, partial, clean). Sample i dominates j if it is no worse on every dimension and strictly better on at least one. dom_i = (#dominated − #dominating)/(G−1), and the advantage is a_i = 0.5·dom_i + 0.5·rank_i. Samples that win some dimensions and lose others (on the Pareto front) get dom=0, instead of being forced into a "who wins" direction; if the whole group has no dominance relation, we fall back to rank advantage to avoid zero gradient.

Attribution system: during training, per-sample JSONL records raw dims, weights, the w·raw contribution, reward, advantage and case_id; per-step records beta, kl, success_rate, adv_source and guard_events. A sliding-window summary is printed every 100 steps, and attribution_report.md is written at the end.

4-step smoke test: advantage sources pareto×3 + none×1; mean |contribution| per dim: correct 0.0, partial 0.047, think 0.177, format 0.088, novelty 0.056, clean 0.085. Reward comes almost entirely from proxy dimensions like think/format.

So far only a 4-step smoke test; attribution data for full experiments is not collected yet.
