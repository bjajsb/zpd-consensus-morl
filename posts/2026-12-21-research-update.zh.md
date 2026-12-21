# 研究进展与预告 · 2026-12-21

**中文** | [English](2026-12-21-research-update.en.md)

## 一句话

小语言模型（200M 级）多目标后训练：机制已实现并跑通，三轮 RL 对照均为负结果；下一步先修基座/数据，再验证多目标机制。

## 进展

- 200M 模型完成预训练（11.45B tokens，loss 10.29 → 1.21）与完整 SFT（74,055 条，4,536 步，loss 1.899 → 0.75）。
- 机制实现：连续多维奖励（correct / partial / think / format / clean）、四因子自适应权重、LZG 学习区软配额引导、Pareto 支配优势、对称共识梯度合并（含 v5 多维加权）、五层防护、实时归因系统。
- 三轮 RL A/B（v2 150 步、v3 80 步、v4 1000 步）在 200M 完整 SFT 基座上：
  - zero_grad = 0/1000（每步都有非零梯度）；
  - 但 success_rate 仅约 0.5%（math 1.16%、code 0.14%、nl 0）；
  - β 在 step 58 撞顶 1.0 并持续 942 步，KL 一度到 2.64；
  - reward 无实质改善。
- 归因冒烟显示：correct 维度贡献为 0，奖励几乎全部来自 think / format / novelty / clean 等代理维度 → 瓶颈在基座与数据，不在多目标机制。

## 预告

- sft_v7（74,331 条、14.8M tokens、去模板化 + 276 条数学直答）重训 SFT，再进 RL；
- 重做 KL 控制（固定 target / 提高 β 上限 / ParameterAnchor）；
- 独立 hold-out（114 题）评测；
- v5 多维加权对称共识合并的真实多目标 RL A/B；
- 错题重构（Error-Driven Task Reconstruction，尚未实现）。

> 注：以上均为早期结果，尚未经过同行评审；机制创新 ≠ 已验证收益。所有负结果如实报告。
