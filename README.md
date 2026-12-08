# CA Household Paycheck & Tax Calculator

A single-file, client-side California paycheck and household tax calculator built for public employees. No server, no tracking, no ads — open `index.html` in any browser and it works.

---

## Features

### Paycheck breakdown
- Full per-paycheck itemization of every deduction and tax line
- Supports **weekly, bi-weekly, semi-monthly, and monthly** pay frequencies
- Health plan premiums entered **monthly** (auto-divided by pay frequency)
- All other deductions entered **per pay period**
- Overtime section with **auto-calculation** from hourly rate × hours, or manual annual entry

### Pre-tax deductions
- Medical, dental, vision (monthly)
- HSA, FSA, life/disability, commuter/parking, other Section 125 (per period)
- **Defined-benefit pension contribution** (CalPERS, STRS, PERS, or any DB plan) as a % of base salary
- **Employer Pick-Up / EPMC toggle (§414(h)(2)):** correctly separates contributions excluded from both federal and CA wages vs. standard employee contributions that are pre-tax federally but **taxable for CA** — the single most common source of CA tax calculation errors for public employees

### Retirement accounts
- **457(b)** — Traditional and Roth; traditional deferrals are pre-tax for both federal and California (CA conforms to 457(b) deferrals)
- **401(k) / 401(a)** — Traditional and Roth with employer match
- Live annual total display with IRS contribution limit warnings ($24,500 for 2026; catch-up +$8,000 at 50+, +$11,250 at ages 60–63)
- Projected retirement balance using compound growth (zero-return safe formula)
- 4% annual drawdown estimate

### Dependent & tax credits
- **Child Tax Credit** — $2,200/child under 17 (2026), with MAGI-based income phase-out
- **Credit for Other Dependents** — $500/each
- **Child & Dependent Care Credit** — full 14-tier IRS §21 rate table (20–35%)
- **CA Child & Dependent Care Credit** — full 9-tier R&TC §17052.6 table
- **CA Young Child Tax Credit (YCTC)** — $1,117/child under 6, with CA EITC income gate applied
- **CA Dependent Exemption Credit** — $491/dependent (2026)

### Taxes
- **2026 federal income tax brackets** and standard deductions (IRS Rev. Proc. 2025-32)
- **2026 California FTB rate schedules** (Schedules X/Y/Z), standard deduction, and exemption credits; 1% Mental Health Services Tax over $1M
- Social Security / OASDI (6.2%, 2026 wage base $184,500) — toggle to exempt
- Medicare (1.45% standard + 0.9% Additional Medicare Tax above $200k single / $250k MFJ) — correct MFJ threshold
- CA SDI (1.3% for 2026, no wage base cap) — toggle to exempt

### Couple / household mode
- **Side-by-side Person A and Person B** — completely independent income, deductions, accounts, and dependents
- Each person has their own pay frequency, filing status, SS/SDI exemption, and deduction structure
- **True MFJ joint tax estimate:** combines both incomes on a single joint return and compares against individual withholding — flags under- or over-withholding so you can adjust W-4 Step 3 before filing
- Dependent credits combined correctly for the joint return
- **Social Security spousal benefit note** with WEP/GPO warnings where applicable
- Combined retirement account summary

### Single mode
Collapses to one person — no clutter.

### Print / PDF
Print button in the header. Results are print-styled — browser print or Save as PDF works cleanly.

---

## Tax accuracy notes

| Item | Implementation | Source |
|---|---|---|
| Federal brackets & std deduction (2026) | Single $16,100 / MFJ $32,200 / HOH $24,150; 7 brackets per filing status | IRS Rev. Proc. 2025-32 |
| Child Tax Credit | $2,200 per child; phase-out above $200k single / $400k MFJ | IRS Rev. Proc. 2025-32 |
| CA brackets & std deduction (2026) | FTB Schedules X/Y/Z; std deduction $5,900 single / $11,800 MFJ & HOH | FTB Tax News, Oct 2026 |
| CA exemption credits (2026) | $158 single/HOH, $316 joint, $491 per dependent | FTB Tax News, Oct 2026 |
| CA SDI | 1.3%, no wage cap | EDD |
| Social Security wage base | $184,500 | SSA / IRS Notice 2025-67 |
| 401(k)/457(b) | $24,500; catch-up $8,000 (50+), $11,250 (60–63); pre-tax federal and CA | IRS Notice 2025-67; R&TC §17551 |
| HSA in California | Added back to CA taxable income (CA does not conform to HSAs) | R&TC §17215.4 |
| Pension pickup (§414(h)(2)) | Toggle: excluded from fed+CA vs. excluded from federal only | |
| Medicare surcharge withholding | 0.9% above $200k regardless of filing status | IRS Pub 15 |

**Other states:** California and federal figures are verified against the sources above. The other 49 states have **not** yet been re-verified and should be treated as estimates.

Other implemented rules: CTC phase-out uses MAGI (federal taxable wages as proxy); federal Child & Dependent Care Credit uses the full 14-tier IRS rate table; CA dependent-care credit uses the FTB tiered table (0% above $100k); CA Young Child Tax Credit is applied only below an approximate CA EITC income ceiling (the $1,117 amount is **not yet re-verified for 2026**); retirement-account projections use a zero-return-safe future-value formula.

---

## Usage

1. Download or clone the repository
2. Open `index.html` in any modern browser
3. No installation, no dependencies, no internet required after the Google Fonts load

```bash
git clone https://github.com/YOUR_USERNAME/ca-paycheck-calculator.git
cd ca-paycheck-calculator
open index.html   # macOS
# or just double-click index.html in your file manager
```

To host on GitHub Pages: push to a repository and enable **Settings → Pages → Deploy from branch → main / root**.

---

## Repository structure

```
/
├── index.html      # Complete self-contained calculator (HTML + CSS + JS)
└── README.md       # This file
```

All logic is in a single file for maximum portability. No build step, no npm, no frameworks.

---

## Disclaimer

This calculator is for **illustrative planning purposes only** and does not constitute tax, legal, or financial advice. Figures are estimates based on 2024–25 tax schedules and IRS/FTB rules as of the date of publication. Tax law changes frequently — verify current rates with the IRS (irs.gov) and California FTB (ftb.ca.gov). For official paycheck calculations, consult your employer's payroll department. For tax filing, consult a licensed CPA or tax professional.

---

## Contributing

Issues and pull requests welcome. If you spot a tax calculation error, please open an issue with:
- The specific field/formula you believe is wrong
- The correct value and source (IRS publication, FTB guidance, etc.)

---

*Built with plain HTML, CSS, and vanilla JavaScript. No tracking. No data leaves your browser.*
