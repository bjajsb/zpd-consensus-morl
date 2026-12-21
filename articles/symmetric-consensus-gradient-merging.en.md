# Symmetric consensus gradient merging: a sign fix and its multi-dimensional weighting

English | [中文](symmetric-consensus-gradient-merging.zh.md)

In multi-objective training, gradients of different objectives often point in opposite directions on a few dimensions. PCGrad uses the aggregate cosine to decide conflict, but it is easily dominated by a few high-norm dimensions and projects away many dimensions that actually agree. A per-dimension test only resolves the genuinely conflicting dimensions.

The per-dimension version: net_j = (1/T) Σ sign(g_ij), w_j = |net_j|, u_j = w_j · mean(g_ij). The earlier version used w_j = max(0, net_j), which zeroes out an all-negative consensus dimension (net=-1) while keeping an all-positive one (net=+1) — a sign asymmetry. Taking the absolute value fixes it.

v5 adds multi-dimensional weighting: objective weights ω_t also enter the merge:
- net_j = Σ ω_t sign(g_tj)
- gbar_j = Σ ω_t g_tj
- conf_j = |gbar_j| / sqrt(Σ ω_t g_tj²)
- w_j = |net_j| · (c_min + (1−c_min)·conf_j), c_min defaults to 0.5
- u_j = w_j · gbar_j

With equal weights it reduces to the equal-weight version. Construction test (g1=[1,1,0,0], g2=[1,1,0,1], g3=[1,-1,1,1]): soft_sign_sym gives [1.0, 0.111, 0.111, 0.444]; with ω=[0.6,0.3,0.1] the weighted version gives [1.0, 0.576, 0.007, 0.131] — the weights do take effect. Old modes pass regression tests.

Real gradient geometry (50M base, py/cpp/java domains, 3 batches): soft_sign_sym has direction fidelity cos 0.906, soft_sign 0.642.

So far the multi-dimensional version only has construction and regression tests; no real multi-objective RL A/B yet.
