<p align="center">
  <img src="header.svg" width="100%" alt="Nadir Sayed. Market finance student, M1 Financial Markets, ESCE Paris. Open to internships and apprenticeships.">
</p>

I study market finance and I like numbers that reconcile. Two internships, in accounting and
in e-commerce, taught me month-end closes, reconciliations and variance analysis. I now apply
the same discipline to market positions: price them, explain the day's P&L, measure the risk,
and write down every assumption.

## Featured project

### [minibook](https://github.com/nadirsayed/minibook): a derivatives book, valued and risk-reported every business day

[![CI](https://github.com/nadirsayed/minibook/actions/workflows/ci.yml/badge.svg)](https://github.com/nadirsayed/minibook/actions/workflows/ci.yml)
[![Daily report](https://github.com/nadirsayed/minibook/actions/workflows/daily.yml/badge.svg)](https://github.com/nadirsayed/minibook/actions/workflows/daily.yml)

<table>
  <tr>
    <td width="50%" valign="top">
      <b>The book</b><br>
      A 5Y EUR interest rate swap, EUR/USD and USD/JPY forwards, and four European options
      on equity indices, traded on 2 November 2026.
      <br><br>
      <b>Every TARGET business day</b><br>
      Valuation from public data (ECB, U.S. Treasury, Japan MoF), Greeks and DV01, actual
      vs explained P&amp;L, 1-day 99% VaR and 97.5% ES by historical simulation, and a PDF
      risk report committed by GitHub Actions.
      <br><br>
      <b>How it is built</b><br>
      Curves, calendars, pricers and risk written from scratch with numpy and scipy.
      QuantLib is used only in the tests, as an independent cross-check. My role: scope,
      methods and decisions; code developed with an AI agent.
      <br><br>
      <a href="https://github.com/nadirsayed/minibook/tree/main/reports"><b>Daily reports</b></a> ·
      <a href="https://github.com/nadirsayed/minibook/blob/main/docs/methodology.md"><b>Methodology</b></a> ·
      <a href="https://github.com/nadirsayed/minibook/blob/main/docs/decisions.md"><b>Design decisions</b></a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/nadirsayed/minibook/tree/main/reports">
        <img src="https://raw.githubusercontent.com/nadirsayed/minibook/main/docs/img/report_page4.png" alt="Page 4 of the 11 November 2026 report: VaR and ES histogram, history and worst scenarios">
      </a>
    </td>
  </tr>
</table>

## Project blotter

| Project | What it does | Tools | Status |
|---|---|---|---|
| [**minibook**](https://github.com/nadirsayed/minibook) | Daily valuation, Greeks, P&L explain, VaR/ES and PDF report for a seven-instrument book | Python, numpy, scipy, GitHub Actions | 🟢 Live, daily since Nov 2026 |
| **Pre-registered market log** | Timestamped probabilities ahead of Fed, ECB and BoJ decisions, compared with market pricing and scored with the Brier score. Simulation only, no real capital | Python, Git | 🟡 In progress |

## Toolbox

- **Markets:** interest rate swaps, FX forwards, options and Greeks · zero curves, duration, DV01 · historical VaR, Expected Shortfall · P&L explain
- **Banking and control:** bank balance sheet, liquidity (LCR, NSFR), Basel · month-end close, reconciliations, variance analysis, reporting
- **Tools:** Python (pandas, numpy, matplotlib, automated tests) · Excel (pivot tables, XLOOKUP, SUMIFS, INDEX/MATCH) · Git and GitHub Actions · Power BI (Power Query, DAX) and SQL (basics)

## Background

- **SAMOUH**, Casablanca (2026): finance and accounting intern. Month-end closes, bank
  reconciliations, budget variance control by project.
- **The Kooples**, Paris (2025): e-commerce assistant intern. Weekly Excel reporting and
  variance analysis vs targets and prior year.
- **ESCE International Business School**, Paris: Programme Grande École, Financial Markets
  (graduating 2028). Exchange semester at **Kansai Gaidai University**, Osaka (Jan to May 2027).
  Science preparatory year at **Université de Montréal** (2022 to 2023).
- French and Arabic (native), English (C1, IELTS 7.0).

## Contact

Open to **internships and apprenticeships in finance** (France, Morocco or abroad). The role
and dates are on my CV.

[LinkedIn](https://www.linkedin.com/in/nadirsayed/)
