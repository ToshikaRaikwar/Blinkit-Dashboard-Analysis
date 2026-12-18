# 🛒 Blinkit Sales Analysis – Power BI Dashboard

An interactive Power BI dashboard analysing sales performance, customer ratings and outlet performance for **Blinkit**, India's quick-commerce grocery app.

![Dashboard Preview](screenshots/dashboard.png)

---

## 📌 Project Objective

Run a full analysis of Blinkit's sales performance, customer satisfaction and outlet distribution, and turn it into an interactive dashboard that answers specific business requirements.

---

## 📂 Dataset

| Detail | Value |
|---|---|
| Source | Excel file (`BlinkIT Grocery Data.xlsx`) |
| Rows | 8,523 (each row is one item sold) |
| Columns | 12 |

**Key fields:** Item Fat Content, Item Identifier, Item Type, Outlet Establishment Year, Outlet Identifier, Outlet Location Type, Outlet Size, Outlet Type, Item Visibility, Item Weight, Sales, Rating

---

## 🛠️ Tools & Skills Used

- **Power BI Desktop**
- **Power Query**: data cleaning and transformation
- **DAX**: KPI measures
- **Field parameters**: one dashboard that switches between metrics
- **Data visualisation**: donut, bar, stacked bar, line, funnel and matrix charts, KPI cards
- **Interactivity**: slicers, edit interactions (filter instead of highlight), reset button

---

## 🔄 Project Workflow

1. Gather business requirements
2. Walk through the data and connect it (Excel)
3. Check data quality and clean the data
4. Write DAX calculations
5. Set up the dashboard layout and canvas
6. Build and format the charts
7. Add slicers and interactive filters
8. Generate insights

---

## 🧹 Data Cleaning (Power Query)

- Standardised inconsistent **Item Fat Content** values:
  - `LF`, `low fat` → **Low Fat**
  - `reg` → **Regular**
- Checked column quality: all key dimension fields were 100% valid. `Item Weight` has about 16% empty values but isn't used in the analysis.

---

## 📐 DAX Measures

```DAX
Total Sales     = SUM('BlinkIT Grocery Data'[Sales])
Avg Sales       = AVERAGE('BlinkIT Grocery Data'[Sales])
No of Items     = COUNTROWS('BlinkIT Grocery Data')
Avg Rating      = AVERAGE('BlinkIT Grocery Data'[Rating])
```

A **field parameter** (`Metrics`) lets users switch every chart between Total Sales, Average Sales, Number of Items and Average Rating.

---

## 📊 Dashboard Components

### KPIs
| KPI | Value |
|---|---|
| Total Sales | **$1.20M** |
| Average Sales | **$141** |
| Number of Items | **8,523** |
| Average Rating | **3.9** |

### Charts
| Requirement | Chart Type |
|---|---|
| Total Sales by Fat Content | Donut chart |
| Total Sales by Item Type | Bar chart |
| Fat Content by Outlet (Tier) | Stacked bar chart |
| Total Sales by Outlet Establishment Year | Line chart |
| Sales by Outlet Size | Donut chart |
| Sales by Outlet Location | Funnel chart |
| All Metrics by Outlet Type | Matrix |

### Filters
- Outlet Location Type, Outlet Size and Item Type slicers
- Clicking a chart filters the whole dashboard (set through Edit Interactions)
- Reset-filters button

---

## 💡 Key Insights

- **Low Fat** products make up about **65%** of sales; Regular items make up about 35%.
- **Tier 3** outlets bring in the most sales, followed by Tier 2 and Tier 1.
- **Fruits & Vegetables** is the best-selling category, followed by **Snack Foods** and **Household** items.
- Outlets established in **2018** have the highest sales. Outlets from 2011 have the lowest.
- **Medium**-sized outlets bring in the most revenue, followed by Small. High-size outlets bring in the least.
- The average customer rating of **3.9** suggests room to improve product quality and delivery experience.

---

## 📁 Repository Structure

```
├── Blinkit_Analysis.pbix        # Power BI report
├── BlinkIT Grocery Data.xlsx    # Dataset
├── screenshots/
│   └── dashboard.png            # Dashboard preview
└── README.md
```

---

## 🚀 How to Use

1. Download or clone this repository.
2. Open `Blinkit_Analysis.pbix` in **Power BI Desktop** (free).
3. If the data source path errors, go to **Transform data → Data source settings** and point it to the Excel file.

---

## 🙏 Acknowledgement

Built by following a YouTube tutorial on Power BI project development: [Amazing Real Time Power BI Project | Start to End Analysis](https://www.youtube.com/watch?v=mmxVCFceQgU)

---

## 👤 Author

**Toshika Raikwar**
<!-- Add your LinkedIn / email here -->
