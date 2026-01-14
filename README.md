# Product-Demand-Supply-Analysis
# 📊 Product Demand & Availability Analysis for Business Optimization


### Dashboard Link  
https://app.powerbi.com/groups/6d8d2a0c-97ff-4dea-b675-0c9204dbcd55/reports/c0324cb8-d70b-4db4-b8f4-d21af14789e6/9349fb6dcbc97c1794c0?experience=power-bi

---

## 🧩 Problem Statement

This dashboard is designed to help businesses optimize supply, demand, and inventory performance through data-driven insights.  
It enables stakeholders to monitor demand versus availability, identify supply shortages, and analyze profit and loss caused by overstocking or understocking.

By leveraging this dashboard, organizations can improve inventory planning, reduce losses, and enhance overall business optimization.

---

## 🛠 Tools & Technologies Used

- SQL Server  
- Power BI Desktop  
- Power BI Service  
- Power Query Editor  
- DAX (Data Analysis Expressions)  
- CSV Datasets  

---

## 📂 Dataset Information

- **Products.csv** – Product master data  
- **Test Environment Inventory Dataset.csv** – Demand and availability data  

### Data Integration
- A SQL database named **test** was created.
- Both CSV files were imported as flat files into SQL Server.
- A **LEFT JOIN** was implemented on **Product ID** between inventory and products tables.
- The joined data was loaded into Power BI using SQL Database connector.

---

## 🔄 Steps Followed

- Step 1: Created a database named `test` in SQL Server  
- Step 2: Imported CSV files as flat files into SQL Server  
- Step 3: Implemented a LEFT JOIN on Product ID between inventory and products tables  
- Step 4: Connected SQL Database to Power BI and loaded the data  
- Step 5: Opened Power Query Editor and changed Order Date data type to Date  
- Step 6: Loaded transformed data into Power BI model  
- Step 7: Created calculated columns and DAX measures  
- Step 8: Designed KPIs using custom background images  
- Step 9: Published the report to Power BI Service  

---

## 📐 DAX Measures (KPI – Supply & Demand)

```DAX
Total Number Of Days = 
DISTINCTCOUNT('Demand/Availability'[Order_Date_DD_MM_YYYY])
````

```DAX
Total Demand = 
SUM('Demand/Availability'[Demand])
```

```DAX
Total Availability = 
SUM('Demand/Availability'[Availability])
```

```DAX
Average Demand Per Day = 
DIVIDE([Total Demand], [Total Number Of Days])
```

```DAX
Average Availability Per Day = 
DIVIDE([Total Availability], [Total Number Of Days])
```

```DAX
Total Supply Shortage = 
[Total Demand] - [Total Availability]
```

---

## 📉 Profit & Loss Analysis

### Calculated Column (Power Query)

```text
Loss/Profit = Availability - Demand
```

---

## 📊 DAX Measures (KPI – Financial Impact)

```DAX
Total Loss = 
SUMX(
    FILTER(
        'Demand/Availability',
        'Demand/Availability'[Loss/Profit] < 0
    ),
    'Demand/Availability'[Loss/Profit] * 'Demand/Availability'[Unit_Price]
) * -1
```

```DAX
Total Profit = 
SUMX(
    FILTER(
        'Demand/Availability',
        'Demand/Availability'[Loss/Profit] > 0
    ),
    'Demand/Availability'[Loss/Profit] * 'Demand/Availability'[Unit_Price]
)
```

```DAX
Average Loss Per Day = 
DIVIDE([Total Loss], [Total Number Of Days])
```

---

## 📊 KPIs Included in Dashboard

### Supply & Demand KPIs

* Average Demand Per Day
* Average Availability Per Day
* Total Supply Shortage

### Financial KPIs

* Total Profit
* Total Loss
* Average Daily Loss

Custom background images were used to enhance KPI presentation and dashboard aesthetics.

---

## 📸 Dashboard Snapshots

### Page 1 – Supply & Demand KPIs

![Supply and Demand Dashboard](dashboard_page_1.png)

### Page 2 – Profit & Loss KPIs

![Profit and Loss Dashboard](dashboard_page_2.png)

---

## 🔍 Insights

* Supply shortages occur when demand exceeds availability
* Overstocking leads to excess inventory but contributes to profit
* Average daily loss highlights inefficiencies in demand forecasting
* Dashboard supports data-driven inventory and supply chain optimization

---

## 🚀 Deployment

* Report published to Power BI Service
* Dashboard accessible through shared Power BI link

---

## ✅ Conclusion

This project demonstrates an end-to-end business intelligence solution using SQL and Power BI.
It showcases how data integration, transformation, and advanced DAX calculations can deliver actionable insights for optimizing supply-demand balance and financial performance.

---

## 📌 Key Skills Demonstrated

* SQL Database & Joins
* Power BI Data Modeling
* Power Query Transformations
* Advanced DAX Measures
* KPI Design & Dashboard Development
* Business Insight Generation






