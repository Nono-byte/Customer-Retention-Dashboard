# Customer Retention Dashboard

A four-page Power BI retention analytics dashboard for e-commerce and DTC businesses, built on the principle that a dashboard should answer questions rather than display numbers.

Every page answers one question, computes a plain-English takeaway from the data, and names the action it should drive.

---

## The problem this addresses

Most retention dashboards report metrics without interpretation. They show a repeat purchase rate but not whether it's good, a churn number but not when to intervene, an LTV figure but not what it implies about acquisition spend.

This dashboard is built the other way round. Each module starts from a decision someone needs to make, works backwards to the metric that informs it, and defines the threshold that separates "fine" from "act now" — computed from the business's own history rather than borrowed from an industry benchmark.

---

## Dataset

Online Retail II (UCI Machine Learning Repository) — a UK online retailer, December 2009 to December 2011.

| | |
|---|---|
| Orders | 36,969 |
| Customers | 5,878 |
| Revenue | £17,743,429 |
| Period | 25 months |

Cleaned to remove cancellations, returns and zero-priced lines. The raw file (1,067,371 rows, including orders with no customer ID) is retained separately for the identity coverage module.

**Note on benchmarks:** this retailer sells largely to trade buyers, so its repeat rates are unusually high compared with a consumer DTC brand. The method transfers; the specific numbers don't. This is the reason thresholds throughout are computed per-business rather than hardcoded.

---

## The four pages

### 1. Overview
Repeat revenue share by month, order-sequence drop-off, revenue concentration by customer band.

**Headline finding:** 86.2% of revenue comes from repeat customers. The conversion rate to each next order rises monotonically — the hardest step is the second order, and every one after gets easier.

### 2. Second-Order Window
Cumulative conversion curve, recovery-odds decay, current customers banded by risk.

**Headline finding:** a computed crossover day marks where a silent customer becomes more likely lost than saved. Contact should trigger ahead of it rather than on a fixed 90-day rule, with spend bounded by the measured lifetime value difference between a customer who returns and one who doesn't.

### 3. Cohorts & LTV
Cumulative lifetime value curve, cohort retention curve, first-order value as a share of 12-month value.

**Headline finding:** a customer's first order is worth roughly a third of their first-year value. Judging acquisition on the opening order alone undervalues each customer by about two thirds.

### 4. Identity Coverage
Coverage over time, unattributed revenue by order size, price index comparing what each group pays.

**Headline finding:** 15.4% of revenue can't be linked to a customer — and those orders pay roughly double the unit price on the same products. That points to a separate sales channel rather than a data-capture failure, which is a different problem with a different fix.

---

## Data model

Star schema. One fact table, seven dimensions, all relationships single-direction from dimension to fact.

```
FactOrders (line-item grain)
├── DimCustomer      one row per customer, with cohort and status attributes
├── Date             daily, contiguous, marked as the date table
├── DimProduct       stock codes and descriptions
└── (disconnected driver tables)
    ├── SilenceDay           day thresholds for the recovery curve
    ├── OrderStep            order sequence steps for the funnel
    ├── ConcentrationBands   customer bands for the concentration chart
    └── SegmentBands         identified vs unattributed comparison

FactOrdersRaw (disconnected)
    raw source including unattributed orders — Module B only
```

Disconnected tables drive chart axes where the categories are computed rather than stored. Each pairs with a `SWITCH`-based measure that resolves the selected value.

---

## Measure design notes

Three patterns run throughout, each learned from a bug found during the build.

**Eligibility filters must appear on both sides of a ratio.** Any measure asking "did X happen within N days?" must restrict numerator *and* denominator to customers observed for at least N days. Applying it to only one side compares different populations and inflates the result — this broke four measures before it was caught.

**Blank does not behave as null in DAX.** `BLANK() <= 365` evaluates TRUE, because blank coerces to zero in numeric comparison. Any measure filtering on a date-difference column needs an explicit `NOT ISBLANK()` guard, or customers who never converted get silently counted as though they had.

**Sort columns must derive from source data, not from the column they sort.** A sort column reading its own display column creates a circular dependency once Sort by Column is applied. Both must derive independently from the underlying value.

---

## Known limitations

**Left-censoring.** The data begins mid-history, so customers who were already active appear as new in the first month. That cohort is excluded from every benchmark — left in, it inflated apparent lifetime value more than threefold. Any reporting system with a start date carries this risk, and it fails silently.

**Right-censoring.** Recent customers haven't had time to convert. Every windowed measure requires a matching observation period, which means the most recent cohorts are deliberately absent from long-window metrics.

**Reporting horizon.** With roughly 738 days of data, month-24 measures return blank rather than a number built from immature cohorts. Charts stop where the data does.

**Unattributed revenue.** 15.4% of revenue has no customer ID. Every retention metric here describes the remaining 84.6%. Whether those are the same customers transacting anonymously or a genuinely separate channel can't be settled from the data alone.

**Population scope.** Some figures differ from the original Python analysis because the model spans all mature customers while the analysis used twelve clean 2010 cohorts. Both are defensible; they measure different populations.

---

## Files

| File | Purpose |
|---|---|
| `retention_dashboard.pbix` | The dashboard |
| `online_retail_II_clean.csv` | Cleaned transactions |
| `online_retail_II_raw.csv` | Raw source, for identity coverage |
| `MODEL_GUIDE.md` | Relationships and starter DAX |
| `theme.json` | Brand theme |
| `findings_report.docx` | Written analysis behind the dashboard |

---

## Attribution

Data: Chen, D. (2019). Online Retail II. UCI Machine Learning Repository.

Built with Power BI, DAX, Power Query and Python (pandas). Portfolio project demonstrating retention analysis methodology.
