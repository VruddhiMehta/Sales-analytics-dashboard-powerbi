# 🛒 Sales Analytics Dashboard – Power BI Project
Interactive Power BI dashboard for sales analytics 2019

An interactive 13-page Power BI dashboard analyzing **$34.49M** in sales revenue across 4 product categories for the year 2019. Built to demonstrate end-to-end analytics — from KPI tracking and category performance to AI-powered visuals like Decomposition Tree and Key Influencers.

---

## 📊 Key Metrics

| Metric | Value |
|---|---|
| Total Revenue | 34.49M |
| Total Profit | 21.44M |
| Total Quantity Sold | 209K |
| Total Orders | 178,437 |
| Avg Price Per Unit | 184.40 |
| Top Product | Macbook Pro Laptop (8.04M) |

---

## 🖼️ Dashboard Preview

### Overview Page
![Overview](1.png)

### Overview with Insights
![Overview Insights](2.png)

### Revenue Share & Product Treemap
![Revenue Share and Treemap](5.png)

### Quarterly Revenue Breakdown
![Quarterly Revenue](3.png)

### Monthly Waterfall & Revenue vs Quantity Scatter Plot
![Waterfall and Scatter](8.png)

### KPI Summary & Product-Level Sales Table
![KPI Summary](14.png)

---

## 🔍 Key Insights

- **Q4 drove 33.5% of annual revenue** ($11.5M) — clear holiday seasonality, with December peaking at $4.6M vs January's $1.8M low.
- **Balanced portfolio**: all 4 categories (Alimentation, Électronique, Sports, Vêtements) each contribute ~25% of revenue — no single category dominates.
- **Macbook Pro Laptop** is the top revenue product ($8M, ~23% of total revenue) and the strongest positive influencer on turnover per the AI-powered Key Influencers visual.
- **Revenue vs Quantity Scatter Plot** identifies premium vs mass-market products — Macbook Pro (high revenue, low quantity) vs AA Batteries (high quantity, low revenue).
- **Revenue and profit move in parallel** month-over-month, indicating no unexpected cost spikes.
- Decomposition Tree shows the highest revenue path: **Sports category → Macbook Pro Laptop → San Francisco**.

---

## 🛠️ Tools & Techniques Used

- **Power BI Desktop** – report building & data modeling
- **DAX** – calculated measures and columns (Sales Target Achieved/Not Achieved, Category % Share, Average Order Day, etc.)
- **Power Query** – data cleaning and transformation
- **Visuals used**: KPI cards, Gauge, Donut chart, Bar/Funnel charts, Line/Area charts, Map (City-wise Revenue), Waterfall chart, Scatter plot, Treemap, Decomposition Tree, Key Influencers, Q&A visual
- **Interactivity**: Drill-through pages, custom tooltips, slicers, visual/page/report-level filters

---

## 📁 Repository Contents


├── Sales_Analytics_Dashboard.pbix   # Power BI project file
├── screenshots/                     # Dashboard page screenshots
└── README.md                        # Project documentation


---

## 👩‍💻 About

Built by Vruddhi Mehta as part of Data Analytics training at Two Dimension Institute, Pune.

🔗 Portfolio: [vruddhimehta.github.io](https://vruddhimehta.github.io)
