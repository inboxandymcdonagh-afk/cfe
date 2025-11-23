# Cashflow Engine

A lightweight ALM engine for:
- simulating amortising mortgage assets,
- simulating term wholesale funding with rollover,
- computing Liquidity Coverage Ratio (LCR) with operational buffers,
- computing Net Stable Funding Ratio (NSFR),
- running an extreme "no rollover" funding stress with Option C repayment
  (70% from HQLA, 30% from asset sales).

## Quick start

```bash
pip install -e .
python examples/run_example.py
```

## Structure

- `cashflow_engine.engine.RiskEngine` — main orchestrator.
- `assets.py` — homogeneous amortising loan portfolio via cohorts.
- `liabilities.py` — bullet funding with 1y/2y terms and roll probabilities.
- `liquidity.py` — LCR, NSFR and Option C repayment logic.
- `scenarios.py` — base and no-roll scenarios.
- `tests/` — minimal pytest-based tests.

## VS Code & GitHub

1. Unzip this project.
2. `cd cashflow_engine`
3. `git init && git add . && git commit -m "Initial commit"`
4. Create a GitHub repo and push.
5. Open in VS Code and use the ChatGPT / OpenAI extension to iterate.
# cfe
