# Cash-Out Refinance Calculator

## Overview

The Cash-Out Refinance calculator helps investors determine how much cash they can extract from an existing investment property by refinancing into a new DSCR loan at a higher balance. Unlike the Rate & Term Refi calculator, this one is specifically designed to **pull equity out** of the property while maintaining a qualifying DSCR.

A key feature of this calculator is the **automatic LTV step-down** — if the DSCR falls below 1.0 at the maximum 75% LTV, the calculator progressively reduces the LTV by 1% until a qualifying DSCR is achieved. If no LTV produces a qualifying DSCR, the calculator displays a "No Cash Out Available" state.

---

## Inputs

### Property & Current Loan Section

| Input | Type | Format | Default | Description |
|-------|------|--------|---------|-------------|
| Estimated Home Value | Currency | `$` prefix | $500,000 | Current market value or appraised value |
| Current Loan Payoff | Currency | `$` prefix | $300,000 | Remaining balance on current mortgage. Zero is allowed (property owned outright) |

### Borrower Section

| Input | Type | Format | Default | Description |
|-------|------|--------|---------|-------------|
| Credit Score | Dropdown | Select | 750+ | Credit band selection. Options: 750+, 725–749, 700–724, 680–699, 660–679 |

*An "Estimated Rate" display shows the calculated rate adjacent to the credit score input.*

### Rent & Expenses Section

| Input | Type | Format | Default | Description |
|-------|------|--------|---------|-------------|
| Monthly Rent | Currency | `$` prefix | $2,000 | Monthly rental income from the property |
| Property Taxes | Currency | `$/mo` suffix | $250 | Monthly property tax amount |
| Insurance | Currency | `$/mo` suffix | $125 | Monthly insurance premium |
| HOA | Currency | `$/mo` suffix | $0 | Homeowners association fee, if applicable |
| Property Management Toggle | Boolean | Toggle | Off | Enable/disable management fee. Affects cashflow only, NOT DSCR |
| Management Rate | Percentage | `%` suffix | 8% | Percentage of rent for management (only visible when toggle is on, max 20%) |

### Refinance Terms (Fixed / Non-Editable — Displayed to User)

| Parameter | Value | Notes |
|-----------|-------|-------|
| Max LTV | 75% | May auto-adjust down if DSCR < 1.0 |
| Refi Term | 30 years | Fixed |
| Closing Costs | 4% | Of new loan amount |
| Min DSCR Required | 1.0x | Minimum to qualify |

---

## Fixed Constants & Assumptions

| Constant | Value | Notes |
|----------|-------|-------|
| DSCR Base Rate | 6.25% | Base rate for 750+ credit |
| Max LTV | 75% | Starting point, may be reduced by DSCR step-down |
| Refi Term | 30-year fixed | Fully amortizing |
| Closing Costs | 4% | Of new loan amount, rolled into the refinance |
| Min DSCR | 1.0x | Required for qualification |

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

All calculations are performed only when `propertyValue > 0` AND `currentBalance >= 0` AND `monthlyRent > 0`.

### Step 1: Rate

```
newRate = 6.25% + creditAdjustment
```

### Step 2: PITIA Expenses

```
pitiaExpenses = taxes + insurance + hoa
```

### Step 3: Management Cost (for cashflow only)

```
managementCost = managementEnabled ? monthlyRent × (managementRate / 100) : 0
```

### Step 4: LTV Step-Down Logic

The calculator starts at 75% LTV and iteratively lowers the LTV by 1% until DSCR ≥ 1.0:

```
effectiveLtv = 75%

LOOP while effectiveLtv >= 1%:
    loanAmount = propertyValue × (effectiveLtv / 100)
    piPayment = amortized payment on loanAmount at newRate over 30 years
    totalPitia = piPayment + pitiaExpenses
    dscr = monthlyRent / totalPitia

    IF dscr >= 1.0:
        BREAK — qualifying LTV found
    ELSE:
        effectiveLtv -= 1%
```

**If DSCR never reaches 1.0 at any LTV**, the calculator enters a **"No Qualify" state** and shows an error message instead of results.

### Step 5: Closing Costs

```
closingCosts = loanAmount × 0.04
```

### Step 6: Cash-Out Amounts

```
grossCashOut = loanAmount - currentBalance
netCashOut = max(0, grossCashOut - closingCosts)
```

**If `netCashOut <= 0`**, the calculator enters a **"No Cash Out" state** — DSCR qualifies, but there's no net cash available after paying off the current balance and closing costs.

### Step 7: Total Monthly Payment (for display)

```
totalMonthlyPayment = piPayment + pitiaExpenses + managementCost
```

### Step 8: Cashflow

```
monthlyCashflow = monthlyRent - piPayment - pitiaExpenses - managementCost
annualCashflow = monthlyCashflow × 12
```

### Step 9: Cash-on-Cash Return

```
cashOnCashReturn = netCashOut > 0 ? (annualCashflow / netCashOut) × 100 : 0
```

---

## Outputs

### Error States

**No Qualify State:** Displayed when DSCR cannot reach 1.0 at any LTV. Shows:
- "No Cash Out Available" header
- Message explaining rental income is insufficient
- The rate and best-achievable DSCR
- Suggestion to increase rent, reduce expenses, or contact for alternatives

**No Cash Out State:** Displayed when DSCR qualifies but net cash out ≤ 0. Shows an amber warning explaining the loan amount doesn't exceed the current payoff plus closing costs.

### Primary KPIs (Large Cards)

| Output | Description | Color Logic |
|--------|-------------|-------------|
| Max Cash Out | Net cash out after closing costs | Green if > 0, Default otherwise |
| DSCR Ratio | Debt Service Coverage Ratio | Blue if > 1.3, Green if ≥ 1.21, Amber if ≥ 1.0, Red if < 1.0 |

### Loan Detail KPIs

| Output | Description |
|--------|-------------|
| New Loan Amount | At the effective LTV. Shows "(DSCR-adjusted)" in sublabel if LTV was reduced |
| New P&I Payment | Monthly principal & interest payment (shows rate in sublabel) |

### Cash-Out Breakdown KPIs

| Output | Description |
|--------|-------------|
| Gross Cash Out | Before deducting closing costs |
| Closing Costs | 4% of new loan amount |
| Current Payoff | The current loan balance being paid off |

### Cashflow KPIs

| Output | Description | Color Logic |
|--------|-------------|-------------|
| Monthly Cashflow | Rent - P&I - expenses - management | Green if ≥ 0, Red if negative |
| Annual Cashflow | monthlyCashflow × 12 | Green if ≥ 0, Red if negative |

### LTV Adjustment Note

If the effective LTV was reduced below 75%, an amber info box is displayed:
> "LTV reduced from 75% to {effectiveLtv}% to maintain a minimum DSCR of 1.0x. A higher LTV would result in insufficient debt service coverage."

---

## Deal Health Scoring

### Scoring Logic

The deal health score is based on three primary factors:

| Condition | Score | Reasons |
|-----------|-------|---------|
| netCashOut > $50,000 AND paymentDiff < $300 AND LTV ≤ 75% | 90 | "Prime cash-out — substantial proceeds with manageable payment impact" + "Conservative LTV preserves equity" |
| netCashOut > $20,000 AND paymentDiff < $500 | 72 | "Solid cash-out — good proceeds with a reasonable payment increase" + "Useful capital extraction" |
| netCashOut > $5,000 AND paymentDiff < $800 | 45 | "Modest cash-out — proceeds available but proceed with caution" + "Payment increase and closing costs may eat into the benefit" |
| Otherwise | 20 | "Cash-out may not be advantageous" + context-specific reason |

*Note: `paymentDiff` is the difference between the new total monthly cost and an estimated pre-refi cost.*

**Adjustments:**
- LTV > 80% → −5 points

### Health Tiers

| Score Range | Level | Label |
|-------------|-------|-------|
| 85–100 | Excellent | Blue indicator |
| 65–84 | Good | Green indicator |
| 40–64 | Fair | Amber/Yellow indicator |
| 0–39 | Poor | Red indicator |

---

## Key Differences from Rate & Term Refi

1. **Purpose:** Cash extraction vs. rate improvement
2. **LTV:** Based on property value (75% max) vs. rolling existing balance into new loan
3. **LTV Step-Down:** Automatic DSCR-based LTV adjustment (unique to this calculator)
4. **No Qualify / No Cash Out states:** Error handling for properties that can't support the refi
5. **Management fee input:** Included in this calculator (not in Rate & Term Refi)
6. **Primary output:** "Max Cash Out" vs. "Monthly Savings"
7. **Current balance can be zero:** Supports properties owned free-and-clear

---

## Disclaimer

All results are estimates only and do not constitute a commitment to lend. Rates shown are illustrative. Actual terms may vary. Max LTV starts at 75% and auto-adjusts down if DSCR < 1.0. Closing costs of 4% are rolled into the new loan. Property management affects cashflow only, not DSCR. Contact Prime Loan Advisors for a personalized quote and pre-approval.
