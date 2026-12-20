# Blinkit Grocery Sales Dashboard (Power BI)

<img width="599" height="344" alt="blankit dashboard" src="https://github.com/user-attachments/assets/fd005e8b-bc9f-43ec-afbb-c731e53c9cfe" />


## Business Problem

Blinkit's category and operations team need a single view to monitor sales performance across outlet types, locations, sizes and item categories, so they can identify which segments drive revenue and which underperform, and decide where to focus inventory and expansion.

## Dataset

- **Source:** Kaggle
- **Scope:** ~9K item records across outlets in Tier 1, Tier 2 and Tier 3 locations
- **Key columns:** Item Type, Item Fat Content, Item Visibility, Outlet Type, Outlet Size, Outlet Location Type, Outlet Establishment Year, Sales, Rating

## Tools

- Power BI (data modelling, DAX measures, visuals, slicers)

## Dashboard Overview

**KPIs**

| Metric | Value |
|---|---|
| Total Sales | $1.20M |
| Avg Sales | 141 |
| No of Items | 9K |
| Avg Rating | 3.92 |

**Visuals:** Fat Content split, Item Type ranking, Outlet Size split, Outlet Location funnel, Outlet Type matrix (with heatmap colouring), Establishment Year trend, and Fat Content by Outlet Location.

## Key Findings

1. **Supermarket Type1 dominates sales** with $787.55K (about 65% of total) and 5,577 items.
2. **Tier 3 locations lead** with $472K, followed by Tier 2 ($393K) and Tier 1 ($336K).
3. **Low Fat items outsell Regular** ($776K vs $425K), and this holds across all three location tiers.
4. **Fruits & Vegetables and Snack Foods** are the top item types at $0.18M each.
5. **Medium-sized outlets** contribute the most sales ($507.9K).
6. **Avg Sales and Avg Rating are almost identical across outlet types** (140-142 and 3.91-3.93). The sales gap is driven by the **number of items sold**, not by per-item performance or customer satisfaction.
7. **Item Visibility is much lower** in Supermarket Type2 (56.62) and Type3 (54.80) than in Type1 (338.65), which may help explain their lower sales.

## Recommendations

1. Prioritise stock availability and promotions in **Supermarket Type1** and **Tier 3** outlets, where revenue is concentrated.
2. Review shelf placement and visibility in **Type2 and Type3** outlets, since per-item sales and ratings are already comparable to Type1.
3. Investigate why **Tier 1** locations trail Tier 2 and Tier 3 despite typically being larger markets.
4. Keep **Low Fat** products well stocked in all tiers, as demand is consistently higher.

## How to Use the Dashboard

- Use the **Outlet Location**, **Outlet Size** and **Item** slicers on the left to filter every visual.
- Use the metric buttons (**Total Sales / Avg Sales / Avg Rating / No of Items**) to switch the Item Type chart.
- Example questions the dashboard can answer:
  - Which item types sell best in Tier 3 outlets?
  - Do small outlets have lower ratings than medium or high outlets?
  - How does Low Fat vs Regular demand change by location tier?

## Files

- `BLANKIT_GROCERY_SALES.pbix`: Power BI report file
- `images/dashboard.png`: dashboard screenshot

