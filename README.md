### Project Overview & What Was Built

This project is an end-to-end, interactive **Sales & Profit Analysis Dashboard** built in **Microsoft Excel** using the Superstore retail dataset (**9,994 orders**, **22 columns**, spanning **2014–2017**). Rather than relying on static charts, the workbook is engineered with a clean 4-layer architecture so every visual updates dynamically when filtered.

#### 1. Workbook Architecture & Technical Implementation
- **`Orders` (Raw Data Layer):** Cleaned and structured transactional dataset containing order dates, customer names, regions, states, categories, products, sales, quantities, discounts, and profits.
- **`Calc` (Helper Calculation Layer):** Added dynamic calculation columns to classify discount bands (`0%`, `1–10%`, `11–20%`, `21–30%`, `31–50%`, `51%+`), extract order years/months, and support conditional filtering.
- **`Pivot Tables` (Formula-Driven Aggregation Layer):** Built structured summary tables for KPIs, Category performance, Discount vs. Profit elasticity, Top 10 Customers, Top 10 Products, Top 10 Loss-Making Products, State-level sales, Regional totals, and Year-over-Year trends—all dynamically linked to the dashboard slicers.
- **`Dashboard` (Interactive Executive Layer):**
  - **Interactive Slicers:** Added **Region** (`Central`, `East`, `South`, `West`) and **Month** (`January`–`December`) slicers in the header for instant cross-filtering.
  - **KPI Summary Cards:** Highlighting **Total Sales (\$2.30M)**, **Total Profit (\$286.4K)**, and **Profit Margin (12.5%)**.
  - **Visualizations:** US **Filled Map** (Sales by State), **Donut Chart** (Sales by Category), **Combo Chart** (Discount vs. Profit & Margin %), **Horizontal Bar Charts** (Top 10 Products, Top 10 Customers, and Top 10 Loss-Making Products), and **Clustered Column Chart** (YoY Sales & Profit 2014–2017).

#### 2. Key Business Problem Identified
Although sales grew **+51.4%** from **\$484.2K (2014)** to **\$733.2K (2017)**, overall profitability is severely eroded by three core issues:
1. **Uncontrolled Discounting (>20%):** Orders with `0%` discount earn **\$321.0K** profit (**29.5% margin**), and `1–20%` discounts remain profitable. However, every discount tier above **20%** is net negative—causing **-\$135.4K** in losses across **\$362.8K** in sales (reaching **-119.2% margin** at `51%+` discounts).
2. **Furniture Margin Bottleneck:** Furniture generates **32.3%** of total revenue (**\$742.0K**) but only **\$18.5K** in profit (**2.5% margin**), compared to **17.4%** in Technology and **17.0%** in Office Supplies.
3. **Regional & Product Leakage:** **Texas (-\$25.7K)**, **Ohio (-\$17.0K)**, **Pennsylvania (-\$15.6K)**, and **Illinois (-\$12.6K)** drive major geographic losses, led by high-loss SKUs like *Cubify CubeX 3D Printers* (**-\$8.9K** and **-\$3.8K**) and conference tables.

#### 3. Recommended Solutions
- **Cap Standard Discounts at 20%:** Require managerial approval for any discount above 20% to recover up to **\$135.4K** in lost profit and lift overall margin from **12.5% toward ~18%**.
- **Optimize Furniture & Loss-Making SKUs:** Bundle low-margin tables with high-margin Technology/Office Supplies, renegotiate shipping/supplier costs, and re-price or phase out the top 10 loss-making products.
- **Audit High-Loss States:** Restrict aggressive discounting in Texas, Ohio, Pennsylvania, and Illinois to stabilize Central and East regional margins.
