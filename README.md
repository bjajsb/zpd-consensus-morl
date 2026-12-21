# zpd-consensus-morl

Notes on multi-objective post-training (MORL) of small language models.
关于小语言模型多目标后训练的一些笔记。

## Posts / 文章

- 最近关于 MORL 后训练的一些进展（2026-12-21）— [中文](posts/2026-12-21-research-update.zh.md) · [English](posts/2026-12-21-research-update.en.md)
- 对称共识梯度合并（短记）— [中文](articles/symmetric-consensus-gradient-merging.zh.md) · [English](articles/symmetric-consensus-gradient-merging.en.md)
- Pareto 支配优势与实时归因（短记）— [中文](articles/pareto-advantage-and-attribution.zh.md) · [English](articles/pareto-advantage-and-attribution.en.md)

## Status

Early-stage research. The mechanisms are implemented; three RL A/B rounds on a 200M model are negative so far (success rate ~0.5%, KL control fails). Details in the update post.

早期研究：机制已实现，但三轮 RL A/B 都是负结果（success rate ~0.5%，KL 控制失效），详见进展文章。

License: MIT.
