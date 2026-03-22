# Rate & Term Refinance Calculator

## Overview

The Rate & Term Refinance calculator helps investors evaluate whether refinancing an existing investment property loan into a new DSCR loan at a lower rate would be financially advantageous. It compares the current mortgage payment to a new payment and calculates monthly savings, breakeven timeline (how long to recoup closing costs), and lifetime savings over the new 30-year term. It also evaluates DSCR and ongoing cashflow under the new loan terms.

This calculator does **not** extract equity — it is strictly a rate-and-term refinance where the existing balance (plus closing costs) is rolled into a new loan.

---

## Inputs

### Current Loan Section

| Input | Type | Format | Default | Description |
|-------|------|--------|---------|-------------|
| Current Loan Balance | Currency | `$` prefix | $350,000 | Remaining balance on the existing mortgage |
| Current Rate | Percentage | `%` suffix | 9.5% | Current interest rate on the existing loan (max 20%) |
| Remaining Term (years) | Number | Integer | 27 | Years remaining on the current loan |

### Property & Income Section

| Input | Type | Format | Default | Description |
|-------|------|--------|---------|-------------|
| Current Property Value | Currency | `$` prefix | $500,000 | Estimated current market value |
| Monthly Rent | Currency | `$` prefix | $2,500 | Total monthly rental income |

### Monthly Expenses Section

| Input | Type | Format | Default | Description |
|-------|------|--------|---------|-------------|
| Property Taxes | Currency | `$/mo` suffix | $250 | Monthly property tax amount |
| Insurance | Currency | `$/mo` suffix | $125 | Monthly insurance premium |
| HOA | Currency | `$/mo` suffix | $0 | Homeowners association fee, if applicable |
| Other Expenses | Currency | `$/mo` suffix | $0 | Any additional monthly expenses |

### New Loan Terms Section

| Input | Type | Format | Default | Description |
|-------|------|--------|---------|-------------|
| Credit Score | Dropdown | Select | 750+ | Credit band selection. Options: 750+, 725–749, 700–724, 680–699, 660–679 |

---

## Fixed Constants & Assumptions

| Constant | Value | Notes |
|----------|-------|-------|
| DSCR Base Rate | 6.25% | Base rate for 750+ credit |
| New Loan Term | 30-year fixed | Fully amortizing |
| Closing Costs | 4% | Of current loan balance (high-end estimate), rolled into new loan |

### Credit Score Rate Adjustments

| Credit Band | Adjustment | Resulting Rate |
|-------------|-----------|----------------|
| 750+ | +0.00% | 6.25% |
| 725–749 | +0.25% | 6.50% |
| 700–724 | +0.50% | 6.75% |
| 680–699 | +0.75% | 7.00% |
| 660–679 | +1.00% | 7.25% |

---

## Calculations

All calculations are performed only when `currentBalance > 0` AND `currentRate > 0` AND `monthlyRent > 0`.

### Step 1: Current Payment

```
currentPayment = amortized payment on currentBalance at currentRate over remainingTerm years
```

*Uses the standard amortization formula: P × [r(1+r)^n] / [(1+r)^n - 1]*

### Step 2: Closing Costs

```
closingCosts = currentBalance × 0.04
```

### Step 3: New Loan Amount

```
newLoanAmount = currentBalance + closingCosts
```

*Closing costs are rolled into the new loan, increasing the principal.*

### Step 4: New Rate

```
newRate = 6.25% + creditAdjustment
```

### Step 5: New Payment

```
newPayment = amortized payment on newLoanAmount at newRate over 30 years
```

### Step 6: Monthly Savings

```
monthlySavings = currentPayment - newPayment
```

### Step 7: Annual Savings

```
annualSavings = monthlySavings × 12
```

### Step 8: Breakeven (months)

```
breakevenMonths = monthlySavings > 0 ? closingCosts / monthlySavings : Infinity
```

*How many months of savings it takes to recoup the closing costs.*

### Step 9: Lifetime Savings

```
lifetimeSavings = (monthlySavings × 30 × 12) - closingCosts
```

### Step 10: Expenses & NOI

```
pitiaExpenses = taxes + insurance + hoa
totalMonthlyExpenses = pitiaExpenses + otherExpenses
noi = monthlyRent - totalMonthlyExpenses
```

### Step 11: DSCR

```
totalPitia = newPayment + pitiaExpenses
DSCR = monthlyRent / totalPitia
```

*DSCR uses the new loan's P&I + Taxes + Insurance + HOA. "Other expenses" are excluded from DSCR.*

### Step 12: Monthly Cashflow

```
monthlyCashflow = noi - newPayment
```

### Step 13: Annual Cashflow

```
annualCashflow = monthlyCashflow × 12
```

### Step 14: LTV

```
ltv = (newLoanAmount / propertyValue) × 100
```

---

## Outputs

### Primary KPIs (Large Cards)

| Output | Description | Color Logic |
|--------|-------------|-------------|
| DSCR Ratio | Debt Service Coverage under new loan | Blue if > 1.3, Green if ≥ 1.21, Amber if ≥ 1.0, Red if < 1.0 |
| Monthly Cashflow | Rent - expenses - new payment | Green if ≥ 0, Red if negative |

### Payment Comparison KPIs

| Output | Description |
|--------|-------------|
| Current Payment | Existing monthly P&I payment (shows current rate) |
| New Payment | Proposed monthly P&I payment (shows new rate) |
| Monthly Savings | Difference between current and new payment. Green if positive, Red if negative |

### Loan & Financial Detail KPIs

| Output | Description |
|--------|-------------|
| New Loan Amount | Including rolled-in closing costs |
| Closing Costs | 4% of current balance |
| LTV | New loan amount / property value |

### Breakeven & Lifetime KPIs

| Output | Description |
|--------|-------------|
| Breakeven | Months to recoup closing costs (or "N/A" if savings ≤ 0) |
| Lifetime Savings | Total savings over 30 years, net of closing costs |

---

## Deal Health Scoring

### Scoring Logic

**DSCR-based initial score:**

| DSCR Range | Base Score | Reason |
|------------|-----------|--------|
| ≥ 1.3 | 90 | "Prime refinance — DSCR above 1.3x with excellent cashflow coverage" |
| 1.21–1.29 | 72 | "Solid refinance — DSCR between 1.21x and 1.3x with good cashflow" |
| 1.0–1.20 | 45 | "Refinance viable — DSCR between 1.0x and 1.2x, but margins are tight" |
| < 1.0 | 20 | "DSCR below 1.0 — rental income does not cover new debt service" |

**Savings adjustments:**
- Monthly savings > $300 AND breakeven < 24 months → +5 points ("Significant monthly savings with a fast breakeven timeline")
- Monthly savings > $0 AND breakeven < 60 months → no score change, add reason: "Positive monthly savings — refinance reduces your cost of capital"
- Monthly savings ≤ $0 → −5 points ("Payment increases — current terms may be more favorable")

**Rate adjustment:**
- Rate > 10% → −5 points

### Health Tiers

| Score Range | Level | Label |
|-------------|-------|-------|
| 85–100 | Excellent | Blue indicator |
| 65–84 | Good | Green indicator |
| 40–64 | Fair | Amber/Yellow indicator |
| 0–39 | Poor | Red indicator |

---

## Disclaimer

All results are estimates only and do not constitute a commitment to lend. Rates shown are illustrative. Actual terms may vary. Closing costs are a high-end estimate at 4% of balance, rolled into the new loan. Contact Prime Loan Advisors for a personalized quote and pre-approval.
