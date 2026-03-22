# Short-Term Rental Calculator — Purchase DSCR Loan

## Overview

The Short-Term Rental (STR) calculator evaluates a short-term rental (Airbnb/VRBO-style) property purchase financed with a **DSCR (Debt Service Coverage Ratio) loan**. Unlike the Long-Term Rental calculator which uses monthly rent, this calculator takes **annual gross revenue** as its input and divides by 12 to derive monthly income. All calculations assume **100% occupancy** — the user should input their expected annual revenue at whatever occupancy they project.

This is a **purchase calculator** for short-term rental investment properties.

---

## Inputs

### Rental Revenue Section

| Input | Type | Format | Default | Description |
|-------|------|--------|---------|-------------|
| Annual Gross Revenue | Currency | `$` prefix | $60,000 | Total projected annual revenue from the property |

### Operating Expenses Section

| Input | Type | Format | Default | Description |
|-------|------|--------|---------|-------------|
| Property Taxes | Currency | `$/mo` suffix | $300 | Monthly property tax amount |
| Insurance | Currency | `$/mo` suffix | $200 | Monthly insurance premium (STR-specific insurance may be higher) |
| HOA | Currency | `$/mo` suffix | $0 | Homeowners association fee, if applicable |
| Other Expenses | Currency | `$/mo` suffix | $0 | Any additional monthly expenses |
| Property Management Toggle | Boolean | Toggle | Off | Enable/disable management fee. STR management companies typically charge 15–25% |
| Management Rate | Percentage | `%` suffix | 20% | Percentage of revenue for management (only visible when toggle is on, max 35%) |

### Loan Details Section

| Input | Type | Format | Default | Description |
|-------|------|--------|---------|-------------|
| Credit Score | Dropdown | Select | 750+ | Credit band selection. Options: 750+, 725–749, 700–724, 680–699, 660–679 |
| Purchase Price | Currency | `$` prefix | $400,000 | The acquisition cost of the property |
| Down Payment | Dropdown | Select | 20% | Available options vary by credit score (see below) |

---

## Fixed Constants & Assumptions

| Constant | Value | Notes |
|----------|-------|-------|
| DSCR Base Rate | 6.25% | Base rate for 750+ credit |
| Loan Term | 30-year fixed | Fully amortizing |
| Occupancy Rate | 100% | All calculations assume 100% occupancy. Revenue input should reflect expected actual revenue |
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

All calculations are performed only when `grossRevenue > 0` AND `purchasePrice > 0`.

### Step 1: Monthly Revenue

```
monthlyRevenue = grossRevenue / 12
```

### Step 2: Management Cost

```
managementCost = managementEnabled ? monthlyRevenue × (managementRate / 100) : 0
```

### Step 3: Total Monthly Expenses

```
totalMonthlyExpenses = taxes + insurance + hoa + managementCost + otherExpenses
```

### Step 4: Net Operating Income (NOI)

```
noi = monthlyRevenue - totalMonthlyExpenses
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
DSCR = noi / monthlyPayment
```

*Note: The STR calculator uses NOI / Payment for DSCR (unlike LTR which uses Rent / PITIA). This means management and other expenses ARE included in the STR DSCR calculation.*

### Step 8: Monthly Cashflow

```
monthlyCashflow = noi - monthlyPayment
```

### Step 9: Annual Cashflow

```
annualCashflow = monthlyCashflow × 12
```

### Step 10: Cap Rate

```
annualNOI = noi × 12
capRate = (annualNOI / purchasePrice) × 100
```

---

## Outputs

### Primary KPIs (Large Cards)

| Output | Description | Color Logic |
|--------|-------------|-------------|
| DSCR Ratio | Debt Service Coverage Ratio | Blue if > 1.3, Green if ≥ 1.21, Amber if ≥ 1.0, Red if < 1.0 |
| Monthly Cashflow | NOI minus mortgage payment | Green if ≥ 0, Red if negative |

### Secondary KPIs

| Output | Description |
|--------|-------------|
| Monthly Payment | P&I mortgage payment (shows rate in sublabel) |
| Monthly NOI | Net Operating Income |
| Cap Rate | Annual NOI / Purchase Price |

### Detail KPIs

| Output | Description |
|--------|-------------|
| Annual Revenue | Gross annual revenue (the input value) |
| Loan Amount | Purchase price minus down payment |
| Annual Cashflow | monthlyCashflow × 12 |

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
- Occupancy < 50% → −5 points (always 100% in this calculator, so this never applies)
- Occupancy ≥ 70% AND DSCR ≥ 1.0 → +3 points (always applies if DSCR ≥ 1.0)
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

## Key Differences from Long-Term Rental Calculator

1. **Revenue input is annual** (not monthly) — divided by 12 internally
2. **Occupancy is assumed at 100%** — stated in the assumptions section
3. **DSCR formula is different** — STR uses `NOI / Payment` (all expenses included), not `Rent / PITIA`
4. **Default management rate is 20%** (vs 8% for LTR) because STR management is more intensive
5. **Management rate max is 35%** (vs 20% for LTR)
6. **Default insurance is higher** ($200/mo vs $125/mo) reflecting STR insurance costs
7. **Cap Rate** is displayed as an output (not shown in LTR calculator)
8. **STR DSCR loans may use 12-month revenue history or projections** per assumptions note

---

## Disclaimer

All results are estimates only and do not constitute a commitment to lend. Rates shown are illustrative. Actual terms may vary. STR DSCR loans may use 12-month revenue history or projections for qualification. Contact Prime Loan Advisors for a personalized quote and pre-approval.
