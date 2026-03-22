# Fix & Flip Calculator — Sell for Profit

## Overview

The Fix & Flip calculator is designed for investors who plan to purchase a distressed property, renovate it, and sell it for a profit. It uses a **hard money / bridge loan** structure with **interest-only payments** during the holding period. The calculator estimates the investor's gross profit, return on investment (ROI), and annualized ROI based on their purchase price, rehab budget, after-repair value (ARV), and financing terms.

This is **not** a DSCR-based calculator — there is no rental income involved. The exit strategy is a sale, not a hold.

---

## Inputs

### Property Section

| Input | Type | Format | Default | Description |
|-------|------|--------|---------|-------------|
| Purchase Price | Currency | `$` prefix | $200,000 | The acquisition cost of the property |
| Rehab Budget | Currency | `$` prefix | $50,000 | Total estimated renovation costs |
| After Repair Value (ARV) | Currency | `$` prefix | $320,000 | Expected market value after renovations are complete |
| Term (months) | Dropdown | Select | 12 months | Loan duration. Options: 6, 12, or 18 months |

### Borrower Section

| Input | Type | Format | Default | Description |
|-------|------|--------|---------|-------------|
| Credit Score | Dropdown | Select | 750+ | Credit band selection. Options: 750+, 725–749, 700–724, 680–699, 660–679 |
| Flips in Last 3 Years | Dropdown | Select | 5+ | Experience level. Options: 1–4 flips, 5+ flips |

### Financing Section

| Input | Type | Format | Default | Description |
|-------|------|--------|---------|-------------|
| Down Payment (LTV) | Dropdown | Select | 5% down | Available options depend on credit score + experience (see LTV Qualification below) |

---

## Fixed Constants & Assumptions

| Constant | Value | Notes |
|----------|-------|-------|
| Base Rate | 11.50% | Hard money / bridge loan base rate |
| Loan Type | Interest-Only | Payments are IO for the full term duration |
| 95% LTV Qualification | Credit 750+ AND 5+ flips | Both conditions must be met to unlock 5% down (95% LTV) |
| 90% LTV | Default | If not qualified for 95% LTV, maximum is 90% LTV (10% down) |

### Credit Score Rate Adjustments

The interest rate is the base rate plus a credit-based adjustment:

| Credit Band | Adjustment | Resulting Rate |
|-------------|-----------|----------------|
| 750+ | +0.00% | 11.50% |
| 725–749 | +0.25% | 11.75% |
| 700–724 | +0.50% | 12.00% |
| 680–699 | +0.75% | 12.25% |
| 660–679 | +1.00% | 12.50% |

### LTV Qualification Logic

- **95% LTV (5% down):** Available ONLY when credit band is `750+` AND flip experience is `5+`
- **90% LTV (10% down):** Default maximum for all other combinations
- When qualification changes (credit or experience), the down payment resets to the first valid option

---

## Calculations

All calculations are performed only when `purchasePrice > 0` AND `arv > 0`.

### Step 1: Loan Amount

```
loanAmount = purchasePrice × (1 - downPaymentPct / 100)
```

### Step 2: Interest Rate

```
estimatedRate = 11.50% + creditAdjustment
```

### Step 3: Monthly Interest-Only Payment

```
monthlyIOPayment = loanAmount × (estimatedRate / 100 / 12)
```

### Step 4: Total Interest Cost

```
totalInterestCost = monthlyIOPayment × holdingPeriod (in months)
```

### Step 5: Total Financing Cost

```
totalFinancingCost = totalInterestCost
```

### Step 6: Total Cost (All-In)

```
totalCost = purchasePrice + rehabBudget + totalFinancingCost
```

### Step 7: Gross Profit

```
grossProfit = ARV - totalCost
```

### Step 8: Cash Invested

```
downPayment = purchasePrice × (downPaymentPct / 100)
cashInvested = downPayment + rehabBudget
```

### Step 9: ROI

```
roi = (grossProfit / cashInvested) × 100
```

### Step 10: Annualized ROI

```
annualizedROI = roi × (12 / holdingPeriod)
```

---

## Outputs

### Primary KPIs (Large Cards)

| Output | Description | Color Logic |
|--------|-------------|-------------|
| Est. Gross Profit | `ARV - totalCost` | Green if ≥ 0, Red if negative |
| ROI | Return on cash invested | Green if > 15%, default otherwise |

### Secondary KPIs

| Output | Description |
|--------|-------------|
| Annualized ROI | ROI normalized to a 12-month basis |
| Total Financing Cost | Total interest paid over the holding period |

### Detail KPIs

| Output | Description |
|--------|-------------|
| Cash Invested | Down payment + rehab budget |
| Monthly IO | Monthly interest-only payment (shows rate in sublabel) |
| Total Cost | All-in cost: purchase + rehab + financing |

---

## Deal Health Scoring

The Deal Health indicator uses a scoring algorithm (0–100 scale) based on three factors:

### Scoring Logic

**Starting score: 50**

1. **Gross Profit**
   - > $50,000 → +20 points ("Strong gross profit target")
   - > $20,000 → +10 points ("Moderate profit — thin margin for surprises")
   - ≤ $20,000 → −20 points ("Low profit — high risk of loss on cost overruns")

2. **ROI**
   - > 20% → +15 points ("Excellent ROI on cash invested")
   - > 10% → +5 points ("Acceptable ROI")
   - ≤ 10% → −10 points ("Low ROI — capital may be better deployed elsewhere")

3. **Holding Period**
   - > 9 months → −10 points ("Extended holding period increases carrying costs")

### Health Tiers

| Score Range | Level | Label |
|-------------|-------|-------|
| 85–100 | Excellent | Blue indicator |
| 65–84 | Good | Green indicator |
| 40–64 | Fair | Amber/Yellow indicator |
| 0–39 | Poor | Red indicator |

---

## Disclaimer

All results are estimates only and do not constitute a commitment to lend. Rates shown are illustrative. Actual terms may vary. Contact Prime Loan Advisors for a personalized quote and pre-approval.
