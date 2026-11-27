# Sales Dashboard - Power BI

Interactive Sales Dashboard built in Power BI using 527 orders and 45 products. Shows Sales, Profit, Category & Payment trends using DAX and interactive filters.

## 📊 Dashboard Preview
![Dashboard](SALES%20DASHBOARD%20.pbix)

## 📁 Data Size
- Input Data: 527 rows, 6 columns (DATE, PRODUCT ID, QUANTITY, SALE TYPE, PAYMENT MODE, DISCOUNT %)
- Master Data: 45 rows, 6 columns (PRODUCT ID, PRODUCT, CATEGORY, UOM, BUYING PRICE, SELLING PRICE)
- Period: 2024 - 2025
- Total Products: 45
- Total Categories: 5

## 🎯 KPIs
- Total Sales: 170.64K
- Total Quantity: 4280
- Total Profit: 14K
- Profit %: 9%

## 📈 Charts Used
- Line Chart - Sales & Profit By Month
- Clustered Bar Chart - Sales By Type
- Clustered Column Chart - Sales By Product
- Area Chart - Daily Sales
- Donut Chart - Sales By Payment Mode
- Pie Chart - Sales By Category
- Card Visual - For KPIs
- Slicer - For Year & Month Filter

## 🔍 Key Insights
1. PersonalCare is the top category
2. Direct Sales is higher than Online Sales
3. Cash is the most used payment mode

## 🛠️ Tools Used
- Power BI
- Excel
- DAX Measures

## DAX Measures Used
- Total Sales = SUM(Selling Value)
- Total Profit = Selling Value - Buying Value
- Profit % = Profit / Sales * 100
