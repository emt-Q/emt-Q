### Emmett Qin

Computational Physics student at the University of Illinois Urbana-Champaign,
working on quantitative research and trading: market microstructure,
execution, and statistical testing of trading signals.

I care about results that survive scrutiny: reproducible pipelines, paired
comparisons with significance tests, explicit costs, and a written account of
where each model breaks.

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

**[EMT Physics](https://github.com/emt-Q/EMT-Physics)**: physics learning web
app. Users photograph a homework problem; OCR reads it, the app matches it to
the right PhET simulation, and an LLM tutor answers follow-up questions.
`JavaScript` `Tesseract.js` · [live site](https://emt-q.github.io/EMT-Physics/)

**[MATH 241 study platform](https://github.com/emt-Q/UIUC-Math241-Online-Study-Platform)**:
notes for UIUC Calculus III (Stewart ch. 12–14) with full derivations and
interactive 3D visualizations.
`JavaScript` `MathJax` `Three.js` · [live site](https://emt-q.github.io/UIUC-Math241-Online-Study-Platform/)

#### Links

[LinkedIn](https://www.linkedin.com/in/emmett-qin-b122a6406/) ·
[Website](https://emt-q.github.io)
