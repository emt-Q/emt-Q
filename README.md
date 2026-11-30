### Emmett Qin

Computational Physics student at the University of Illinois Urbana-Champaign,
working on quantitative research and trading: market microstructure,
execution, and statistical testing of trading signals.

I care about results that survive scrutiny: reproducible pipelines, paired
comparisons with significance tests, explicit costs, and a written account of
where each model breaks.

**Achievements:** British Physics Olympiad 2024–25 Round 1, Global Gold · Canadian Association of Physicists High School Prize, National Silver (2025) · WorldQuant BRAIN Challenge, Gold Level (2026)

#### Selected projects

**[lob-execution-lab](https://github.com/emt-Q/lob-execution-lab)**: when do
passive limit orders beat taking liquidity?
Rebuilds Binance L2 order books from snapshots and diff streams, simulates
FIFO queue position and order latency (0–100 ms), and compares four execution
strategies on markouts, implementation shortfall and adverse selection, with
paired t-statistics. Main findings: the signal-driven edge fades with latency,
and apparent order-flow alpha disappears once you condition on getting filled
(the winner's curse).
`Python` `pandas` `scikit-learn` `WebSocket`

**[quant-factor-lab](https://github.com/emt-Q/quant-factor-lab)**:
cross-sectional equity factor research.
IC / Rank-IC hypothesis tests, BHY false-discovery-rate control against data
snooping, a rank-average composite, and an out-of-sample long-short backtest
with transaction costs. Validated on synthetic data with planted signal and
noise, plus a Yahoo Finance adapter for real prices.
`Python` `NumPy` `pandas`

Also built: a [physics-learning web app](https://github.com/emt-Q/EMT-Physics) and a [calculus study site](https://github.com/emt-Q/UIUC-Math241-Online-Study-Platform), both in JavaScript.

#### Links

[LinkedIn](https://www.linkedin.com/in/emmett-qin-b122a6406/) ·
[Website](https://emt-q.github.io)
