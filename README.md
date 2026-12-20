# What Comes Back | Returns, Channels & Customers

A two-page Power BI report built for the **FP20 Analytics x ZoomCharts Challenge 43** (Sales Profitability & Discount Effectiveness). It asks a different question from the usual discount story: *what do returns cost us, and which channels and customers are still worth it after returns?*

> **Live report:** [Open the interactive dashboard](https://app.powerbi.com/view?r=eyJrIjoiMzIzMmRmMGQtNDk1My00MmQ1LTgzODgtM2EwODUwNWQyZjkzIiwidCI6IjQ2NTRiNmYxLTBlNDctNDU3OS1hOGExLTAyZmU5ZDk0M2M3YiIsImMiOjl9) 

> **Author:** Candy Angeleye Dsouza | [LinkedIn](https://www.linkedin.com/in/candy-angeleye-dsouza-22617a405/)

> [Challenge Post Link](https://lnkd.in/p/dSA9iCm4)

Page 1: WHAT COMES BACK | Returns Overview
<img width="1649" height="923" alt="image" src="https://github.com/user-attachments/assets/21f6fca0-da05-49bc-889b-e28f1803ebe6" />

Page 2: WHO'S WORTH IT | Channels & Customers
<img width="1646" height="912" alt="image" src="https://github.com/user-attachments/assets/3ae80fbc-527d-4ee3-89a1-1587abb8efaa" />

---

## Key findings

| Finding | Number |
|---|---|
| Refunds | €162,833, equal to 82% of contribution profit (€197,519) |
| Overall return rate | 12.4% (1,198 returned units) |
| Biggest refund sources | Apparel 45% and Electronics 44% of refunds |
| Highest return rate by subcategory | Outerwear, 19.7% |
| Highest return rate by product | Wool Blend Coat, 20.4% |
| Margin by channel | In-store 24.9% vs Online 11.1% |
| Share of returned units | Online 69%, In-store 31% |
| Weakest customer segment | Deal seekers, 10.9% margin |
| Most profitable segment | Loyal members, €65,402 profit |
| Largest refunds by country | Germany, €35,358, with an 8.8% margin |

These are descriptive results from the challenge data. They show patterns, not proof of cause.

---

## About the dataset

Synthetic retail data supplied by the challenge. It covers **only the October to January holiday windows** of three seasons (2023/24, 2024/25, 2025/26), so comparisons use **HolidaySeason**, not calendar year.

| Table | Contents |
|---|---|
| `FactSalesTable` | 7,735 sale lines across 5,406 orders: units, price, discount, returns, refunds, costs, channel, customer segment and profit columns |
| `DimProductTable` | 4 categories, 8 subcategories, 8 brands, 16 products |
| `DimCampaignTable` | Campaign types, names, dates and spend |
| `DimLocationTable` | 8 European cities with country and coordinates |
| `DimDateTable` | Calendar with holiday season, month and sort columns |

---

## Data model

A star schema: one fact table and four dimensions, with **many-to-one, single-direction** relationships.

<img width="1608" height="915" alt="image" src="https://github.com/user-attachments/assets/debe6312-5f71-4404-8840-dc03c289990e" />


`key_measures` is a measure-only table that holds every measure in display folders.

Some sorting and grouping columns also exist in the model (`Discount Depth Sort`, `Price Tier Sort`, `Season Month Sort`). They are shared with the earlier Profit Leak report.

**Data prep note:** `AllocatedCampaignSpendEUR`, `UnitCostEUR` and `GrossCOGSEUR` should be **Decimal number**, otherwise cents are rounded away and totals drift.

---

## Measures

32 measures, grouped in display folders. Euro measures use `€#,0` and percentages use `0.0%`.

Click a folder to expand it.

<details>
<summary><b>01 Sales</b> (2 measures)</summary>

| Measure | What it does |
|---|---|
| `Gross Sales` | Total sales at list price before discounts |
| `Net Sales` | Sales after discounts and refunds |

</details>

<details>
<summary><b>02 Profitability</b> (5 measures)</summary>

| Measure | What it does |
|---|---|
| `Gross Profit` | Net sales minus net COGS |
| `Contribution Profit` | Profit after all costs and campaign spend |
| `CM %` | Contribution profit as a share of net sales |
| `Gross Margin %` | Gross profit as a share of net sales |
| `CM % vs Prior Season` | Margin change against the previous season, same months |

</details>

<details>
<summary><b>03 Costs</b> (1 measures)</summary>

| Measure | What it does |
|---|---|
| `Return Handling Cost` | Cost of handling returned items |

</details>

<details>
<summary><b>04 Discounts & Returns</b> (4 measures)</summary>

| Measure | What it does |
|---|---|
| `Discount Amount` | Total discount given in euros |
| `Refunds` | Money refunded on returns |
| `Weighted Discount %` | Discount amount divided by gross sales |
| `Return Rate %` | Returned units divided by units sold |

</details>

<details>
<summary><b>07 Returns</b> (3 measures)</summary>

| Measure | What it does |
|---|---|
| `Returned Units` | Total units returned |
| `Refunds % of Profit` | Refunds divided by contribution profit |
| `Product Status` | Losing money, Watch, High returns or Healthy label for each category or product row |

</details>

<details>
<summary><b>06 Formatting \ Colors</b> (4 measures)</summary>

| Measure | What it does |
|---|---|
| `Margin Colour` | Colour by margin level |
| `CM Change Colour` | Green or red by margin change |
| `Return Colour` | Coral when return rate is above 12%, otherwise teal |
| `Status Colour` | Colour that matches Product Status |

</details>

<details>
<summary><b>06 Formatting \ Titles & Labels</b> (13 measures)</summary>

| Measure | What it does |
|---|---|
| `R Title Page 1 v2` | Page 1 headline: refunds against profit and the biggest source |
| `R Title Page 2 v2` | Page 2 headline: online vs in-store margin and the weakest segment |
| `CM Change Label` | Short margin-change text for the KPI card |
| `Refund Trend Title` | Season or month title for the refunds chart |
| `Refund Donut Title` | Category driving the most refunds |
| `Return Bar Title` | Subcategory with the highest return rate |
| `Refund Map Title` | Location with the most refunds (used on the location matrix) |
| `Scatter Title` | Product with the highest return rate (used on the product matrix) |
| `Channel Returns Title` | Channel with the most returned units |
| `Segment Title` | Most profitable customer segment |
| `Channel Margin Title` | Channel with the best margin |
| `Season Title` | Best margin season or month (carried over from the earlier report) |
| `Weakest Product Title` | Lowest-profit product (carried over from the earlier report) |

</details>

### Core logic

```DAX
Refunds             = SUM ( FactSalesTable[RefundsEUR] )
Returned Units      = SUM ( FactSalesTable[ReturnedUnits] )
Return Rate %       = DIVIDE ( SUM ( FactSalesTable[ReturnedUnits] ), SUM ( FactSalesTable[UnitsSold] ) )
Refunds % of Profit = DIVIDE ( [Refunds], [Contribution Profit] )
CM %                = DIVIDE ( [Contribution Profit], [Net Sales] )
```

### Product status

Labels each row of the product matrix. `ISINSCOPE` keeps the Total row blank.

```DAX
Product Status =
IF ( ISINSCOPE ( DimProductTable[Category] ) && NOT ISBLANK ( [Net Sales] ),
    SWITCH ( TRUE (),
        [CM %] < 0, "● Losing money",
        [CM %] < 0.15, "● Watch",
        [Return Rate %] > 0.12, "● High returns",
        "● Healthy" ) )
```

---

## Dynamic titles

Every chart title is a measure, so it changes with slicers and clicks and states the point of the chart.

| Chart | Example output |
|---|---|
| Page 1 headline | `Refunds of €162,833 equal 82% of profit \| Biggest source: Apparel` |
| Refund donut | `Apparel drives 45% of refunds` |
| Return rate bars | `Most returned: Outerwear (19.7%)` |
| Location matrix | `Most refunds: Berlin (€35,358)` |
| Page 2 headline | `Online margin 11.1% vs In-store 24.9% \| Weakest segment: Deal seekers` |
| Product matrix | `Highest return rate: Wool Blend Coat (20.4%)` |
| Channel donut | `Online: 69% of returned units` |
| Segment chart | `Most profitable: Loyal members (€65,402)` |
| Channel margin chart | `Best margin channel: In-store (24.9%)` |

Most titles follow one pattern: `ADDCOLUMNS` scores each item, `TOPN` picks the best or worst, and `CONCATENATEX` turns it into text.

---

## Report pages

### Page 1: What Comes Back
*Which products, seasons and places lose the most to returns?*

| Visual | Type | What it shows |
|---|---|---|
| KPI cards | Power BI cards | Refunds, Returned Units, Return Rate %, Refunds % of Profit, Return Handling Cost |
| Refunds and return rate by season | Drill Down Combo PRO | Refunds (columns) and return rate (line), drilling into months |
| Refunds by category | Drill Down Donut PRO | Share of refunds by category, subcategory and product |
| Return rate by subcategory | Drill Down Combo Bar PRO | Which subcategories come back most |
| Location matrix | Matrix | Country to city: net sales, returned units, return rate, refunds, profit, CM % |

Slicers: Season, Category, Channel.

### Page 2: Who's Worth It
*Which channels, customers and products make money after returns?*

| Visual | Type | What it shows |
|---|---|---|
| KPI cards | Power BI cards | Net Sales, Contribution Profit, CM % with change vs prior season, Gross Margin % |
| Product health matrix | Matrix | Category to product, with data bars, colour rules and a status label |
| Returned units by channel | Drill Down Donut PRO | Channel to customer segment |
| Profit by customer segment | Drill Down Combo PRO | Contribution profit (columns) and CM % (line) |
| Margin by channel | Drill Down Combo Bar PRO | Channel to segment margin |

Slicers: Season, Category, Country.

---

## Design and build techniques

- **ZoomCharts Drill Down PRO visuals** for drill-down and cross-filtering
- **Light "Mint and Deep Teal" theme** (blush white, mint, deep teal, grey, with coral for losses and amber for warnings) saved as a theme JSON
- **Fixed 1920 x 1080 layout:** KPI cards in a left column, large charts to the right, consistent gaps
- **Matrix conditional formatting:** data bars, colour rules from measures (`Return Colour`, `Margin Colour`, `Status Colour`) and gradient shading on refunds
- **Dynamic titles** instead of static chart names
- **Page navigator** and **bookmark reset buttons**
- **TMDL view** to add, organise and format many measures at once
- **Custom blue canvas background** designed for the report

---

## Run it yourself

1. Download the dataset from the challenge page and open the `.pbix`.
2. Install the ZoomCharts Drill Down PRO visuals from AppSource and apply a ZoomCharts licence.
3. Check the three decimal columns noted under **Data model**.

> **Licence key:** `Mint_Teal_Theme.json` currently contains a personal ZoomCharts trial licence key. **Delete the `"paid"` and `"license"` entries from it before putting it on GitHub.**

---

## Repository structure

```
├── README.md
├── Candy_FP20_Sales&Profitability_DB_C43.pbix
├── theme/
│   └── Mint_Teal_Theme.json 
├── dax/
│   └── DAX_MEASURES.xlsx
├── pdf/
│   ├── Candy_FP20_Sales&Profitability_DB_C43.pdf
└── data/
│   └── Sales_Profitability_Discount_Effectiveness_Challenge_Dataset.xlsx
```

---

## Acknowledgements

Thank you to **FP20 Analytics** and **ZoomCharts** for the challenge, to Crystal for introducing me to ZoomCharts visuals and encouraging me to take part, and to the community that makes these challenges worth doing.

#PowerBI #ZoomCharts #FP20Analytics #DAX #DataVisualization
