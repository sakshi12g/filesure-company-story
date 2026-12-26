# Company Story | filesure.

**Live:** https://filesure-company-story-five.vercel.app/  
**Repo:** https://github.com/sakshi12g/filesure-company-story

Turns messy MCA filings into a clear company story — with audit findings, not just charts.

## Demo company
Tarangini Packaging Private Limited (sample data): incorporated 11 Jul 2016, latest revenue ₹11.25 Cr, profit margin 9.1%, CAGR 67.2%.

## Features
- Story in 60 seconds + KPIs + directors / shareholders / loan status / data health (3 High, 3 Warnings, 7 missing)
- Financial chart: revenue & profit by year, Lakhs/Crores toggle, FY23-24 suspect-unit preview (unverified, raw unchanged)
- Audit (9 findings): duplicate S1081, revised S1166→S1171, missing FY20-21, mixed units, loan repaid before registration, late filing
- Compliance matrix year-by-year
- Timeline: filter, sort, superseded badge, raw JSON per filing
- Load JSON: paste/upload your own filings, invalid JSON handled safely, reset to sample
- How it works: parse → normalize → audit → story

## Tech
React, Vite, Recharts, lucide-react, Tailwind CSS. Audit engine separated from UI (`src/lib/auditFilings.ts`).

## Run locally
```bash
npm install
npm run dev
```
Or open the live link / `index.html`.

## AI chats
Full unedited exports in `ai-chats/`.
