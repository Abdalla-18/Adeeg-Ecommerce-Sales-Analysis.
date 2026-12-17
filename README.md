1. Project Overview
Adeeg.com is a fictional portfolio business concept inspired by the Hayat Market retail context in Mogadishu. The concept covers groceries, fresh food, clothing, and electronics, with citywide delivery.

This project demonstrates how transactional sample data can be prepared, modeled, analyzed, and presented through an interactive Power BI dashboard. The dataset is synthetic and does not represent actual sales, customers, or business records from Adeeg.com or Hayat Market.
2. Business Questions
- How much sales revenue and profit does the sample business generate?
- How many orders and product units are represented?
- What is the average order value (AOV)?
- Which Mogadishu districts contribute the most sales?
- Which product categories and sub-categories perform best?
- Which payment methods are most commonly represented?
- How does performance vary by month and year?
3. Tools
Tool	Use
Microsoft Power BI Desktop	Data model, DAX measures, interactive dashboard
Power Query	Data import, cleaning, and transformation
DAX	KPI and analytical measures
Microsoft Excel / CSV	Sample dataset storage and inspection
GitHub	Project versioning and portfolio presentation
4. Dataset
The repository includes two related tables and an Excel workbook:
- Dataset/Adeeg_Orders_Sample.csv — 500 order records.
- Dataset/Adeeg_Details_Sample.csv — 1,500 order-line records.
- Dataset/Adeeg.com_Portfolio_Dataset.xlsx — workbook containing the Orders and Details sheets.
Table overview
Adeeg_Orders
- Order ID — order identifier
- Order Date — order date
- CustomerName — fictional Somali customer name
- State — administrative area (Banaadir)
- City — sample Mogadishu district
Adeeg_Details
- Order ID — order identifier linking to Orders
- Amount — line-level sales amount
- Profit — line-level profit
- Quantity — units in the order line
- Category — product category
- Sub-Category — product sub-category
- Payment-Mode — sample payment method
The sample order dates cover 2025-01-01 to 2026-12-15. The year distribution is: 2025: 247 orders, 2026: 253 orders.
5. Data Preparation
The sample data was adapted for a Mogadishu-focused e-commerce scenario:
- Customer names and location values were localized with fictional Somali examples.
- State is set to Banaadir and City contains sample Mogadishu district names.
- Product categories and sub-categories were added for groceries, fresh food, clothing, and electronics.
- Payment-Mode was added with sample options such as EVC Plus, Zaad, Sahal, Cash on Delivery, Bank Transfer, and Card.
- Year, Month, and Month Number can be derived from Order Date for time-based reporting.
6. Data Model
Create an active relationship using Order ID:

Adeeg_Orders[Order ID] (1)  →  Adeeg_Details[Order ID] (*)

Recommended relationship settings:
- Cardinality: One-to-many (1:*) from Orders to Details.
- Cross-filter direction: Single.
- Active relationship: Yes.
Orders is the one-side table because each order ID occurs once there. Details is the many-side table because one order may contain multiple product lines.
7. Key Measures
The complete DAX examples are in [DAX-Measures.md](Documentation/DAX-Measures.md).
KPI	Sample value calculated from included CSVs
Total Sales	$90,357.59
Total Profit	$14,812.02
Total Quantity	4,455
Total Orders	500
Average Order Value	$180.72
AOV is calculated as total sales divided by the distinct count of orders, not as a sum of row-level AOV values.
8. Dashboard Contents
The supplied dashboard screenshot includes:
- KPI cards for sales, quantity, profit, and AOV.
- Sales by district.
- Sales by payment method.
- Monthly profit.
- Sales by customer.
- Quantity by category.
- Sales by sub-category.
- Year and quarter filtering.
9. Initial Observations From the Sample Data
These are descriptive observations from the included synthetic dataset, not claims about a real company:
- The dataset contains 500 unique orders and 1,500 order-line records.
- The sample covers 2 calendar years: 2025, 2026.
- The largest payment-method sales total is EVC Plus ($31,121.83).
- The largest category by total units is Groceries (1,528 units).
- The top district by sample sales is Wardhiigley ($8,444.25).
See [Business-Insights.md](Documentation/Business-Insights.md) for additional notes and interpretation.
10. Repository Structure
Adeeg-Ecommerce-Sales-Analysis/
├── Dataset/
│   ├── Adeeg_Orders_Sample.csv
│   ├── Adeeg_Details_Sample.csv
│   └── Adeeg.com_Portfolio_Dataset.xlsx
├── PowerBI/
│   └── ADD_YOUR_PBIX_HERE.md
├── Screenshots/
│   └── Dashboard.png
├── Documentation/
│   ├── Project-Documentation.pdf
│   ├── Data-Dictionary.md
│   ├── DAX-Measures.md
│   ├── Data-Model.md
│   └── Business-Insights.md
├── .gitignore
└── README.md
11. How to Use
1. Download or clone this repository.
2. Open Dataset/Adeeg.com_Portfolio_Dataset.xlsx or import the two CSV files into Power BI Desktop.
3. Create the Order ID relationship described above.
4. Add the DAX measures from Documentation/DAX-Measures.md.
5. Build or review the report and use the year/quarter filters to explore the sample data.
The .pbix file is not included in this package because the Power BI Desktop project file was not provided. Add your saved report to the PowerBI/ folder before publishing the complete project.
12. Limitations and Responsible Use
- All records are synthetic portfolio data.
- The project is for learning and demonstration only.
- Results should not be interpreted as actual Adeeg.com or Hayat Market business performance.
- Payment methods, customer names, and district-level activity are illustrative.
13. Author:
Abdalla Farah.
Aspiring Data Analyst | Power BI | Python | SQL | Data Visualization
Mogadishu, Somalia
If you find this project useful, feel free to explore the repository.
