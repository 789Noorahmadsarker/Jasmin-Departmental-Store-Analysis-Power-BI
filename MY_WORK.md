# My Work and Solution

[← Back to project introduction](README.md) · [← Problem statement](PROBLEM_STATEMENT.md)

---

## Summary

I built a Power BI report with a home page and four sections. It covers the three areas in the brief (sales, customers and products) and adds an Executive Summary for a quick overview.

**Tools:** Power BI Desktop · Power Query · DAX · Data Modeling · Microsoft PowerPoint

**🔗 Live dashboard:** [Open the interactive report](https://app.powerbi.com/view?r=eyJrIjoiNTFmY2Y0OTUtYjFjYy00ZDU0LTgyZDMtZTZkMTRiODZlMmQ1IiwidCI6Ijk4YzlhMDgxLWUzYjktNGM2ZS05ZDJiLTVkNDcyNTE2YzBlYSIsImMiOjEwfQ%3D%3D)<br>
<sub>Tip: use Ctrl + click (Cmd + click on Mac) to open it in a new tab.</sub>

---

## 1. Data Model and Calculations

- Prepared the data in **Power Query**, then connected sales, returns, customers, products and inventory in **one data model**.
- Built measures for revenue, cost, profit, margin and returned value that respond to the filters.
- Built a **"Compared With" filter** that sets any year against the same length of time one month, three months, six months or one year earlier.
- Built the customer measures: new, retained, recovered and lost customers, with retention and churn rates for each monthly cohort.

**How the comparison works, using 2024 revenue (৳160.98M):**

| Compared with | Period used | Revenue | Change |
|---|---|---|---|
| Last month | Dec 2023 – Nov 2024 | ৳171.25M | −6.0% |
| Last 3 months | Oct 2023 – Sep 2024 | ৳204.78M | −21.4% |
| Last 6 months | Jul 2023 – Jun 2024 | ৳215.60M | −25.3% |
| Last year | Jan 2023 – Dec 2023 | ৳206.18M | −21.9% |

## 2. Design and Navigation

- A dark purple and blue design, used on every report page.
- A **home page** with a button to each section, and a Home button on every page.
- **Tabs** inside the sales and product sections, and buttons that switch a chart between measures.
- A reset button on the pages with several filters.
- **Six tooltip pages** that show more detail when a reader points at a chart.

---

## 3. The Report Pages

| Section | Pages | What it shows |
|---|---|---|
| **Executive Summary** | 1 | Headline numbers, product categories, sales by region, monthly customers |
| **Store Sales Analysis** | 4 | Daily and monthly summary, then revenue, cost and profit against an earlier period |
| **Customer Analysis** | 2 | Cohort, retention and churn matrix; lost, recovered and active customers |
| **Product Analysis** | 2 | Single product profile; inventory status |

### Tooltip pages

| Used for | What it shows |
|---|---|
| Monthly sales trend | Month and its value |
| Revenue, cost and profit (3 pages) | Running total, the earlier period's running total and the growth between them |
| Active customers | Month and number of active customers |
| Customer comparison | New, recovered and retained customers |

---

## 4. How Each Requirement Was Met

| Requirement | Page | Delivered by |
|---|---|---|
| Daily and monthly sales trends | Sales Summary | KPI cards, daily table and monthly trend chart |
| Comparison with earlier periods | Revenue, Cost and Profit Analysis | "Compared With" filter, growth cards and trend charts |
| Comparison of returns | Revenue, Cost and Profit Analysis | Returned value cards for both periods |
| Cohort, retention and churn | Customers Cohort Analysis | Cohort matrix with a three-way switch |
| New, recovered and retained customers | Overall Customer Profile | 100% stacked column chart |
| Monthly customer trends | Overall Customer Profile | Lost vs recovered chart and active customers chart |
| Product profile | Product Profile | KPI cards, yearly table, customer profession and top sales staff |
| Inventory status | Inventory Status | KPI cards, stock table and lowest inventory days |
| Sold, inventory and returned trends | Inventory Status | Monthly trend with a three-way switch |

---

## 5. Key Findings

### Revenue fell, but the margin held
| Year | Revenue | Change |
|---|---|---|
| 2022 | ৳271.77M | – |
| 2023 | ৳206.18M | **−24.1%** |
| 2024 | ৳160.98M | **−21.9%** |

- The profit margin was **11.33%** in 2022, in 2024 and over the full three years.
- The drop comes mainly from the first half of the year. In January to June of both 2023 and 2024, monthly profit stayed below about ৳0.6M, against more than ৳2M in every month of 2022.

### Returns are a growing cost
- Returned products were worth **৳23.53M** over three years. Almost half of that, **৳11.24M**, came in 2024.
- In 2024 returns equalled **7.0%** of revenue, against about **2.6%** for 2022 and 2023 together.

### Customers return, but not every month
- **23.4%** of customers bought again one month after their first purchase, and **22.1%** bought in the sixth month after it.
- In most months more customers were lost than recovered.

### A few regions and categories lead (2022)
- **East, South and North** brought in **57%** of revenue.
- **Electronics** (6,429 orders) and **Household Items** (6,393) had by far the most orders. Household Items also had the highest average margin, **16.93%**.

### Inventory (2024)
- The store held **30,133** units, worth **৳434.65M** at purchase price and **৳487.22M** at selling price.
- The average inventory age was **50 days**.

---

## 6. Quality Checks

- Revenue minus cost equals profit in the three-year, 2022 and 2024 totals.
- The ten regions add up to the 2022 total of 10,635 orders and, after rounding, to ৳271.77M revenue.
- For the sample product in the Product Profile, the three years add up to its total orders (421), units (431) and revenue (৳948.2K).
- The three yearly revenue figures add up to within 0.01% of the three-year total.

## 7. What to Keep in Mind

1. The cohort analysis starts in December 2022. Customers who bought earlier are counted as "new" in that month, so the first cohort (955) is larger than it would be with the full history.
2. Customer numbers for December 2024 fall sharply while sales rise, so that month's customer data may be incomplete. The retention figures above leave it out.
3. In this report, a lost customer is one who did not buy in that month. The customer may still return later, and is then counted as recovered.
4. The report describes what happened. It does not explain why sales were low in the first half of 2023 and 2024; in a real engagement, that would be the first question to raise with the store.

---

## What This Project Shows

- Turning an investor-style brief into a **clear set of report pages**, with every requirement covered
- **Period comparison** that the reader controls with one filter
- **Cohort, retention and churn analysis** in DAX
- Presenting sales, customer and inventory data simply, with the limits stated

[← Back to project introduction](README.md)
