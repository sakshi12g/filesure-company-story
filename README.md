# FileSure Take-Home: A Company's Story

An interactive, single-page web app that turns raw corporate filings JSON into a clear, readable story for CAs, lawyers, and business owners—while automatically catching and explaining hidden data quality issues.

- **Live Page:** https://sakshi12g.github.io/filesure-company-story/
- **Dataset:** Tarangini Packaging Private Limited (sample/fictional data provided by FileSure)

## Data Quality Issues Found & How They Were Handled

| Issue | Filing ID(s) | What Was Wrong | How the App Handles It |
| :--- | :--- | :--- | :--- |
| **Duplicate filing & date format** | `S1081` | FY 2018-19 Accounts appeared twice, once with `29/10/2019` and once with `2019-10-29`. | Normalizes dates to ISO `YYYY-MM-DD` and deduplicates by ID so figures aren't double-counted. |
| **Mixed monetary units** | `S1014`, `S1204`, others | Filings switch between `rupees`, `lakhs`, and `crores`. | Converts every amount to raw INR internally before charting or calculating growth/margins. |
| **Probable unit typo** | `S1239` | FY 2023-24 is labeled `lakhs` (`8.91`) right between `₹6.38 Cr` and `₹11.25 Cr`. | Flags as critical and provides a toggle to compare raw reported vs. crores-adjusted trends. |
| **Missing financial year** | FY `2020-21` | No Accounts filing submitted between FY 2019-20 and FY 2021-22. | Renders an explicit dashed gap on both the chart and timeline instead of estimating. |
| **Revised accounts** | `S1166` → `S1171` | Two filings exist for FY 2021-22 (`S1171` marked `"Revised"`). | Uses the revised filing in KPIs/charts while recording the superseded original and exact delta. |
| **Impossible loan date** | `S1102` vs `S1190` | Loan repaid (`2019-06-30`) is dated nearly 7 months before loan registered (`2020-01-20`). | Flagged as a critical chronological error on the audit panel and timeline. |
| **Missing annual returns** | Multiple years | Annual return filings only exist for FY 2016-17, 2017-18, and 2022-23. | Logged under Info for compliance visibility; shareholder count uses latest available return. |

## Features
- **Executive Hero & KPIs:** 1-minute plain-English summary, active directors, shareholders, latest revenue, net profit, and net margin.
- **Interactive Chart:** Normalized Revenue & Profit bars with a Net Margin % overlay, `₹ Lakhs` / `₹ Crores` unit toggle, and FY 2023-24 typo toggle.
- **Filterable Audit & Timeline:** One-click filter pills for issue severity and event categories.
- **Edge-Case Tester:** Built-in **Load / Test JSON** drawer with presets for **Empty**, **Malformed JSON**, and a **500-Row Stress Test**.
- **Print / Export PDF:** Clean `@media print` styling for sharing reports.

## How to Run
Zero build step required. Simply open `index.html` in any browser (or serve via GitHub Pages).

## Repository Contents
- `index.html` — Complete application (HTML, Tailwind CSS CDN, Chart.js CDN, vanilla JS)
- `ai-chats/` — Unedited Markdown exports of AI conversations used to build this project
