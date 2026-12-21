# zpd-consensus-morl

> 中文/English research notes on multi-objective post-training of small language models.
> 关于小语言模型多目标后训练的研究笔记：对称共识梯度合并、ZPD 引导的软配额调度、以及实时归因系统。

**Status (2026-12-21): early-stage research; mechanisms implemented, negative results reported honestly.**
**状态（2026-12-21）：早期研究；机制已实现，负结果如实报告。**

---

## 中文

### 这是什么

这是我在小语言模型（200M 参数级）多目标后训练方向上的公开研究笔记。关注的问题：
当模型要同时优化多个可能互相牵制的目标（代码正确性、数学、自然语言解释……）时，如何让它在**冲突中寻找折中解**，而不是"看哪个目标占优就跟谁走"。

### 目前有什么

- **对称共识梯度合并**（symmetric consensus gradient merging）：逐维判断多个目标梯度是否同号；对称化修复了"全票负号被清零"的符号不对称缺陷；v5 扩展为**目标级多维加权**（目标权重同时进入净符号、加权均值与幅度置信度）。
- **连续多目标奖励**：correct / partial / think / format / clean（6-gram 重复惩罚）。
- **学习区自适应引导（LZG）**：在线成功率 → 学习区打分，UCB + softmax + 语料先验软配额；方差驱动温度。
- **Pareto 支配优势**：只有"所有目标都不差、至少一项更好"的样本获得正优势；互有胜负（Pareto 前沿）不产生虚假优势。
- **实时归因系统**：逐样本 / 逐 step 记录奖励维度、权重、优势来源、防护事件与 KL/β，用于回答"为什么有效/为什么无效"。

### 当前结果（简短，如实）

在 200M 完整 SFT 基座上做了三轮 RL A/B（v2 150 步、v3 80 步、v4 1000 步），**均为负结果**：
- 连续奖励 + Pareto 优势让每步都有非零优势（zero_grad = 0/1000），但 success_rate 仅约 0.5%（math 1.16%、code 0.14%、nl 0）；
- 自适应 KL 在 step 58 撞顶 1.0 后持续 942 步，KL 一度到 2.64；
- **KL 控制器的"修正"反而使 β 更早撞顶、KL 更大**；
- 根因指向基座/数据：在 200M 题库上 success≈0，RL 只在代理维度（partial / format / think）上拟合噪声。

### 接下来（预告）

- 先补基座/数据（sft_v7：74,331 条、14.8M tokens、去模板化 + 276 条数学直答），再进 RL；
- 重做 KL 控制（固定 target / 提高 β 上限 / ParameterAnchor）；
- 用独立 hold-out 题库（114 条）评测；
- v5 多维加权对称共识合并的真实多目标 RL A/B；
- 错题重构（Error-Driven Task Reconstruction）：从失败样本诊断错误、重组成新训练题（尚未实现）。

### 文章

- [研究进展与预告 · 2026-12-21（中文）](posts/2026-12-21-research-update.zh.md) · [English](posts/2026-12-21-research-update.en.md)
- [对称共识梯度合并（中文）](articles/symmetric-consensus-gradient-merging.zh.md) · [English](articles/symmetric-consensus-gradient-merging.en.md)
- [Pareto 优势与实时归因系统（中文）](articles/pareto-advantage-and-attribution.zh.md) · [English](articles/pareto-advantage-and-attribution.en.md)

---

## English

### What this is

Public research notes on multi-objective post-training of small language models (200M-parameter scale).
The question: when a model must optimize several possibly competing objectives (code correctness, math, natural-language explanation), how can it find a **compromise solution in conflict** instead of simply following whichever objective has the larger advantage?

### What is here

- **Symmetric consensus gradient merging**: per-dimension sign agreement across objective gradients; a symmetry fix for the "all-negative consensus zeroed out" bug; v5 adds **objective-level multi-dimensional weighting** (target weights enter net sign, weighted mean and magnitude confidence).
- **Continuous multi-objective reward**: correct / partial / think / format / clean (6-gram repetition penalty).
- **Learning-zone guidance (LZG)**: online success rate → learning-zone score; UCB + softmax + corpus-prior soft quota; variance-driven temperature.
- **Pareto-dominance advantage**: only samples that are no worse on every objective and better on at least one get positive advantage; incomparable (Pareto-front) samples get none.
- **Real-time attribution system**: per-sample / per-step logs of reward dims, weights, advantage source, guard events and KL/β.

### Current results (short and honest)

Three RL A/B rounds on a 200M fully SFT'd base (v2 150 steps, v3 80 steps, v4 1000 steps) are **negative**:
- continuous reward + Pareto advantage gives non-zero advantage every step (zero_grad = 0/1000), but success_rate stays ~0.5% (math 1.16%, code 0.14%, nl 0);
- adaptive KL hits its cap 1.0 at step 58 for 942 steps, KL up to 2.64;
- the KL-controller "fix" made it worse (β hits the cap earlier, KL larger);
- root cause points to the base/data: success≈0 on the 200M bank, so RL only fits noise in proxy dimensions (partial / format / think).

### Next (preview)

- Fix base/data first (sft_v7: 74,331 samples, 14.8M tokens, de-templated + 276 math direct answers), then RL;
- Redo KL control (fixed target / higher β cap / ParameterAnchor);
- Evaluate on an independent hold-out bank (114 items);
- v5 multi-dimensionally weighted symmetric consensus merging in a real multi-objective RL A/B;
- Error-Driven Task Reconstruction (diagnose failures, rebuild them into new training tasks) — not yet implemented.

### Posts

- [Research update & preview · 2026-12-21 (English)](posts/2026-12-21-research-update.en.md) · [中文](posts/2026-12-21-research-update.zh.md)
- [Symmetric consensus gradient merging (English)](articles/symmetric-consensus-gradient-merging.en.md) · [中文](articles/symmetric-consensus-gradient-merging.zh.md)
- [Pareto advantage and attribution (English)](articles/pareto-advantage-and-attribution.en.md) · [中文](articles/pareto-advantage-and-attribution.zh.md)

---

## License

MIT. See [LICENSE](LICENSE).
