---
version: "1.1.0"
name: tax-filing
description: >
  End-to-end corporate and personal tax preparation: data gathering from Xero/bank statements/Gmail/Obsidian/Google Drive,
  P&L generation, IRS compliance analysis, tax calculation, document staging, and payment guidance.
  Use this skill when the user mentions tax filing, tax preparation, P&L report, Form 1120, Form 1040,
  corporate tax, personal tax return, Sorsher, accountant meeting, tax deadline, estimated tax payment,
  IRS payment, extension filing, 1099, W-2, bank statement analysis for taxes, constructive dividends,
  home office deduction, or any tax-year financial preparation. Also activate when the user wants to
  analyze business expenses, calculate tax liability, prepare audit documentation, or generate invoices
  for foreign contractors. This skill handles both C-Corp (Form 1120) and personal MFJ (Form 1040) returns.
---

# Tax Filing

Two returns each year: the company's **Form 1120** (Delaware C-Corp operating from Florida, cash basis) and Anton's personal **Form 1040 MFJ** with three children. The accountant is **Sorsher**. Tax figures change yearly, so look up the current year's brackets, standard deduction, credits and caps before calculating. [references/irs-knowledge.md](references/irs-knowledge.md) has the rules that have mattered here.

## Where the data is

- **Obsidian** `~/Projects/Obsidian/personal-docs/`: search tax, filing, 1099, W-2, P&L, Sorsher, EIN, EFTPS. Read `wiki/synthesis/tax-*` and any `chase-*-full-analysis.md` (an existing categorized bank analysis; reuse it). Prior-year prep notes and the accountant portal and EFTPS credentials live here.
- **Google Drive** `~/Library/CloudStorage/GoogleDrive-anton.abyzov@gmail.com/My Drive/02_Areas/Finance-&-Legal/Tax/{year}-Tax-Filing/` (has `Filed-Forms/`; personal returns in the sibling `Personal Taxes/`): W-2s, 1099s, bank statements, prior returns, invoices, contracts. Also check `~/Downloads/`.
- **Gmail**: Sorsher correspondence (extension status, appointments, portal links); W-2 notices (ADP, Gusto); 1099s (Ascen, KForce, Robinhood, BofA); Xero, Hetzner and Cloudflare invoices; Delaware franchise tax.
- **Tax project** `~/Projects/github/abyzov-easychamp-tax-filing/`: per-year output, e.g. `output/2025-closeout-summary.md` (what was filed, paid and still owed) and later status updates. Read the latest before starting a new year.
- **Xero** (OAuth2 custom connection): org settings, chart of accounts, contacts, plus per-year bank transactions, journals, invoices, payments and reports. The API cannot see bank **statement lines** (unreconciled items); it returns matched transactions only. Use the bank PDFs for the rest.

These sources are independent. Search them in parallel.

## Classification rules (Anton's books)

- **Start from the prior-year 1120** and reuse Sorsher's category structure: Line 13 salaries (from the Gusto W-2 package), Line 17 taxes and licenses (Delaware Division of Revenue), Line 22 advertising (foreign marketing agencies, HYPE/accelerator programs, local tournament promotion), Line 16 rents (Sorsher's filed 2025 return moved the $18,000 home office here from Line 26, so the same $18,000 goes on Anton's personal Schedule E; closeout item 6), Line 26 other deductions. Line 26 detail: Computer & Internet, Travel, Business Meals (50%), Marketing & Promotion, Insurance, Legal & Professional, Licenses & Permits, Office, Automobile, Home Office Reimbursement, Misc.
- **Revenue** is C2C consulting deposits (KForce, Ascen, KPG99 and similar) plus platform fees. C2C through the corp often has no 1099-NEC; deposits plus invoices are proof. Check whether a 1099 shows the corp's EIN or Anton's SSN, which decides the return it belongs on.
- **Not revenue:** owner Zelle transfers in (capital contribution, Director's Loan account **2700**), card returns, credit-card cash redemptions, family transfers, and soccer or personal Zelle payments.
- **Mortgage, HOA, utilities and personal subscriptions paid from the business account** are constructive dividends (shareholder distributions), not deductions. The home-office share is deductible only through an accountable plan resolution under IRC 62(c) ([references/home-office-resolution.md](references/home-office-resolution.md)). This is the largest legitimate saving available.
- **Gusto deposits** were client payments routed through Gusto, not self-payroll, unless the Gusto W-2 package shows a W-2 to Anton. Check before classifying.
- **Cash basis**: an expense counts in the year it was paid, whatever the service date.
- **Optimization moves**: reclassify AI/software subscriptions to Computer & Internet or R&D, split travel from meals (meals 50%), separate insurance from professional fees, add business mileage at the current IRS rate with a log, and avoid piling everything on one line.

## Deliverables

- **P&L PDF**: fill [references/pnl-template.html](references/pnl-template.html) with revenue by client, expenses by category, net income, a tax box and a year-over-year table. Render with `"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless --disable-gpu --print-to-pdf=out.pdf in.html`. Without Chrome, use `pandoc --pdf-engine=pdflatex` or `wkhtmltopdf`.
- **Supporting invoices** for foreign advertising providers and accelerator programs: quarterly, from [references/invoice-template.html](references/invoice-template.html), with the provider's tax ID and address and the payment method (bank transfer or cash).
- **Audit evidence map**: every P&L line with amount, supporting file path, risk (LOW/MEDIUM/HIGH) and any action needed. Flag missing documents as CRITICAL (blocks filing), MEDIUM or LOW.
- **Upload staging** at `~/Desktop/Sorsher-Upload-{year}/`, mirroring the portal. Corporate: P&L, W-2 packages, Good Standing certificate, 940/941, bank statements, invoices, 1099s. Personal: W-2, mortgage 1098.

Risk review covers the advertising share of revenue and its trend, reasonable officer compensation, constructive dividends (the top audit risk), personal holding company exposure (check whether contracts name the corp or Anton), accumulated earnings, and foreign payments (W-8BEN, 1042-S, FBAR).

## Payment

- Check EFTPS (eftps.gov) first; the enrollment details are in the vault note `EFTPS EasyChamp corporate estimated taxes.md` (Credentials-Secrets-Passwords/Banking-Financial/United-States). If the enrollment is "Through Financial Institution" it is view-only and cannot pay; use IRS Direct Pay.
- **IRS Direct Pay** (bank ACH from the Chase business account): irs.gov/payments/direct-pay, "Bank account (Direct Pay)", then **"Pay individual tax"** with officer SSN verification; that page accepts Form **1120** and is the path that worked for the 2025 balance on 2026-04-14 (the CP161 note says a sub-agent wrongly claimed Direct Pay does not take 1120). Reason **Extension** for a balance paid with the extension (period **December**, year = the tax year), **Balance Due / CP Notice** for a notice. The CP161 penalty was paid 2026-05-21; its note records it as via the Direct Pay Business Portal. Fallbacks: Chase same-day wire, mailed check with the notice voucher.
- An extension (Form 7004) extends the time to file, not to pay. The 1120 balance is due April 15.
- **Quarterly estimates**: a C-Corp expecting $500 or more of tax must pay estimates on the 15th of the 4th, 6th, 9th and 12th months (Apr 15, Jun 15, Sep 15, Dec 15 for a calendar year). EasyChamp skipped them for 2025 and got CP161: a $107.46 penalty on $4,309 of tax, not abatable for reasonable cause (only a Form 2220 annualized/installment recalculation can reduce it). See `002 Areas/EasyChamp Business Operations/IRS CP161 - Form 1120 2025 Estimated Tax Penalty.md`. Each year, ask Sorsher for the next year's estimates and schedule them.
- Do not wait for a 1095-C; it is not needed to file.
- After paying: record the confirmation number in the Obsidian tax note, the tax project's output notes and on the P&L ("Balance due: $0.00, confirmation #..."); git commit and push the tax project; update Claude memory with the payment record.
