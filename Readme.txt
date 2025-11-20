Maven Market Power BI Analytics Project

 **Project Overview**

The *Maven Market Power BI Analytics Project* focuses on analyzing sales, customer behavior, product performance, and regional trends for a global retail chain.
This project aims to convert raw transactional data into meaningful business insights by designing a fully interactive Power BI dashboard that enables better decision-making for stakeholders.

The dashboard highlights performance indicators, identifies growth opportunities, and uncovers key patterns across markets, customers, and product categories.

---

## 📂 **Dataset Description**

The Maven Market dataset includes multiple CSV files containing structured business data:

### **1. Sales Dataset**

* Order ID
* Order Date & Ship Date
* Product ID & Category
* Quantity, Discount, Sales, Profit
* Store & Market information

### **2. Customer Dataset**

* Customer ID
* Customer Name
* Segment and demographics
* Geographic location

### **3. Product Dataset**

* Product ID
* Product Name
* Category & Subcategory
* List Price, Cost, Margin

### **4. Market / Region Dataset**

* Market names
* Country, State, and City
* Regional hierarchies

These datasets were cleaned, modeled, and connected to build a unified analytical report.

---

**Project Objectives**

* Understand overall **sales and profit performance**
* Identify **top-performing and underperforming** product categories
* Analyze **regional trends** and market contributions
* Study **customer purchasing behavior** and segmentation
* Measure **yearly and monthly growth** across regions
* Build an interactive Power BI dashboard for management use

---
Steps Performed in Power BI

1. Data Importing**

Imported all Maven Market CSV files into Power BI Desktop.

2. Data Cleaning (Power Query)

* Removed duplicates and null values
* Standardized data types
* Fixed inconsistent date formats
* Cleaned product names and category labels
* Applied transformations such as merge, append, and column formatting

3. Data Modeling

Created a **star schema model** with:

* Fact Table → Sales
* Dimension Tables → Products, Customers, Markets, Orders

Defined:

* Primary & foreign key relationships
* One-to-many and many-to-one relations
* Proper cardinalities and cross-filter directions

4. DAX Measures Created**

Developed DAX measures such as:

* Total Sales
* Total Profit
* Total Quantity
* Profit Margin %
* YoY Sales Growth
* Average Order Value
* Top N Category Sales
* Running Total Sales

5. Dashboard Design & Visuals**

Created a multi-page dashboard with:

 **Overview Page**

* Total Sales, Profit, Quantity
* Sales trend by month
* Profit margin KPIs
* Category contribution charts

 **Product Performance Page**

* Top 10 products by revenue
* Category/Subcategory performance
* Discount vs profit relationship
* Low-performing products

🔹 **Regional Insights Page**

* Sales by region, country, state
* Interactive map visual
* Profitability by market

🔹 **Customer Insights Page**

* Customer segmentation
* Segment-wise sales & profit
* Repeat customer patterns
* High-value customer identification

🔹 **Filters**

* Date, region, category, subcategory, segment, product name

---

Key Insights from the Dashboard

* Identified top-performing markets contributing the highest revenue
* Found product categories responsible for majority of sales and profit
* Detected seasonal buying patterns
* Observed discount impact on profit margins
* Highlighted customer groups contributing the most to sales
* Recognized weak regions for strategic improvement

---

Tools & Technologies Used

* Power BI Desktop
* Power Query (ETL)
* DAX (Data Analysis Expressions)
* Data Modeling Concepts
* CSV Dataset from Maven Analytics

---

 **Project Folder Structure**

```
📦 Maven-Market-PowerBI
 ┣ 📂 Dataset
 ┣ 📂 Documentation
 ┣ 📂 Screenshots
 ┣ 📄 Maven_Market_Dashboard.pbix
 ┣ 📄 README.md
```

---

If you found this project helpful, feel free to give it a star on GitHub!**
