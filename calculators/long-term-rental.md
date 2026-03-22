# Long-Term Rental Calculator — Purchase DSCR Loan

## Overview

The Long-Term Rental (LTR) calculator evaluates a rental property purchase financed with a **DSCR (Debt Service Coverage Ratio) loan**. DSCR loans qualify borrowers based on the property's rental income rather than personal income. The calculator determines whether the property generates sufficient rental income to cover the mortgage payment and expenses, and shows the investor's projected monthly cashflow.

This is a **purchase calculator** for traditional long-term (12-month lease) rental properties.

---

## Inputs

### Rental Income Section

| Input | Type | Format | Default | Description |
|-------|------|--------|---------|-------------|
| Monthly Gross Rent | Currency | `$` prefix | $2,500 | Total rent collected before expenses |

### Expenses Section

| Input | Type | Format | Default | Description |
|-------|------|--------|---------|-------------|
| Property Taxes | Currency | `$/mo` suffix | $250 | Monthly property tax amount |
| Insurance | Currency | `$/mo` suffix | $125 | Monthly insurance premium |
| HOA | Currency | `$/mo` suffix | $0 | Homeowners association fee, if applicable |
| Other Expenses | Currency | `$/mo` suffix | $0 | Any additional monthly expenses |
| Property Management Toggle | Boolean | Toggle | Off | Enable/disable management fee |
| Management Rate | Percentage | `%` suffix | 8% | Percentage of rent for management (only visible when toggle is on, max 20%) |

### Loan Details Section

| Input | Type | Format | Default | Description |
|-------|------|--------|---------|-------------|
| Credit Score | Dropdown | Select | 750+ | Credit band selection. Options: 750+, 725–749, 700–724, 680–699, 660–679 |
| Purchase Price | Currency | `$` prefix | $300,000 | The acquisition cost of the property |
| Down Payment | Dropdown | Select | 20% | Available options vary by credit score (see below) |

---

## Fixed Constants & Assumptions

| Constant | Value | Notes |
|----------|-------|-------|
| DSCR Base Rate | 6.25% | Base rate for 750+ credit |
| Loan Term | 30-year fixed | Fully amortizing |
| Loan Type | Fully Amortizing (P&I) | Standard amortization schedule |

### Credit Score Rate Adjustments

| Credit Band | Adjustment | Resulting Rate |
|-------------|-----------|----------------|
| 750+ | +0.00% | 6.25% |
| 725–749 | +0.25% | 6.50% |
| 700–724 | +0.50% | 6.75% |
| 680–699 | +0.75% | 7.00% |
| 660–679 | +1.00% | 7.25% |

### Down Payment Options by Credit Score

| Credit Band | Available Down Payments | Default |
|-------------|------------------------|---------|
| 750+ | 20%, 25%, 30% | 20% |
| 725–749 | 20%, 25%, 30% | 20% |
| 700–724 | 25%, 30% | 25% |
| 680–699 | 25%, 30% | 25% |
| 660–679 | 30% only | 30% |

When the credit band changes to one that doesn't support the currently selected down payment, the down payment automatically resets to the default for that credit band.

---

## Calculations

All calculations are performed only when `grossRent > 0` AND `purchasePrice > 0`.

### Step 1: Effective Rent

```
effectiveRent = grossRent (monthly)
```

### Step 2: Management Cost

```
managementCost = managementEnabled ? effectiveRent × (managementRate / 100) : 0
```

### Step 3: Expenses

```
pitiaExpenses = taxes + insurance + hoa
totalMonthlyExpenses = pitiaExpenses + otherExpenses + managementCost
```

### Step 4: Net Operating Income (NOI)

```
noi = effectiveRent - totalMonthlyExpenses
```

### Step 5: Loan Details

```
downPaymentAmount = purchasePrice × (downPaymentPct / 100)
loanAmount = purchasePrice - downPaymentAmount
estimatedRate = 6.25% + creditAdjustment
```

### Step 6: Monthly Payment (Fully Amortizing)

```
r = estimatedRate / 100 / 12
n = 30 × 12
monthlyPayment = loanAmount × (r × (1 + r)^n) / ((1 + r)^n - 1)
```

### Step 7: DSCR

```
totalPitia = monthlyPayment + pitiaExpenses
DSCR = effectiveRent / totalPitia
```

*DSCR uses only P&I + Taxes + Insurance + HOA. Management and "other expenses" are excluded from the DSCR calculation.*

### Step 8: Monthly Cashflow

```
monthlyCashflow = noi - monthlyPayment
```

### Step 9: Annual Cashflow

```
annualCashflow = monthlyCashflow × 12
```

---

## Outputs

### Primary KPIs (Large Cards)

| Output | Description | Color Logic |
|--------|-------------|-------------|
| DSCR Ratio | Debt Service Coverage Ratio | Blue if > 1.3 ("Excellent"), Green if ≥ 1.21, Amber if ≥ 1.0, Red if < 1.0 |
| Monthly Cashflow | NOI minus mortgage payment | Green if ≥ 0, Red if negative |

### Secondary KPIs

| Output | Description |
|--------|-------------|
| Monthly Payment | P&I mortgage payment (shows rate in sublabel) |
| Monthly NOI | Net Operating Income |
| Annual Cashflow | monthlyCashflow × 12 |

### Detail KPIs

| Output | Description |
|--------|-------------|
| Loan Amount | Purchase price minus down payment |
| Down Payment | Dollar amount of down payment |
| Effective Rent | Monthly gross rent (displayed for reference) |

---

## Deal Health Scoring

### Scoring Logic

**DSCR-based initial score:**

| DSCR Range | Base Score | Reason |
|------------|-----------|--------|
| ≥ 1.3 | 90 | "Prime deal — DSCR above 1.3x with excellent cashflow coverage" |
| 1.21–1.29 | 72 | "High-value deal — DSCR between 1.21x and 1.3x with solid cashflow" |
| 1.0–1.20 | 45 | "Loan eligible — DSCR between 1.0x and 1.2x, but cashflow margins are tight" |
| < 1.0 | 20 | "DSCR below 1.0 — rental income does not cover debt service" |

**Adjustments:**
- Cashflow > $500/mo AND DSCR ≥ 1.0 → +5 points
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

All results are estimates only and do not constitute a commitment to lend. Rates shown are illustrative. Actual terms may vary based on property type, location, and borrower profile. Contact Prime Loan Advisors for a personalized quote and pre-approval.
