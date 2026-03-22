# BRRRR Calculator — Fix & Flip, Then Rent After

## Overview

The BRRRR (Buy, Rehab, Rent, Refinance, Repeat) calculator models the full cycle of purchasing a distressed property, renovating it, renting it out, and then refinancing into a long-term DSCR loan based on the After Repair Value (ARV). The primary goal is to recover as much of the initial capital as possible through the refinance, while generating positive monthly cashflow from the rental.

This calculator combines elements of both the **Fix & Flip** (acquisition phase) and **DSCR rental** (refinance phase) strategies.

---

## Inputs

### Buy & Rehab Section

| Input | Type | Format | Default | Description |
|-------|------|--------|---------|-------------|
| Purchase Price | Currency | `$` prefix | $150,000 | The acquisition cost of the property |
| Rehab Cost | Currency | `$` prefix | $40,000 | Total renovation costs |
| After Repair Value (ARV) | Currency | `$` prefix | $250,000 | Expected value after renovations |
| Term (months) | Dropdown | Select | 12 months | Rehab/bridge loan duration. Options: 6, 12, or 18 months |

### Borrower Section

| Input | Type | Format | Default | Description |
|-------|------|--------|---------|-------------|
| Credit Score | Dropdown | Select | 750+ | Credit band selection. Options: 750+, 725–749, 700–724, 680–699, 660–679 |
| Flips in Last 3 Years | Dropdown | Select | 5+ | Experience level. Options: 1–4 flips, 5+ flips |

### Financing Section

| Input | Type | Format | Default | Description |
|-------|------|--------|---------|-------------|
| Down Payment (LTV) | Dropdown | Select | 5% down | Available options depend on credit score + experience (see LTV Qualification below) |

### Rent & Expenses Section

| Input | Type | Format | Default | Description |
|-------|------|--------|---------|-------------|
| Monthly Rent | Currency | `$` prefix | $2,000 | Expected monthly rental income after rehab |
| Property Taxes | Currency | `$/mo` suffix | $250 | Monthly property tax amount |
| Insurance | Currency | `$/mo` suffix | $125 | Monthly insurance premium |
| HOA | Currency | `$/mo` suffix | $0 | Homeowners association fee |
| Other Expenses | Currency | `$/mo` suffix | $0 | Any other monthly expenses |
| Property Management Toggle | Boolean | Toggle | Off | Enable/disable management fee |
| Management Rate | Percentage | `%` suffix | 8% | Percentage of rent charged for management (only visible when toggle is on, max 20%) |

### Refinance Terms (Fixed / Non-Editable — Displayed to User)

| Parameter | Value |
|-----------|-------|
| Refi LTV | 75% (fixed) |
| Refi Term | 30 years (fixed) |
| Closing Costs | 4% of refi loan amount (fixed) |

---

## Fixed Constants & Assumptions

| Constant | Value | Notes |
|----------|-------|-------|
| BRRRR Refi Base Rate | 8.50% | DSCR refi base rate (different from purchase DSCR) |
| Refi LTV | 75% | Maximum LTV for refinance, based on ARV |
| Refi Term | 30 years | Fully amortizing loan |
| Closing Costs | 4% | Of the new refi loan amount |
| 95% LTV (Acquisition) | Credit 750+ AND 5+ flips | Both conditions must be met |

### Credit Score Rate Adjustments (Refi Rate)

| Credit Band | Adjustment | Resulting Refi Rate |
|-------------|-----------|---------------------|
| 750+ | +0.00% | 8.50% |
| 725–749 | +0.25% | 8.75% |
| 700–724 | +0.50% | 9.00% |
| 680–699 | +0.75% | 9.25% |
| 660–679 | +1.00% | 9.50% |

### LTV Qualification Logic (Acquisition Phase)

- **95% LTV (5% down):** Available ONLY when credit band is `750+` AND flip experience is `5+`
- **90% LTV (10% down):** Default maximum for all other combinations
- When qualification changes (credit or experience), the down payment resets to the first valid option

---

## Calculations

All calculations are performed only when `purchasePrice > 0` AND `arv > 0` AND `monthlyRent > 0`.

### Step 1: Total Investment

```
totalInvestment = purchasePrice + rehabCost
```

### Step 2: Refi Loan Amount

```
refiLoanAmount = ARV × 0.75
```

### Step 3: Refi Interest Rate

```
refiRate = 8.50% + creditAdjustment
```

### Step 4: Closing Costs

```
closingCosts = refiLoanAmount × 0.04
```

### Step 5: Cash Back at Refi

```
cashBackAtRefi = refiLoanAmount - closingCosts
```

### Step 6: Cash Left in Deal

```
cashLeftInDeal = max(0, totalInvestment - cashBackAtRefi)
```

*This is the key BRRRR metric — ideally this is $0 or close to $0, meaning all capital has been recycled.*

### Step 7: Management Cost

```
managementCost = managementEnabled ? monthlyRent × (managementRate / 100) : 0
```

### Step 8: Expenses

```
pitiaExpenses = taxes + insurance + hoa
totalExpenses = pitiaExpenses + otherExpenses + managementCost
```

### Step 9: Monthly Refi Payment (Fully Amortizing)

```
r = refiRate / 100 / 12
n = 30 × 12
refiMonthlyPayment = refiLoanAmount × (r × (1 + r)^n) / ((1 + r)^n - 1)
```

### Step 10: DSCR

```
totalPitia = refiMonthlyPayment + pitiaExpenses
DSCR = monthlyRent / totalPitia
```

*DSCR uses only P&I + Taxes + Insurance + HOA. Management and "other expenses" are excluded from DSCR.*

### Step 11: Monthly Cashflow

```
monthlyCashflow = monthlyRent - totalExpenses - refiMonthlyPayment
```

### Step 12: Annual Cashflow

```
annualCashflow = monthlyCashflow × 12
```

### Step 13: Cash-on-Cash Return

```
cashOnCashReturn = cashLeftInDeal > 0 ? (annualCashflow / cashLeftInDeal) × 100 : Infinity
```

*If cash left is $0 or less, the return is infinite (displayed as "∞").*

---

## Outputs

### Primary KPIs (Large Cards)

| Output | Description | Color Logic |
|--------|-------------|-------------|
| Cash Left in Deal | Capital still trapped after refi | Green if ≤ $0 ("All capital recycled!"), Amber if < $20,000 ("Still trapped"), Default otherwise |
| Monthly Cashflow | Rent minus all expenses minus refi payment | Green if ≥ 0, Red if negative |

### Financial Summary KPIs

| Output | Description | Color Logic |
|--------|-------------|-------------|
| DSCR Ratio | Debt Service Coverage Ratio | Blue if > 1.3, Green if ≥ 1.21, Amber if ≥ 1.0, Red if < 1.0 |
| Cash Back at Refi | Cash returned at refinance, net of closing costs | Primary (blue) styling |
| Annual Cashflow | monthlyCashflow × 12 | Green if ≥ 0, Red if negative |

### Detail KPIs

| Output | Description |
|--------|-------------|
| Total Investment | Purchase price + rehab cost |
| Refi Loan | 75% of ARV |
| Cash-on-Cash | Annual return on cash left in deal (∞ if cash left ≤ 0) |

---

## Deal Health Scoring

### Scoring Logic

**Starting score: 50**

1. **Cash Left in Deal**
   - ≤ $0 → +25 points ("All cash recycled — infinite cash-on-cash return potential")
   - < $20,000 → +10 points ("Minimal cash left in deal")
   - ≥ $20,000 → −10 points ("Significant capital still trapped in the deal")

2. **Monthly Cashflow**
   - > $300 → +20 points ("Strong recurring cashflow")
   - > $0 → +5 points ("Positive cashflow — but thin margin")
   - ≤ $0 → −20 points ("Negative cashflow after refi — reconsider numbers")

### Health Tiers

| Score Range | Level | Label |
|-------------|-------|-------|
| 85–100 | Excellent | Blue indicator |
| 65–84 | Good | Green indicator |
| 40–64 | Fair | Amber/Yellow indicator |
| 0–39 | Poor | Red indicator |

---

## Disclaimer

All results are estimates only and do not constitute a commitment to lend. Rates shown are illustrative. Actual terms may vary. The refi phase assumes a cash purchase and rehab, then refinance at ARV. Contact Prime Loan Advisors for a personalized quote and pre-approval.
