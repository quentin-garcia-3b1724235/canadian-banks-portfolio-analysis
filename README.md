# Canada's Big Six banks: portfolio performance, risk and AI commentary (2006–2025)

An analysis of an equal-weight portfolio of Canada's six largest banks (RBC, TD, Scotiabank, BMO, CIBC and National Bank) against the market, from January 2006 to December 2025. The work is done in Python, shown in an [interactive Tableau Public dashboard](https://public.tableau.com/app/profile/quentin.garcia/viz/CanadianBanksPortfolioDashboard/Dashboard), and includes monthly commentaries written by an open-source language model.

[![The Performance page of the dashboard](images/Dashboard.png)](https://public.tableau.com/app/profile/quentin.garcia/viz/CanadianBanksPortfolioDashboard/Dashboard)
## Key results

- **Growth:** $10,000 invested in the six-bank portfolio in January 2006 became $92,832 by December 2025 (11.8% a year), against $47,800 for the market ETF XIC (8.1% a year).
- **Risk-adjusted return:** the portfolio's Sharpe ratio (0.58) is higher than the market's (0.45), but the gap is not statistically significant (p-value 0.38): twenty years of data are not enough to prove it.
- **Diversification:** the six banks move together (average correlation 0.75), so holding all six only lowers volatility from 22.0% for a single bank to 19.5%.
- **Drawdowns:** the portfolio lost 54% between May 2007 and February 2009 and took 2.8 years to recover. In 2020, it lost 39%.
- **Markowitz optimization:** the weights that maximized the Sharpe ratio on 2006–2015 did about as well as equal weights on 2016–2025 (Sharpe ratio 0.81 against 0.83), and re-optimizing every year did not help either (p-value 0.71). The optimizer was checked three ways: its weakness here is estimation error, not the optimization.
- **A real ETF:** ZEB, an ETF that holds the same six banks, followed the portfolio closely over 2010–2025 (correlation 0.990) and returned 0.8 points less a year, mostly because of its fees.
- **AI commentary:** an open-source model (Qwen3.5-4B, run in Google Colab) writes a short commentary each month; the code fills in every number, and automatic checks verify each text. On the test period (2016–2025), all 120 texts passed the checks at the first attempt, and no error was found in the 20 months read by hand. See the [model card](MODEL_CARD.md).

## What is in the repository

- `notebooks/canadian_banks_analysis.ipynb`: the full analysis. Sections 1 to 5 cover the data, the quality checks, performance, diversification and risk; Section 6 the AI commentary; Section 7 the export for the dashboard.
- [`MODEL_CARD.md`](MODEL_CARD.md): the model card of the AI commentary (design, tests, limitations).
- `data/`: the prices and the other inputs (see `data/README.md`).
- `results/`: the logs of the AI commentary (generated texts, checks, blind comparison, hand review).
- The [Tableau Public dashboard](https://public.tableau.com/app/profile/quentin.garcia/viz/CanadianBanksPortfolioDashboard/Dashboard) has four pages: Performance, Risk, AI commentary and a weight simulator.

## Tools

Python (pandas, NumPy, SciPy, yfinance), Hugging Face Transformers in Google Colab, and Tableau Public.

## Limitations

- Twenty years is short for Sharpe ratios: each one has a standard error of about 0.2, so most differences between the banks are within the margin of error.
- The portfolio is rebalanced every month with no trading costs or taxes; the gap with ZEB shows that fees matter.
- The hand review and the blind comparison of the AI texts rely on one reader, the author. In use, a person would read each text before it is sent.
- Yahoo revises adjusted prices over time, so a new download can change the figures slightly.

## Data and licences

- Prices: Yahoo Finance, downloaded with the open-source library yfinance, which is not affiliated with Yahoo. The raw prices in `data/` are shared for educational, non-commercial use only, so that the results can be reproduced exactly; Yahoo's terms of use apply to them.
- Risk-free rate: 3-month Government of Canada Treasury bill yields, series TB.CDN.90D.MID. Source: Bank of Canada.
- Licence: the code is under the MIT licence (see `LICENSE`). It covers the code, not the data.

## How to run it

1. Open the notebook in Google Colab and connect your Google Drive (Section 0).
2. Run the sections in order. Section 6 loads the language model (Qwen/Qwen3.5-4B, revision 851bf6e) on a GPU: choose the free T4 GPU in Colab (Runtime → Change runtime type). A Hugging Face token is optional, since the model is public.
3. Section 7 writes the files used by the dashboard.

## Author

Quentin Garcia — [LinkedIn](https://www.linkedin.com/in/quentin-garcia-3b1724235)

## Résumé en français

Analyse d'un portefeuille à poids égaux des six grandes banques canadiennes face au marché, de 2006 à 2025 : performance, risque, diversification et optimisation de Markowitz, en Python, avec un tableau de bord Tableau Public et des commentaires mensuels rédigés par un modèle de langage open source. 10 000 $ placés en janvier 2006 sont devenus 92 832 $ fin 2025 (11,8 % par an), contre 47 800 $ pour le marché (XIC), mais l'écart de rendement ajusté du risque n'est pas statistiquement significatif.
