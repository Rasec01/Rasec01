# César A. González

**Financial data scientist** · Machine learning, Python & risk modelling · PhD researcher in Economics (UNAM) · 10 years in wealth management

I build machine-learning and risk models in Python for investment decisions, and I test them on data they have never seen. Based in Gijón, Spain; EU citizen, open to relocation.

## Current research

**Can delay and cost overrun in public works be predicted before funding is approved?**
For my PhD I built an audited Python pipeline linking 108,608 EU cohesion-fund records (OpenCoesione and OpenCUP) and modelled the 33,929 public works among them with CatBoost and SHAP.

- Trained on projects up to 2017 and tested on 2018–2020: 48% of the projects the model ranked in its riskiest 10% were delayed or over budget, against 35% across all projects (AUC 0.57, against 0.50–0.53 for budget-only rules).
- A separate model that knows only each project's funding programme reaches AUC 0.70, so early risk screening should start at programme level.

The thesis code is private until the defence.

## Projects

| Repository | What it does |
|---|---|
| [corporate-valuation-ma-intelligence](https://github.com/Rasec01/corporate-valuation-ma-intelligence) | Values Activision Blizzard as of the last trading day before Microsoft's offer, from public filings only (cited three-statement forecast, DCF, multiples), then the deal from Microsoft's side; on the bankers' own inputs the DCF lands about 1% from their published range, and with Activision's actual 2022 earnings the deal model gives Microsoft's reported pro forma EPS. [Investment memo](https://github.com/Rasec01/corporate-valuation-ma-intelligence/blob/main/docs/MEMO.md) |
| [strategic-capital-allocation](https://github.com/Rasec01/strategic-capital-allocation) | Five-year plan, project selection and funding for Procter & Gamble from its SEC filings: budget vs actual, mixed-integer capital allocation, Monte Carlo and stress tests, with an Excel model and a Power BI report. The projects are hypothetical. [Interactive dashboard](https://cesarglez.com/capital.html) |
| [commercial-due-diligence-growth-strategy](https://github.com/Rasec01/commercial-due-diligence-growth-strategy) | Market-entry study: where should Basic-Fit put its next 100 clubs, Spain, Portugal or Mexico? Market size, competitors, unit economics, build, buy or franchise, and scenarios, from official statistics and company filings. [Slide deck](https://github.com/Rasec01/commercial-due-diligence-growth-strategy/blob/main/Basic-Fit_market_entry_deck.pdf) |
| [ai-financial-due-diligence](https://github.com/Rasec01/ai-financial-due-diligence) | Reads 10-K filings and extracts the statements, covenants, MD&A claims and accounting red flags, every number cited to its exact place in the filing; checked against 566 hand-checked values (0 wrong), and its verifier catches 97% of 178 planted false claims |
| [Quant-research-framework](https://github.com/Rasec01/Quant-research-framework) | Fama-French five-factor research: factor-tilt portfolios tested walk-forward against the market, with transaction costs |
| [portfolio-optimizer](https://github.com/Rasec01/portfolio-optimizer) | Wealth-management workflow from client suitability to investment policy, goal-based allocation (Black-Litterman, CVaR), retirement Monte Carlo with taxes, withdrawal strategies and multi-currency portfolios, rebalancing and client report; plus the original mean-variance optimiser |
| [Market-prediction-system](https://github.com/Rasec01/Market-prediction-system) | Random-forest forecasts of five-day returns, tested walk-forward with an embargo and transaction costs |
| [credit-risk-pd-model](https://github.com/Rasec01/credit-risk-pd-model) | Probability-of-default model for companies: WoE scorecard, gradient-boosting challenger and a bank-style validation report |

## Before research

Ten years in financial advisory and wealth management in Mexico City:

- **St. James International** (2015–2021): about 60 clients and USD 45M in client assets; factor-tilt allocation with a Fama-French five-factor model; risk and allocation models in Python and R that cut preparation from more than four hours per client to under 30 minutes; most profitable portfolios in the firm in 2016–18, first of 20 advisers.
- **Tu Casa Express** (2012–2015): took the lowest-performing mortgage branch to first place nationally.

## Tools

Python (pandas, scikit-learn, CatBoost, SHAP) · R · SQL · Power BI · Excel/VBA · financial modelling and valuation

**Certifications:** FMVA and FTIP (CFI, 2026) · CFA Level I candidate, February 2027
**Languages:** Spanish (native), English (C2), French (C1), Chinese (HSK 3)

## Contact

[LinkedIn](https://www.linkedin.com/in/cesar-gonzalez-01/) · [cesarglez.com](https://cesarglez.com)
