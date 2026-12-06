# Sales Data Dashboard (Power BI)

An interactive Power BI dashboard that gives a quick view of sales performance. It shows revenue, profit, orders and quantity, and lets the user explore the data by time, country, product category and sales channel.

![Dashboard Preview](images/dashboard.png)

> 📌 Add a screenshot of your dashboard to an `images` folder and name it `dashboard.png`.

---

## 🎯 Project Objective

Help business users answer questions like:

- How much revenue and profit are we making, and what is our gross margin?
- How do revenue and profit change month by month?
- Which countries bring the most revenue, and which bring the least?
- Which sales channel and which product category perform best?

---

## 📊 Dashboard Overview

The report has **one page ("Sales Dashboard")** with the following sections.

### KPI Cards
| KPI | Meaning |
|-----|---------|
| Total Revenue | Total sales amount |
| Total Gross Profit | Revenue minus cost of goods sold |
| Gross Margin | Gross profit as a percentage of revenue |
| Total Orders | Number of orders placed |
| Total Quantity | Number of units sold |

### Visuals
| Visual | Chart Type | Insight |
|--------|-----------|---------|
| Month wise Revenue and Profit | Line chart | Monthly trend of revenue and gross profit |
| Top 5 Country by Revenue | Bar chart | Best performing countries |
| Bottom 5 Country by Revenue | Bar chart | Weakest performing countries |
| Sales Channel Revenue Comparison | Pie chart | Revenue share of each sales channel |
| Product Category by Revenue | Donut chart | Contribution of each product category |
| Top 5 Country by Revenue (column view) | Column chart | Country comparison that reacts to the channel selection |

### Slicers (Filters)
- Quarter
- Month
- Product Category
- Country

### Interactivity
- Selecting a **sales channel** in the pie chart filters the country column chart and highlights the donut chart.
- Selecting a **quarter** filters the month-wise revenue and profit chart.
- Slicers filter the KPI cards and the other visuals on the page.

---

## 🗂️ Data Model

| Table | Purpose |
|-------|---------|
| `Sales_Data` | Fact table with sales transactions (country, product category, sales channel, etc.) |
| `Date_Table` | Calendar table used for Month and Quarter analysis |
| `All_Measures` | A table that stores all DAX measures in one place |

**Key DAX measures:** Total Revenue, Total Gross Profit, Gross Margin, Total Orders, Total Quantity.

---

## 🛠️ Tools Used

- **Power BI Desktop**: data modelling, DAX and report design
- **Power Query**: data cleaning and transformation
- **DAX**: calculated measures and the date table

---

## 🔍 Key Insights

- Total revenue is about **$645K** with a gross profit of about **$296K**, giving a gross margin of **45.9%**. The data covers **2,707 orders** and **6,698 units sold**.
- **June** had the highest revenue (about $69.5K), followed by July and November. **Q2** was the strongest quarter (about $182K).
- **February** had the lowest revenue (about $35.6K), and Q1 was the weakest quarter.
- **United Kingdom** is the top country by revenue (about $74K), followed by Germany. **Ireland** is the lowest (about $16.6K).
- **Online Store** brings the largest share of revenue (about 40%), followed by Corporate (about 28%).
- **Camping** has the highest contribution to both revenue (about 31%) and gross profit (about 29%), followed by Hiking.

> Note: currency is not stored in the data, so the $ sign is only an assumption. Change it if your data uses another currency.

---

## 🚀 How to Use This Project

1. Download or clone this repository.
2. Open `Sales_Data_Dashboard.pbix` in **Power BI Desktop** (free to download from Microsoft).
3. Use the slicers at the top to filter the data.
4. Click on any chart element to see the other visuals update.

```bash
git clone https://github.com/<your-username>/<your-repo-name>.git
```

---

## 📁 Repository Structure

```
├── Sales_Data_Dashboard.pbix   # Power BI report file
├── images/
│   └── dashboard.png           # Dashboard screenshot
└── README.md
```

---

## 👤 Author

**Shreyans**
Aspiring Data Analyst | SQL • Power BI • Python
📍 Chennai, India

🔗 [LinkedIn](https://www.linkedin.com/in/your-profile) | 📧 your-email@example.com

---

⭐ If you found this project helpful, please give it a star!
