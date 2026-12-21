# Pareto 支配优势和实时归因

中文 | [English](pareto-advantage-and-attribution.en.md)

Pareto 支配优势：组内每个样本有一个 D 维的奖励向量（correct、partial、clean）。如果样本 i 在每个维度上都不差于 j，且至少一维更好，就算 i 支配 j。dom_i = (i 支配的个数 − 支配 i 的个数)/(G−1)，优势取 a_i = 0.5·dom_i + 0.5·rank_i。互有胜负的样本（Pareto 前沿上）dom=0，不会被硬塞一个"谁赢"的方向；如果整组没有支配关系，就退回原来的 rank 优势，避免零梯度。

归因系统：训练时逐样本写 JSONL（raw 各维度、权重、w·raw 的贡献、reward、advantage、case_id），逐 step 写 beta、kl、success_rate、adv_source、guard_events。每 100 步打印一次滑动窗口摘要，结束时生成 attribution_report.md。

4 步冒烟的结果：优势来源 pareto×3 + none×1；各维度平均 |贡献| 是 correct 0.0、partial 0.047、think 0.177、format 0.088、novelty 0.056、clean 0.085。奖励几乎全部来自 think/format 这些代理维度。

目前只跑了 4 步冒烟，完整实验的归因数据还没采。
