# Retail Sales Performance Dashboard (SSRS)

## Project Overview
This project focuses on the design and development of a professional **business intelligence report** using **SQL Server Reporting Services (SSRS)**.  
The report, titled **"Regional Sales Performance Report 2026"**, provides a high-level summary of sales distribution across major Pakistani regions to support **data-driven decision making**.

---

##  Report Visualization
The report follows a clean, corporate design and includes the following components:

### 🔹 Professional Header
- Clearly displays the report title and reporting period
- Enhances readability for business stakeholders

### 🔹 Interactive Table
- Displays detailed sales figures for key cities:
  - Lahore  
  - Faisalabad  
  - Multan  
- Supports grouped and summarized views

### 🔹 Performance Chart
- **Column Chart (Bar Graph)** for regional sales comparison
- Enables quick identification of top-performing regions

---

##  Technical Implementation

###  Data Connectivity
- **Shared Data Source**  
  Connected to a local **Microsoft SQL Server** instance targeting the `Sales_DB` database.

- **Shared Dataset**  
  Uses optimized SQL queries to retrieve **aggregated sales data** from the `Sales_Summary` table.

---

###  Key Features & Formatting
-  **Currency Formatting**  
  Sales values are formatted using professional currency symbols (USD / PKR).

- **Data Grouping**  
  - City-level grouping applied  
  - Eliminates duplicate city records  
  - Displays consolidated total sales per region

-  **Design Surface**  
  Custom report layout built using **Visual Studio Report Designer**.

---

##  Business Insights Delivered
The report provides actionable insights, including:

- 🥇 **Highest Performing Regions**  
  Identification of top revenue-generating cities such as **Lahore** and **Faisalabad**.

-  **Regional Sales Distribution**  
  Visual breakdown of market presence across major metropolitan areas.

---



---

## Deployment Instructions

1. Ensure **SQL Server Reporting Services (SSRS)** is installed and properly configured.
2. Deploy the **Shared Data Source** and connect it to your local `Sales_DB`.
3. Open `SalesReport.rdl` in **Visual Studio**.
4. Click on the **Preview** tab to generate and view the report in real time.

---

## Tools & Technologies
- SQL Server  
- SQL Server Reporting Services (SSRS)  
- Visual Studio (SSDT)  
- T-SQL  

---

## Use Case
Ideal for:
- BI & Data Analytics portfolios  
- SSRS practice projects  
- Retail sales performance analysis  
- Interview & resume demonstrations  

---

