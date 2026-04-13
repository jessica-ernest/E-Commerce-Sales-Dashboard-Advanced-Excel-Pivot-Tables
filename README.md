# 🛒 E-Commerce Sales Dashboard — Advanced Excel & Pivot Tables

---

## 1. Business Context & Objectives

### The Company
A large-scale e-commerce retail company operating across
all 7 divisions of Bangladesh — Dhaka, Chittagong,
Rajshahi, Khulna, Barisal, Rangpur and Sylhet — with
an international customer base spanning 8 countries
including India, Germany, Lithuania, Poland, Cambodia,
Finland, Netherlands and the United States.

The company sells food, beverage and household products
across multiple categories and processes transactions
through card, mobile and cash payment methods via
multiple Bangladeshi banks.

### The Problem
Despite handling over $105M in annual revenue across
thousands of transactions, the business had no centralized
visual reporting system. All data existed in raw spreadsheet
form with no way for leadership to:
- Monitor revenue and quantity performance vs prior year
- Identify which divisions were driving or lagging revenue
- Understand which products and suppliers contributed most
- Track customer concentration and top spender patterns
- Analyze payment method distribution and weekly trends
- View geographic performance across international markets

### The Objective
Design and deliver a professional 2-page dark-themed
interactive Excel dashboard using Pivot Tables —
giving leadership a complete view of e-commerce
performance across revenue, products, suppliers,
customers, geography and payment behavior.

---

## 2. Data Sources & Data Preparation

### Dataset Overview
Multi-year e-commerce transaction dataset:
- **Total Revenue:** $105,401,435.75
- **Total Quantity:** 6,000,185 units sold
- **Total Customers:** 9,191 unique customers
- **Time Period:** 2016 — 2021 (6 years)
- **Bangladesh Divisions:** 7 (Dhaka, Chittagong,
  Rajshahi, Khulna, Barisal, Rangpur, Sylhet)
- **International Countries:** 8 (Bangladesh, India,
  Germany, Lithuania, Poland, Cambodia, Finland,
  Netherlands, United States)

### Data Preparation Steps
1. **Raw data audit** — reviewed all columns for
   consistency, missing values and data type issues
2. **Data cleaning:**
   - Standardized date formats across all transaction rows
   - Removed duplicate order records
   - Handled blank/null values in revenue and quantity
   - Normalized product category and supplier name entries
   - Verified Revenue = Quantity × Unit Price for all rows
   - Cleaned division and country name entries
3. **Excel Table setup:**
   - Converted raw data to structured Excel Tables (Ctrl+T)
   - This ensures Pivot Tables auto-refresh with new data
4. **Pivot Table architecture:**
   - Built 22 separate Pivot Tables across 2 calculation
     sheets (CAL 1 and CAL 2)
   - Connected all slicers to multiple Pivot Tables for
     synchronized cross-filtering
   - Built Timeline Slicer for year-by-year filtering
     (2016–2021)
5. **Dashboard design:**
   - Applied custom dark theme using cell background
     formatting, shapes and chart customization
   - Built Bangladesh divisional map using Excel map chart
   - Added world map for international distribution view
   - Designed lollipop charts for weekly transaction trends
   - Custom donut chart for transaction type split

---

## 3. Analytical Methodology & Approach

### Tools Used
- **Microsoft Excel** — entire project built in Excel
- **Pivot Tables (22 total)** — all calculations
- **Pivot Charts** — all visualizations
- **Slicers** — interactive filtering
- **Timeline Slicer** — year filtering (2016–2021)
- **Map Charts** — Bangladesh division map + world map
- **Advanced Formatting** — dark theme, custom colors

### Dashboard Architecture — 2 Pages

**Page 1 — Operations Overview**
| Visual | Metric |
|--------|--------|
| KPI Card | Revenue: $105.4M (▲16.12% vs PY) |
| Bar Chart | Monthly Revenue Trend (Jan–Dec) |
| Donut Chart | Transaction Type: Card/Cash/Mobile |
| Lollipop Chart | Weekly Sales (Week 1–4) |
| Horizontal Bar | Top 5 Selling Products by Revenue |
| Supplier Table | Top suppliers by quantity |
| Bangladesh Map | Store Division Revenue (geographic) |
| Bar Chart | Divisional Performance comparison |

**Page 2 — Customer & Global Analysis**
| Visual | Metric |
|--------|--------|
| KPI Card | Revenue $105M (▲16.12% vs PY) |
| KPI Card | Quantity 6.0M (▲16.12% vs PY) |
| KPI Card | Avg Unit Price $17.6 (▼0.01% vs PY) |
| Timeline Slicer | Year filter: 2016–2021 |
| KPI Card | Customer Insight: 9.2K customers |
| Donut Chart | Top Spending Customers |
| Area Chart | Customer spending trend |
| Line Chart | Monthly Sales Trend ($7M–$9M) |
| Bar Chart | Top 5 Units by Quantity Sold |
| World Map | Geographical Sales Distribution |
| Bar Chart | Top 5 Countries by Revenue |

### Pivot Tables Built (22 total)
- Total Sales, Quantity, Avg Unit Price, Customers (KPIs)
- Prior Year (PY) equivalents for all 4 KPIs
- Growth % calculations for all KPIs
- Monthly revenue trend (Jan–Dec)
- Monthly quantity trend
- Monthly customer count
- Top 5 products by revenue
- Top 10 products by revenue
- Supplier quantity ranking
- Bangladesh division revenue
- Transaction type revenue split
- Weekly sales (Week 1–4)
- Country revenue ranking
- Top 5 countries
- Top 5 units by quantity sold
- Top 5 customers by quantity
- Bank-level sales breakdown

---

## 4. Key Results & Insights

### Top Line KPIs
| Metric | Current Year | Prior Year | Growth |
|--------|-------------|-----------|--------|
| Total Revenue | $105,401,435 | $90,772,305 | ▲ 16.12% |
| Total Quantity | 6,000,185 | 5,167,017 | ▲ 16.12% |
| Avg Unit Price | $17.56 | $17.56 | ▼ 0.01% |
| Total Customers | 9,191 | 9,191 | 0.00% |

**Key Insight:** Revenue and quantity both grew 16.12%
YoY — a strong, volume-driven growth signal. However
Average Unit Price is almost flat (▼0.01%) meaning
ALL the growth came from selling more units, NOT
from price increases. This signals that there is
significant untapped opportunity to grow revenue
through pricing strategy without needing more customers.

---

### Top 5 Products by Revenue
| Rank | Product | Revenue |
|------|---------|---------|
| 1 | Beverage — Energy/Protein | $10,737,402 |
| 2 | Food — Healthy | $10,379,038 |
| 3 | Kitchen Supplies | $8,434,526 |
| 4 | Food — Chips | $7,757,407 |
| 5 | Coffee K-Cups | $7,496,261 |

**Key Insight:** Health and wellness products dominate
the top 2 positions — Beverage Energy/Protein +
Healthy Food together = $21.1M (20% of total revenue).
This reflects a clear consumer trend toward health-
conscious purchasing that should drive procurement
and marketing strategy.

---

### Transaction Type Distribution
| Type | Revenue | Share |
|------|---------|-------|
| Card | $94,583,038 | ~90% |
| Mobile | $8,109,881 | ~8% |
| Cash | $2,708,515 | ~3% |

**Key Insight:** Card payments dominate at 90% —
a very healthy digital payment profile for an
e-commerce business. This means the business has
excellent transaction data capture, lower cash
handling risk and faster reconciliation.
Mobile at 8% has growth potential — promoting
mobile wallet payments could further reduce
the small remaining 3% cash dependency.

---

### Weekly Revenue Distribution
| Week | Revenue |
|------|---------|
| 1st Week | $24,126,620 |
| 2nd Week | $24,085,895 |
| 3rd Week | $24,226,544 |
| 4th Week | $32,962,375 |

**Key Insight:** Week 4 dramatically outperforms
Weeks 1–3 — generating $8.7M MORE than any other
week. This end-of-month spending surge suggests
customers wait until month-end (salary payment
timing) to make purchases. Running promotions
in Weeks 1 and 2 could smooth this curve and
improve cash flow consistency.

---

### Bangladesh Divisional Performance
| Division | Revenue |
|----------|---------|
| 🥇 Dhaka | $40,764,619 |
| 🥈 Chittagong | $19,763,595 |
| 🥉 Rajshahi | $12,099,196 |
| Khulna | $11,311,610 |
| Rangpur | $8,429,836 |
| Barisal | $7,520,343 |
| Sylhet | $5,512,234 |

**Key Insight:** Dhaka alone generates $40.7M —
38.7% of total revenue. Dhaka + Chittagong together
= $60.5M (57% of revenue from just 2 of 7 divisions).
Sylhet at $5.5M is significantly underperforming
relative to population size — representing a major
untapped geographic growth opportunity.

---

### International Revenue by Country
| Rank | Country | Revenue |
|------|---------|---------|
| 1 | Bangladesh | $13,337,300 |
| 2 | India | $13,159,323 |
| 3 | Lithuania | $11,746,920 |
| 4 | Poland | $10,976,287 |
| 5 | Germany | $10,957,102 |
| 6 | Netherlands | $10,458,204 |
| 7 | United States | $9,892,983 |
| 8 | Finland | $9,416,792 |
| 9 | Cambodia | $9,463,861 |
| 10 | China | $5,992,661 |

**Key Insight:** Revenue is remarkably distributed
across countries — no single international market
dominates. India closely trails Bangladesh in revenue
($13.1M vs $13.3M). European markets (Lithuania,
Poland, Germany, Netherlands) collectively generate
$44.1M — 42% of total revenue. This strong European
presence warrants a dedicated regional expansion strategy.

---

### Top 5 Suppliers by Quantity
| Supplier | Quantity |
|----------|---------|
| DENIMACH LTD | 664,839 |
| Indo Count Industries Ltd | 628,499 |
| Friedola 1888 GmbH | 601,681 |
| CHROMADURLIN S.A.S | 547,668 |
| HARDFORD AB | 527,044 |

**Key Insight:** DENIMACH LTD is the highest volume
supplier. The supplier base spans Asia (India, China)
and Europe (Germany, Sweden, France) — good geographic
diversification that reduces single-region supply
chain disruption risk.

---

### Top 5 Units Sold by Quantity
| Unit Type | Quantity |
|-----------|---------|
| Ct (Count) | 2,361,590 |
| Cans | 1,296,045 |
| Bottles | 839,599 |
| Oz | 454,268 |
| Bags | 366,862 |

**Key Insight:** Count (Ct) units at 2.3M represent
44% of all units sold — confirming that individually
counted packaged goods are the core volume driver.
Cans at 1.3M reinforce the Beverage category dominance
seen in the product revenue analysis.

---

### Top 5 Customers by Quantity
| Customer | Units Purchased |
|----------|----------------|
| Pooja | 150,513 |
| Smt | 120,826 |
| Smt. | 92,634 |
| Jyoti | 90,991 |
| Sunita | 70,069 |

**Key Insight:** Top customer Pooja purchased 150,513
units — more than double the 5th-ranked customer
Sunita. This high concentration of volume in a small
group of customers is both an opportunity (VIP program)
and a risk (losing top customers has outsized impact).

---

### Monthly Revenue Trend
| Month | Revenue |
|-------|---------|
| Jan | $9,042,244 |
| Feb | $8,073,877 |
| Mar | $8,939,152 |
| Apr | $8,504,634 |
| May | $9,078,002 |
| Jun | $8,556,853 |
| Jul | $9,046,580 |
| Aug | $8,929,475 |
| Sep | $8,724,326 |
| Oct | $8,902,783 |
| Nov | $8,680,026 |
| Dec | $8,923,480 |

**Key Insight:** Revenue is exceptionally consistent
month-on-month ($8M–$9M range with no dramatic
seasonal spikes). January and May–July are slightly
stronger. February is the only month dipping below
$8.1M. This consistency is a strength for cash flow
planning but also signals limited promotional
experimentation — targeted campaigns in Feb, Apr
and Jun could lift the lower months.

---

## 5. Implementation & Business Impact

### What Was Delivered
- 2-page fully interactive Excel dashboard
- 22 Pivot Tables powering all calculations
- Dark professional theme — boardroom-ready
- Bangladesh 7-division map visual
- International world map for global distribution
- Year timeline slicer (2016–2021)
- Synchronized slicers across all dashboard visuals
- YoY comparison on every single KPI

### Business Impact
- Leadership can monitor $105M revenue portfolio
  without manual reporting delays
- Division managers see their performance ranked
  against all 7 divisions instantly
- Procurement team has supplier quantity rankings
  for negotiation leverage
- Finance team can track payment method trends
  and reduce cash handling risk
- Customer success team can identify and protect
  top 9,191 customers by spending volume

### Key Recommendations
1. **Implement pricing strategy** — 16% revenue growth
   came purely from volume; even a 2% unit price
   increase would add $2.1M revenue with zero
   new customers needed
2. **Invest in Sylhet division** — $5.5M revenue from
   a major division is significantly underperforming;
   targeted marketing and logistics investment needed
3. **Build a European regional strategy** — 42% of
   revenue from Europe warrants dedicated account
   management and localized marketing
4. **Promote mobile payments** — growing mobile from
   8% to 15% would improve transaction speed and
   data capture quality
5. **Create Week 1–3 promotions** — end-of-month
   (Week 4) spike is too concentrated; smoothing
   revenue across all 4 weeks reduces operational strain
6. **Launch Pooja-tier VIP program** — top customers
   buying 150K+ units deserve exclusive loyalty
   benefits to ensure retention

### Next Steps
1. Connect dashboard to live data source for
   automatic refresh
2. Add profitability layer — cost vs revenue per product
3. Build supplier performance scorecard with
   delivery time and quality metrics
4. Create customer churn analysis — who bought in
   prior years but dropped off?
5. Migrate to Power BI for more advanced sharing
   and scheduled reporting capabilities

---

## 🛠️ Tools Used
Microsoft Excel · Pivot Tables (22) · Pivot Charts ·
Slicers · Timeline Slicer · Map Charts ·
Advanced Dark Theme Formatting · E-Commerce Analytics · International Sales

---

## 📸 Dashboard Screenshots
![Operations Overview - Page 1](https://raw.githubusercontent.com/jessica-ernest/E-Commerce-Sales-Dashboard-Advanced-Excel-Pivot-Tables/main/WhatsApp%20Image%202026-04-13%20at%2013.44.08.jpeg)
![Customer & Global Analysis - Page 2](https://raw.githubusercontent.com/jessica-ernest/E-Commerce-Sales-Dashboard-Advanced-Excel-Pivot-Tables/main/WhatsApp%20Image%202026-04-13%20at%2013.44.08%20(1).jpeg)
