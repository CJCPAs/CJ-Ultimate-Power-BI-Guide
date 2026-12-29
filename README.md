# The Ultimate Power BI Guide

> **A free, plain-English guide to Microsoft Power BI**
> From absolute beginner to advanced user - with click-by-click instructions, real examples, and common mistakes to avoid.

> **⚠️ DISCLAIMER: EDUCATIONAL PURPOSES ONLY**
>
> This guide is for **informational and educational purposes only** and does not constitute professional accounting, tax, legal, data engineering, software, security, or technical advice. Using it does not create a client relationship. It was written with AI assistance and may contain errors, be incomplete, or become outdated as Microsoft releases new versions. It is provided "as is" and is not affiliated with Microsoft. **Always verify information against [official Microsoft documentation](https://learn.microsoft.com/en-us/power-bi/)** and test thoroughly before relying on a report. See the [full disclaimer](#important-disclaimer) below.

---

## Start Here

This guide is for people who work with numbers and want to report on them in Power BI: accountants, analysts, and small business owners. The early sections assume no experience. You need a Windows PC to follow the Desktop steps.

| If you want to... | Go to |
|-------------------|-------|
| Build your first report | [Your First Report](#your-first-report---complete-tutorial) |
| Know what it costs and who needs a license | [Licensing](#licensing) |
| Build a trial balance, P&L, or WIP schedule, with sample files | [Accounting and Finance Patterns](docs/accounting-finance-patterns.md) |
| Limit who sees which rows | [Row-Level Security](#row-level-security-rls), then [Testing Row-Level Security](docs/rls-testing.md) |
| Fix something that is broken | [Troubleshooting Guide](#troubleshooting-guide) |
| Check whether a feature you use is going away | [Retirements and Deadlines](#retirements-and-deadlines) |
| Track changes to a report with Git | [Project Files, TMDL, and Git](docs/pbip-tmdl-git.md) |
| Use visual calculations or DAX functions of your own | [Newer DAX Features](docs/newer-dax-features.md) |

---

## Table of Contents

### Part 1: Foundations
1. [Glossary of Terms](#glossary-of-terms)
2. [What is Power BI?](#what-is-power-bi)
3. [Getting Started](#getting-started)
4. [Your First Report - Complete Tutorial](#your-first-report---complete-tutorial)

### Part 2: Data
5. [Data Connections](#data-connections)
6. [Power Query - Transform Your Data](#power-query---transform-your-data)
7. [Query Folding - The Secret to Performance](#query-folding---the-secret-to-performance)
8. [Data Modeling](#data-modeling)
9. [Relationships](#relationships)

### Part 3: Calculations
10. [DAX - From Basics to Advanced](#dax---from-basics-to-advanced)
11. [Measures vs Calculated Columns](#measures-vs-calculated-columns)
12. [Advanced DAX Patterns](#advanced-dax-patterns)
    - Separate page: [Accounting and Finance Patterns](docs/accounting-finance-patterns.md) (trial balance, P&L, WIP)
    - Separate page: [Newer DAX Features](docs/newer-dax-features.md) (visual calculations, user-defined functions)

### Part 4: Visualizations
13. [Visualizations](#visualizations)
14. [Report Design and UX Principles](#report-design-and-ux-principles)
15. [Slicers and Filters](#slicers-and-filters)
16. [Bookmarks](#bookmarks)
17. [Drill-Throughs](#drill-throughs)

### Part 5: AI and Smart Features
18. [AI Visuals and Smart Features](#ai-visuals-and-smart-features)

### Part 6: Modern Features
19. [Field Parameters](#field-parameters)
20. [Calculation Groups](#calculation-groups)
21. [Composite Models and DirectQuery](#composite-models-and-directquery)
22. [Dataflows](#dataflows)

### Part 7: Security and Sharing
23. [Row-Level Security (RLS)](#row-level-security-rls)
    - Separate page: [Testing Row-Level Security](docs/rls-testing.md)
24. [Publishing to Power BI Service](#publishing-to-power-bi-service)
25. [Scheduled Refresh](#scheduled-refresh)

### Part 8: Optimization and Tools
26. [Performance Optimization Deep Dive](#performance-optimization-deep-dive)
27. [External Tools](#external-tools)
28. [Best Practices](#best-practices)
    - Separate page: [Project Files (PBIP), TMDL, and Git](docs/pbip-tmdl-git.md)

### Part 9: Reference
29. [Common Mistakes and How to Avoid Them](#common-mistakes-and-how-to-avoid-them)
30. [Troubleshooting Guide](#troubleshooting-guide)
31. [FAQ - Frequently Asked Questions](#faq---frequently-asked-questions)
32. [Quick Reference Cheat Sheet](#quick-reference-cheat-sheet)
33. [Retirements and Deadlines](#retirements-and-deadlines)
34. [Learning Path Progression](#learning-path-progression)
35. [Certification Exams](#certification-exams)
36. [Important Disclaimer](#important-disclaimer)

---

## Glossary of Terms

Before diving in, let's define the key terms you'll encounter. Bookmark this section!

| Term | Plain English Definition |
|------|--------------------------|
| **Power BI Desktop** | Free Windows application where you build reports |
| **Power BI Service** | Website (app.powerbi.com) where you share reports |
| **Report** | A collection of visualizations on one or more pages |
| **Dashboard** | A single-page summary in the Service, with tiles pinned from one or more reports |
| **Semantic Model** | Your tables, relationships, and measures - what reports query |
| **Dataset** | The old name for a semantic model ([renamed by Microsoft](https://learn.microsoft.com/en-us/power-bi/connect-data/service-datasets-rename)); older screens, APIs, and articles may still use it |
| **Workspace** | A folder in Power BI Service for organizing content |
| **DAX** | Data Analysis Expressions - the formula language |
| **M / Power Query** | The data transformation language |
| **Measure** | A calculation that responds to filters (dynamic) |
| **Calculated Column** | A column added via formula (static per row) |
| **Dimension Table** | Contains descriptive data (Products, Customers, Dates) |
| **Fact Table** | Contains numbers to analyze (Sales, Orders, Transactions) |
| **Star Schema** | Best practice data model design |
| **Cardinality** | For relationships: how rows relate between tables (1:Many, Many:1). For a column: how many distinct values it holds |
| **Filter Context** | What filters are active when a calculation runs |
| **Row Context** | The current row being evaluated |
| **Slicer** | Visual filter that users can interact with |
| **DirectQuery** | Data stays in the source; each visual sends queries to it |
| **Import Mode** | Data loaded into Power BI's memory; it is only as current as the last refresh |
| **Direct Lake** | Fabric mode that reads OneLake tables directly, without a separate import (needs Fabric capacity) |
| **Gateway** | Software that connects cloud service to on-premises data |
| **RLS** | Row-Level Security - restricts data by user |
| **Query Folding** | When transformations are pushed to the data source |
| **Aggregation** | Combining data (SUM, COUNT, AVERAGE, etc.) |
| **Visual Calculation** | A DAX formula that lives on one visual ([more](docs/newer-dax-features.md#visual-calculations)) |
| **UDF** | User-defined function: a named DAX formula you can reuse in many measures ([more](docs/newer-dax-features.md#user-defined-functions-udfs)) |
| **PBIP / TMDL** | A report saved as a folder of text files / the text format for the model ([more](docs/pbip-tmdl-git.md)) |
| **Hierarchy** | Levels of data (Year > Quarter > Month > Day) |
| **Drill-down** | Navigate through hierarchy levels |
| **Drill-through** | Navigate to a detail page |
| **Bookmark** | Saved state of a report page |
| **Tooltip** | Information shown when hovering over data |
| **Canvas** | The design area where you place visuals |
| **Well** | Drop zones in the Visualizations pane (X-axis, Y-axis, Values, Legend) |
| **Refresh** | Reloading data from source |
| **Incremental Refresh** | Only refreshing new/changed data |

---

## What is Power BI?

**Power BI** is Microsoft's business intelligence tool that transforms your raw data into beautiful, interactive reports and dashboards. It uses the same Power Query and data-model ideas as Excel, but is built for larger data, reusable measures, and sharing.

### Power BI Family

| Component | What It Does | Who Uses It |
|-----------|--------------|-------------|
| **Power BI Desktop** | Free application to create reports | Report creators, analysts |
| **Power BI Service** | Cloud platform to share and collaborate | Everyone in the organization |
| **Power BI Mobile** | View reports on phones/tablets | Users on the go |
| **Power BI Report Server** | On-premises report hosting | Organizations requiring local storage |

### Why Use Power BI?

✅ **Free to download** - Power BI Desktop costs $0 (sharing usually needs a paid license - see [Licensing](#licensing))  
✅ **Connects to 100+ data sources** - Excel, SQL, Web, APIs, and more  
✅ **No coding required to start** - Drag and drop interface (DAX and M come later)  
✅ **Automatic updates** - Imported data updates on each scheduled refresh; DirectQuery reads the source when visuals load  
✅ **Beautiful visualizations** - Professional charts in seconds  
✅ **Share anywhere** - Web, mobile, embedded in apps  

---

## Getting Started

### Step 1: Download Power BI Desktop

**Click-by-Click Instructions:**
1. Check that you have a Windows PC (there is no Mac version)
2. Choose one source:
   - **Microsoft Store**: search for "Power BI Desktop" and click **Install**. It updates itself and does not need administrator rights
   - **[Microsoft Download Center](https://www.microsoft.com/en-us/download/details.aspx?id=58494)**: download and run `PBIDesktopSetup_x64.exe`. This needs administrator rights, and you update it yourself
3. Launch Power BI Desktop

More detail: [Get Power BI Desktop](https://learn.microsoft.com/en-us/power-bi/fundamentals/desktop-get-the-desktop). Microsoft updates Desktop about monthly, so some button names and positions in this guide may differ slightly from your version.

### Step 2: Understanding the Interface

```
┌───────────────────────────────────────────────────────────────────────────┐
│  File  Home  Insert  Modeling  View  Optimize  Help                       │
├────────┬──────────────────────────┬─────────┬────────────────┬────────────┤
│ Report │                          │         │                │            │
│ Table  │      REPORT CANVAS       │ FILTERS │ VISUALIZATIONS │ DATA       │
│ Model  │                          │ PANE    │ PANE           │ PANE       │
│ DAX    │ (Where your visuals go)  │         │ (pick a chart  │ (tables,   │
│ query  │                          │         │ and fill its   │ columns,   │
│ TMDL   │                          │         │ wells)         │ measures)  │
├────────┴──────────────────────────┴─────────┴────────────────┴────────────┤
│  Page tabs                                                                │
└───────────────────────────────────────────────────────────────────────────┘
```

**The Views (icons on the left edge):**

| View | Icon | Purpose |
|------|------|---------|
| **Report View** | Chart icon | Create visualizations and reports |
| **Table View** | Grid icon | View and inspect your data in table format |
| **Model View** | Diagram icon | See and manage relationships between tables |
| **[DAX query view](https://learn.microsoft.com/en-us/power-bi/transform-model/dax-query-view)** | DAX icon | Write and run DAX queries to test measures |
| **[TMDL view](https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-tmdl-view)** | TMDL icon | Script model changes as code (advanced) |

---

## Your First Report - Complete Tutorial

Let's build a complete report from scratch! This hands-on tutorial takes you through every step.

### The Scenario

You're a sales analyst at a company. You have an Excel file with sales data and need to create a report showing:
- Total sales by region
- Sales trend over time
- Top products
- Interactive filters

### Step 1: Prepare Your Data

Create an Excel file called `SalesData.xlsx` with this data (made-up numbers; add your own extra rows):

**Sales Sheet:**
```
| OrderID | Date       | Product      | Region | Quantity | UnitPrice | CustomerName |
|---------|------------|--------------|--------|----------|-----------|--------------|
| 1001    | 2024-01-05 | Laptop       | East   | 2        | 999       | John Smith   |
| 1002    | 2024-01-06 | Mouse        | West   | 5        | 29        | Jane Doe     |
| 1003    | 2024-01-07 | Keyboard     | East   | 3        | 79        | Bob Johnson  |
| 1004    | 2024-01-10 | Monitor      | South  | 1        | 399       | Alice Brown  |
| 1005    | 2024-01-12 | Laptop       | North  | 1        | 999       | Charlie Wilson |
| 1006    | 2024-01-15 | Headphones   | East   | 4        | 149       | Diana Lee    |
| 1007    | 2024-01-18 | Mouse        | South  | 10       | 29        | Eva Martinez |
| 1008    | 2024-01-20 | Laptop       | West   | 3        | 999       | Frank Garcia |
...add 50+ rows with dates through December 2024
```

**Important:** In Excel, select your data and press **Ctrl+T** to convert it to a Table!

### Step 2: Connect to Your Data

**Click-by-Click:**
1. Open **Power BI Desktop**
2. Click **Home** > **Get Data** > **Excel Workbook**
3. Navigate to `SalesData.xlsx` and click **Open**
4. In the Navigator:
   - Check the box next to your table (likely named "Table1" or "Sales")
   - Click **Transform Data** (not Load!)
5. In Power Query, look at **Query Settings** > **Name**. If it says something like `Table1`, rename it to `Sales` - every formula below uses that name

### Step 3: Transform Your Data in Power Query

**Add a Revenue Column:**
1. Click **Add Column** tab
2. Click **Custom Column**
3. Name: `Revenue`
4. Formula: `[Quantity] * [UnitPrice]`
5. Click **OK**

**Ensure Correct Data Types:**
1. Click on `Date` column header
2. Change type to **Date**
3. Click on `Revenue` column header
4. Change type to **Fixed decimal number** (the right type for money)

**Click Home > Close & Apply**

**Tie it out:** Compare the row count and the total of `Revenue` with the Excel file before you build anything. Do the same after every refresh that matters.

### Step 4: Create a Date Table

If your report compares periods, build a Date table. Time intelligence functions need one with every date in the range and no gaps.

**Click-by-Click:**
1. Click **Modeling** tab
2. Click **New Table**
3. Enter this DAX formula:

```dax
DateTable =
ADDCOLUMNS(
    // Full calendar years that cover every sale
    CALENDAR(
        DATE(YEAR(MIN(Sales[Date])), 1, 1),
        DATE(YEAR(MAX(Sales[Date])), 12, 31)
    ),
    "Year", YEAR([Date]),
    "Month Number", MONTH([Date]),
    "Month Name", FORMAT([Date], "MMMM"),
    "Quarter", "Q" & QUARTER([Date]),
    "Day of Week", FORMAT([Date], "dddd"),
    "Year-Month", FORMAT([Date], "YYYY-MM")
)
```

4. Press **Enter**

**Mark as Date Table:**
1. Click on **DateTable** in the Data pane
2. Click **Table Tools** > **Mark as date table**
3. Select the **Date** column
4. Click **OK**

**Sort months correctly:** Click the **Month Name** column, then **Column Tools** > **Sort by column** > **Month Number**. Without this, months sort alphabetically (April, August, December...).

### Step 5: Create Relationships

**Click-by-Click:**
1. Click **Model View** (diagram icon on left)
2. Drag `Date` from **DateTable** to `Date` in **Sales** table
3. A line appears connecting them, with **1** at DateTable and **\*** at Sales - relationship created!

### Step 6: Create Your First Measures

**Click-by-Click:**
1. Click **Report View** (chart icon)
2. Right-click on **Sales** table in the Data pane
3. Click **New measure**
4. Type: `Total Revenue = SUM(Sales[Revenue])`
5. Press **Enter**

Create more measures:
```dax
Total Quantity = SUM(Sales[Quantity])

// Counts each order once, even if an order has several rows
Order Count = DISTINCTCOUNT(Sales[OrderID])

Average Order Value = DIVIDE([Total Revenue], [Order Count])
```

### Step 7: Build Your Visualizations

**Card - Total Revenue:**
1. Click on blank canvas
2. Click **Card** visual in Visualizations pane
3. Drag **Total Revenue** measure to the card
4. Resize and position in top-left corner
5. Repeat with **Order Count** for a second card

**Bar Chart - Sales by Region:**
1. Click on blank canvas area
2. Click **Clustered Bar Chart**
3. Drag **Region** to **Y-axis**
4. Drag **Total Revenue** to **X-axis**
5. Format: Click paint roller icon, expand **Data labels**, turn **On**

**Line Chart - Sales Over Time:**
1. Click on blank canvas area
2. Click **Line Chart**
3. Drag **Date** from **DateTable** to **X-axis**
4. Drag **Total Revenue** to **Y-axis**
5. If the X-axis well shows a **Date Hierarchy**, click its dropdown and select **Date** for a daily view

**Table - Top Products:**
1. Click on blank canvas area
2. Click **Table** visual
3. Drag these to **Values**:
   - Product
   - Total Revenue
   - Total Quantity
4. Click **...** on visual > **Sort descending** > **Total Revenue**

### Step 8: Add a Slicer

**Click-by-Click:**
1. Click on blank canvas area
2. Click **Slicer** visual
3. Drag **Region** field to it
4. Format: Click paint roller > Slicer settings > Options > Style: **Dropdown**

### Step 9: Format Your Report

**Add a Title:**
1. Click **Insert** > **Text box**
2. Type: "Sales Performance Dashboard"
3. Format: Bold, size 24, your brand color

**Apply a Theme:**
1. Click **View** tab
2. Click **Themes** dropdown
3. Choose a theme or **Browse for themes** for custom

**Arrange Your Visuals:**
```
┌─────────────────────────────────────────────────────────┐
│  Sales Performance Dashboard                [Region v]  │
├───────────────┬─────────────────────────────────────────┤
│  Total Revenue │  Sales by Region (Bar Chart)           │
│  $XXX,XXX     │                                         │
├───────────────┼─────────────────────────────────────────┤
│  Order Count  │  Sales Over Time (Line Chart)           │
│  XXX          │                                         │
├───────────────┴─────────────────────────────────────────┤
│  Top Products (Table)                                   │
│  Product | Revenue | Quantity                           │
└─────────────────────────────────────────────────────────┘
```

### Step 10: Save and Publish

1. Press **Ctrl+S** to save as `SalesDashboard.pbix`
2. Click **Home** > **Publish**
3. Sign in with your work or school account
4. Select a workspace. With a free license you can only publish to **My workspace**; other workspaces need Pro or Premium Per User
5. Click **Select**

**Before you publish real data:** the imported data goes to the cloud with the report. Check that your organization allows it, that the workspace members should see it, and that you removed columns nobody needs (tax IDs, bank details, pay rates).

**Congratulations!** You've built your first complete Power BI report!

### What You Learned

- Connecting to Excel data
- Basic Power Query transformations
- Creating a Date table
- Building relationships
- Writing DAX measures
- Creating visualizations
- Adding interactivity with slicers
- Formatting and publishing

---

## Data Connections

Power BI connects to over 100 data sources. Here are the most common ones with step-by-step instructions.

### Connecting to Excel

**Click-by-Click Instructions:**
1. Open Power BI Desktop
2. Click **Home** tab
3. Click **Get Data** → **Excel Workbook**
4. Navigate to your Excel file
5. Click **Open**
6. In Navigator window, check the boxes next to sheets/tables you want
7. Click **Transform Data** (recommended) or **Load**

**Real Example:**
```
Your Excel file: Sales_2024.xlsx
Contains sheets: [✓] January  [✓] February  [✓] March
Click Transform Data to clean the data first
```

**⚠️ Common Mistakes:**
- ❌ Selecting "Load" without reviewing data first
- ❌ Not converting data to Excel Tables before importing
- ❌ Having merged cells in Excel (Power BI hates these!)

**✅ Best Practice:** Always convert your Excel ranges to Tables (Ctrl+T in Excel) before importing.

---

### Connecting to SQL Server

**Click-by-Click Instructions:**
1. Click **Home** → **Get Data** → **SQL Server**
2. Enter Server name: `your-server-name.database.windows.net`
3. Enter Database name: `YourDatabaseName`
4. Choose Data Connectivity mode:
   - **Import** (recommended for most cases)
   - **DirectQuery** (for real-time, large datasets)
5. Click **OK**
6. Enter credentials (Windows/Database/Microsoft Account)
7. Select tables in Navigator
8. Click **Transform Data** or **Load**

**Real Example:**
```
Server: salesdb.database.windows.net
Database: AdventureWorks
Mode: Import
Tables selected: [✓] DimProduct  [✓] DimCustomer  [✓] FactSales
```

**⚠️ Common Mistakes:**
- ❌ Using DirectQuery when Import would be better (slower reports)
- ❌ Not specifying the database name
- ❌ Importing entire tables when you only need specific columns

---

### Connecting to Web/API

**Click-by-Click Instructions:**
1. Click **Home** → **Get Data** → **Web**
2. Choose **Basic** or **Advanced**
3. Enter URL: `https://api.example.com/data`
4. Click **OK**
5. If authentication required, enter credentials
6. Power BI will detect the data format (JSON, HTML tables, etc.)
7. Select data and **Transform Data**

**Real Example - Getting Currency Exchange Rates:**
```
URL: https://api.exchangerate-api.com/v4/latest/USD
Result: JSON data with exchange rates
Transform: Convert the "rates" record to a table to get one row per currency
```

This is a third-party service: check its terms, its rate source, and its limits, and do not book entries from it without checking the rates against the source your accounting policy names.

**⚠️ Never put an API key or password in the URL or in M code.** Anyone who can open the .pbix can read it. Use the credential prompt instead.

---

### Connecting to SharePoint

**Click-by-Click Instructions:**
1. Click **Home** → **Get Data** → **More...**
2. Search for "SharePoint"
3. Choose **SharePoint Online List** or **SharePoint Folder**
4. Enter the SharePoint **site** URL, not a link to a file or folder: `https://yourcompany.sharepoint.com/sites/YourSite`
5. Click **OK**
6. Sign in with Microsoft account
7. Select lists or files
8. Click **Transform Data**

---

### All Data Source Categories

| Category | Examples |
|----------|----------|
| **File** | Excel, CSV, XML, JSON, PDF, Parquet |
| **Database** | SQL Server, Oracle, MySQL, PostgreSQL, Access |
| **Power Platform** | Dataverse, Dataflows |
| **Azure** | Azure SQL, Blob Storage, Data Lake, Synapse |
| **Online Services** | SharePoint, Dynamics 365, Salesforce, Google Analytics |
| **Other** | Web, OData, ODBC, R Script, Python Script |

---

## Power Query - Transform Your Data

Power Query is where the magic happens. It's your data cleaning and transformation engine.

### Opening Power Query Editor

**Click-by-Click:**
1. Click **Home** → **Transform Data**
2. Power Query Editor opens in new window

### The Power Query Interface

```
┌─────────────────────────────────────────────────────────────────────┐
│  File  Home  Transform  Add Column  View  Tools  Help              │
├───────────┬─────────────────────────────────────┬───────────────────┤
│  QUERIES  │         DATA PREVIEW                │  QUERY SETTINGS   │
│           │                                     │                   │
│  • Sales  │  ID | Name    | Sales  | Date      │  Name: Sales      │
│  • Products│  1  | Widget  | 1000   | 1/1/24   │                   │
│  • Customers│ 2  | Gadget  | 1500   | 1/2/24   │  APPLIED STEPS    │
│           │  3  | Tool    | 800    | 1/3/24    │  • Source         │
│           │                                     │  • Navigation     │
│           │                                     │  • Changed Type   │
│           │                                     │  • Removed Cols   │
└───────────┴─────────────────────────────────────┴───────────────────┘
```

### Essential Transformations

#### 1. Remove Columns

**Why:** Get rid of data you don't need (makes report faster)

**Click-by-Click:**
1. Right-click column header
2. Click **Remove**

Or select multiple columns:
1. Ctrl+Click columns to remove
2. Right-click → **Remove Columns**

**M Code Generated:**
```m
= Table.RemoveColumns(PreviousStep, {"Column1", "Column2"})
```

---

#### 2. Change Data Types

**Why:** Ensure numbers are numbers, dates are dates, text is text

**Click-by-Click:**
1. Click the icon in column header (ABC, 123, etc.)
2. Select correct type: **Whole Number**, **Decimal Number**, **Date**, **Text**, etc.

**Data Type Icons:**
| Icon | Type | Example |
|------|------|---------|
| ABC | Text | "Hello World" |
| 123 | Whole Number | 42 |
| 1.2 | Decimal Number | 3.14159 |
| $ | Fixed Decimal Number (use for money; keeps 4 decimal places) | 1,249.99 |
| 📅 | Date | 1/15/2024 |
| 🕐 | Date/Time | 1/15/2024 2:30 PM |
| ✓/✗ | True/False | TRUE |

**⚠️ Common Mistake:** Leaving numbers as text - causes calculation errors!

---

#### 3. Filter Rows

**Why:** Remove unwanted data (blanks, errors, old records)

**Click-by-Click:**
1. Click dropdown arrow in column header
2. Uncheck values to exclude
3. Or use filters: **Number Filters**, **Text Filters**, **Date Filters**

**Real Example - Remove Blank Rows:**
1. Click dropdown on ID column
2. Uncheck **(null)** and, for text columns, **(blank)**
3. Click **OK**

**Real Example - Keep Only 2024 Data:**
1. Click dropdown on Date column
2. Click **Date Filters** → **Custom Filter...**
3. Set: **is after or equal to** 1/1/2024 **And** **is before** 1/1/2025
4. Click **OK**

("After 12/31/2023" alone would also keep 2025 and later.)

**⚠️ Watch the checkbox list:** it is built from a sample of rows, and unchecking or checking values hard-codes them. A new value next month may be kept or dropped without warning. Prefer a rule such as "does not equal" and re-check totals.

---

#### 4. Split Columns

**Why:** Separate combined data (like "FirstName LastName" into two columns)

**Click-by-Click:**
1. Select the column
2. Click **Transform** → **Split Column** → **By Delimiter**
3. Choose delimiter (Space, Comma, Custom)
4. Click **OK**

**Real Example:**
```
Before: "John Smith"
After:  "John" | "Smith"
```

---

#### 5. Merge Columns

**Why:** Combine multiple columns into one

**Click-by-Click:**
1. Ctrl+Click columns to merge
2. Click **Transform** → **Merge Columns**
3. Choose separator (Space, Comma, etc.)
4. Name new column
5. Click **OK**

**Real Example:**
```
Before: "123" | "Main St" | "New York"
After:  "123 Main St New York"   (Space separator; one separator is used throughout)
```

---

#### 6. Replace Values

**Why:** Fix typos, standardize data

**Click-by-Click:**
1. Select column
2. Click **Transform** → **Replace Values**
3. Value to find: `NY`
4. Replace with: `New York`
5. Open **Advanced options** and tick **Match entire cell contents**
6. Click **OK**

**⚠️ Common Mistake:** Without step 5, text columns replace *part* of a value too: `NYC` becomes `New YorkC`.

---

#### 7. Add Custom Column

**Why:** Create new calculated columns

**Click-by-Click:**
1. Click **Add Column** → **Custom Column**
2. Name your column
3. Enter formula (the box already supplies the `=`)
4. Set the new column's data type - custom columns start as "Any"

**Real Examples:**

**Profit Calculation:**
```m
= [Sales] - [Cost]
```

**Full Name:**
```m
= [FirstName] & " " & [LastName]
```

**Sales Category:**
```m
= if [Sales] > 10000 then "High" else if [Sales] > 5000 then "Medium" else "Low"
```

**⚠️ Nulls:** In M, `null` in arithmetic or `&` gives `null`, and `if` fails with an error when the test is `null`. Replace nulls first, or write `([Sales] ?? 0)` if zero is the right meaning.

---

#### 8. Pivot and Unpivot

**Unpivot** - Turn columns into rows (wide to long format)

**Real Example:**
```
BEFORE (Wide):
Product | Jan | Feb | Mar
Widget  | 100 | 150 | 200

AFTER (Long - Unpivoted):
Product | Month | Sales
Widget  | Jan   | 100
Widget  | Feb   | 150
Widget  | Mar   | 200
```

**Click-by-Click to Unpivot:**
1. Select columns to unpivot (Jan, Feb, Mar)
2. Click **Transform** → **Unpivot Columns**

**Tip:** If new months will be added later, select `Product` instead and use **Unpivot Other Columns**, so new columns are picked up.

---

#### 9. Group By

**Why:** Aggregate data (sum, count, average)

**Click-by-Click:**
1. Click **Transform** → **Group By**
2. Group by: Select column(s)
3. New column name: `TotalSales`
4. Operation: **Sum**
5. Column: **Sales**
6. Click **OK**

**Real Example:**
```
Group by: [Region]
New column: TotalSales = Sum of [Sales]
New column: OrderCount = Count Rows (add it with the Advanced option)
```

---

#### 10. Merge Queries (JOIN)

**Why:** Combine data from different tables

**Click-by-Click:**
1. Click **Home** → **Merge Queries**
2. Select matching columns from both tables
3. Choose Join Kind:

| Join Type | What It Returns |
|-----------|-----------------|
| **Left Outer** | All rows from first table + matches from second |
| **Right Outer** | All rows from second table + matches from first |
| **Full Outer** | All rows from both tables |
| **Inner** | Only matching rows |
| **Left Anti** | Rows from first table with NO match |
| **Right Anti** | Rows from second table with NO match |

4. Click **OK**
5. Expand the new column to see merged data

**⚠️ Common Mistake:** If the second table has duplicate keys, matching rows are repeated and your totals are overstated. Remove duplicates from the lookup table first, and compare row count and total before and after the merge.

---

#### 11. Append Queries

**Why:** Stack tables on top of each other (UNION)

**Click-by-Click:**
1. Click **Home** → **Append Queries**
2. Choose **Two tables** or **Three or more tables**
3. Select tables to append
4. Click **OK**

**Real Example:**
```
Table1: January Sales (1000 rows)
Table2: February Sales (1200 rows)
Result: All Sales (2200 rows)
```

Columns are matched by name. If one table says `Amount` and the other `Amt`, you get two half-empty columns.

---

### Power Query M Language Basics

Every step you do creates M code behind the scenes.

**View M Code:**
1. Click **Home** or **View** → **Advanced Editor**

**Basic M Syntax:**
```m
let
    // Step 1: Connect to data
    Source = Excel.Workbook(File.Contents("C:\Data\Sales.xlsx")),
    
    // Step 2: Navigate to sheet
    Sales_Sheet = Source{[Item="Sales",Kind="Sheet"]}[Data],
    
    // Step 3: Promote headers
    #"Promoted Headers" = Table.PromoteHeaders(Sales_Sheet),
    
    // Step 4: Change types
    #"Changed Type" = Table.TransformColumnTypes(#"Promoted Headers",{
        {"Sales", type number},
        {"Date", type date}
    }),
    
    // Step 5: Remove empty rows
    // (Do not use [Sales] > 0 here: it would also drop returns and credit memos)
    #"Filtered Rows" = Table.SelectRows(#"Changed Type", each [Sales] <> null)
in
    #"Filtered Rows"
```

**Useful M Functions:**
| Function | What It Does | Example |
|----------|--------------|---------|
| `Text.Upper` | Convert to uppercase | `Text.Upper("hello")` → "HELLO" |
| `Text.Lower` | Convert to lowercase | `Text.Lower("HELLO")` → "hello" |
| `Text.Trim` | Remove leading and trailing spaces (not doubled spaces inside) | `Text.Trim(" hello ")` → "hello" |
| `Text.Proper` | Capitalize each word | `Text.Proper("jane doe")` → "Jane Doe" |
| `Date.Year` | Extract year | `Date.Year(#date(2024,1,15))` → 2024 |
| `Date.Month` | Extract month | `Date.Month(#date(2024,1,15))` → 1 |
| `Number.Round` | Round number | `Number.Round(3.7)` → 4 |

**⚠️ Rounding money:** `Number.Round` sends exact halves to the nearest **even** number by default, so `Number.Round(2.5)` gives 2, while Excel's ROUND gives 3. For the usual accounting result use `Number.Round([Amount], 2, RoundingMode.AwayFromZero)`. Source: [Number.Round](https://learn.microsoft.com/en-us/powerquery-m/number-round).

---

### Applying Changes

**Click-by-Click:**
1. Click **Home** → **Close & Apply**
2. Wait for data to load
3. You're back in Power BI Desktop!

---

## Query Folding - The Secret to Performance

Query folding is one of the most important concepts for Power BI performance. On large database tables it can cut refresh time dramatically, because far fewer rows leave the source.

### What is Query Folding?

**Query Folding** means your Power Query transformations get converted into native queries (like SQL) and executed on the data source - not in Power BI.

```
WITHOUT Query Folding:
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│ SQL Server  │ →→→ │ 10 Million  │ →→→ │ Power Query │ →→→ Final Data
│ Database    │     │ Rows Sent   │     │ Filters Here│     (Slow!)
└─────────────┘     └─────────────┘     └─────────────┘

WITH Query Folding:
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│ SQL Server  │ →→→ │ 10,000 Rows │ →→→ │ Power Query │ →→→ Final Data
│ Filters Here│     │ Sent        │     │ (Less Work) │     (Fast!)
└─────────────┘     └─────────────┘     └─────────────┘
```

### Why It Matters

| Scenario | Without Folding | With Folding |
|----------|-----------------|--------------|
| Filter 2024 data from 10M rows | Download 10M rows, then filter | Download only 2024 rows |
| Select 5 columns from 50 | Download all 50 columns | Download only 5 columns |
| Aggregate totals by region | Download all rows, aggregate locally | Get pre-aggregated results |

### How to Check if Query Folding Works

**Click-by-Click:**
1. In Power Query Editor, right-click on any step
2. Look for **"View Native Query"**
   - If **enabled** (clickable) = Query is folding
   - If **grayed out** on a source that normally offers it (such as SQL Server) = That step has probably stopped folding
   - Some connectors never offer this option, so its absence alone proves nothing

In Power Query Online (dataflows), use the [folding indicators](https://learn.microsoft.com/en-us/power-query/step-folding-indicators) beside each step. More on checking: [Query folding examples](https://learn.microsoft.com/en-us/power-query/query-folding-examples).

### Steps That Usually Fold

These transformations typically support query folding:

| Transformation | Folds? | Native SQL Equivalent |
|----------------|--------|----------------------|
| Remove columns | Yes | `SELECT col1, col2` |
| Filter rows | Yes | `WHERE condition` |
| Sort | Yes | `ORDER BY` |
| Group by | Yes | `GROUP BY` |
| Merge (Join) | Usually, if both tables come from the same source | `JOIN` |
| Append | Usually, if both tables come from the same source | `UNION ALL` |
| Change type | Often, depends on the types | `CAST()` |
| Simple custom or merged columns | Often | `[Qty] * [Price]`, `CONCAT` |
| Pivot/Unpivot | Often, depends on the connector | `PIVOT`, `UNPIVOT` |
| Rename columns | Yes | `AS alias` |
| Top N rows | Yes | `TOP N` |

### Steps That Break Folding

Folding depends on the connector and the order of steps, so always check your own query. These commonly BREAK folding:

| Transformation | Why It Breaks |
|----------------|---------------|
| Add Index column | Power Query numbers the rows itself |
| Merge or append across different sources | No single source can run the whole query |
| Custom columns (complex) | Some M functions have no source equivalent |
| Replace errors | Handled in Power Query |
| Steps after a hand-written SQL statement | Not folded unless folding is [explicitly enabled](https://learn.microsoft.com/en-us/power-query/native-query-folding) |
| Import from Excel/CSV | Not a database - no query to fold to |

### Best Practices for Query Folding

**Do transformations in this order:**

```
1. FIRST - Operations that fold (filter, remove columns, change types)
2. LAST - Operations that don't fold (add index, custom columns)
```

**Real Example - Good Order:**
```
Step 1: Source (SQL Server)                    → Folds
Step 2: Navigation (select table)              → Folds
Step 3: Filtered Rows (Year = 2024)            → Folds
Step 4: Removed Columns (keep only needed)     → Folds
Step 5: Changed Type (set data types)          → Folds
Step 6: Added Index Column                     → BREAKS folding
Step 7: Custom Column (complex calculation)    → No folding
```

**Real Example - Bad Order (Don't do this!):**
```
Step 1: Source (SQL Server)
Step 2: Added Index Column                     → BREAKS folding immediately!
Step 3: Filtered Rows (Year = 2024)            → No folding (too late!)
Step 4: Everything else processes locally     → Slow!
```

### Native Query Example

When folding works, right-click > View Native Query shows:

```sql
SELECT [ProductID], [ProductName], [Category], [Sales]
FROM [dbo].[Products]
WHERE [Category] = 'Electronics'
  AND [Year] = 2024
ORDER BY [Sales] DESC
```

This entire query runs on SQL Server - Power BI only receives the filtered results!

### When You Can't Fold

For flat files (Excel, CSV) and ordinary web pages - query folding isn't possible. (OData feeds can fold.) In these cases:
- Filter data at the source if possible
- Load only necessary columns
- Consider moving data to a database for large datasets

---

## Data Modeling

Data modeling is how you structure your data for optimal performance and analysis.

### Star Schema - The Gold Standard

```
                    ┌─────────────┐
                    │ DimDate     │
                    │ DateKey     │
                    │ Year        │
                    │ Month       │
                    │ Day         │
                    └──────┬──────┘
                           │
     ┌─────────────┐       │       ┌─────────────┐
     │ DimProduct  │       │       │ DimCustomer │
     │ ProductKey  │       │       │ CustomerKey │
     │ ProductName │       │       │ CustomerName│
     │ Category    │       │       │ Region      │
     └──────┬──────┘       │       └──────┬──────┘
            │              │              │
            │    ┌─────────┴─────────┐    │
            └────┤   FactSales       ├────┘
                 │ SalesKey          │
                 │ DateKey (FK)      │
                 │ ProductKey (FK)   │
                 │ CustomerKey (FK)  │
                 │ Quantity          │
                 │ Amount            │
                 └───────────────────┘
```

### Key Concepts

| Term | Plain English | Example |
|------|--------------|---------|
| **Fact Table** | Contains measurements/numbers you analyze | Sales amounts, quantities, counts |
| **Dimension Table** | Contains descriptive attributes | Product names, customer info, dates |
| **Primary Key** | Unique identifier in a table | CustomerID (each customer has unique ID) |
| **Foreign Key** | Links to another table's primary key | CustomerID in Sales table |
| **Cardinality** | How records relate between tables | One-to-Many, Many-to-One |

### Building Your Model

**Click-by-Click:**
1. Click **Model View** (icon on left side)
2. Drag tables to arrange them
3. Drag field from one table to matching field in another to create relationship
4. Or double-click relationship line to edit

### Table Properties

**Hide Tables/Columns from Report View:**
1. In Model view, right-click table or column
2. Click **Hide in report view**

**Why hide?** Cleaner field list, hide keys and technical columns users don't need

**⚠️ Hiding is not security.** Hidden columns are still in the model, and people with build access or the file can query them. Remove sensitive columns, or use [row-level](#row-level-security-rls) or object-level security.

---

## Relationships

Relationships connect your tables so data flows correctly in your reports.

### Creating Relationships

**Method 1: Drag and Drop**
1. Go to **Model View**
2. Drag a field from one table to matching field in another

**Method 2: Manage Relationships**
1. Click **Modeling** → **Manage relationships**
2. Click **New**
3. Select tables and matching columns
4. Configure settings
5. Click **OK**

### Relationship Properties

**Cardinality:**
| Type | Meaning | Example |
|------|---------|---------|
| **One-to-Many (1:*)** | One record matches many | 1 Customer → Many Orders |
| **Many-to-One (*:1)** | Many records match one | Many Orders → 1 Customer |
| **One-to-One (1:1)** | One record matches one | 1 Employee → 1 Badge |
| **Many-to-Many (*:*)** | Many match many (avoid if possible!) | Students ↔ Classes |

**Cross-Filter Direction:**
| Setting | How Filters Flow |
|---------|------------------|
| **Single** | Filter flows one direction only, normally from the dimension (1) to the fact (*) |
| **Both** | Filter flows both directions (use carefully!) |

**⚠️ Common Mistakes:**
- ❌ Creating Many-to-Many relationships unnecessarily
- ❌ Using bi-directional filters everywhere (causes ambiguity)
- ❌ Not having a proper Date table

---

### Creating a Date Table

Every good Power BI model needs a Date table for time intelligence.

**Click-by-Click to Create Date Table:**
1. Click **Modeling** tab
2. Click **New Table**
3. Enter this DAX formula:

```dax
DateTable = 
ADDCOLUMNS(
    // Change the years so they cover ALL dates in your data
    CALENDAR(DATE(2020,1,1), DATE(2030,12,31)),
    "Year", YEAR([Date]),
    "Month", MONTH([Date]),
    "MonthName", FORMAT([Date], "MMMM"),
    "Quarter", "Q" & QUARTER([Date]),
    "WeekDay", WEEKDAY([Date]),
    "DayName", FORMAT([Date], "dddd"),
    "YearMonth", FORMAT([Date], "YYYY-MM")
)
```

4. Press Enter

**Mark as Date Table:**
1. Click on DateTable in the Data pane
2. Click **Table Tools** → **Mark as date table**
3. Select the Date column
4. Click **OK**

Then select **MonthName** and set **Column Tools** → **Sort by column** → **Month**. Transactions dated outside the table land in a (Blank) period and drop out of time intelligence, so check for them.

---

## DAX - From Basics to Advanced

DAX (Data Analysis Expressions) is the formula language of Power BI. It's what makes your reports dynamic and powerful.

### DAX Basics

#### Syntax Rules
- Column references: `TableName[ColumnName]` (always include the table name, so readers can tell columns from measures)
- Measure references: `[MeasureName]`
- Text values: `"text in quotes"`
- Numbers: Just type them `100`, `3.14`
- Dates: `DATE(2024, 1, 15)` or `dt"2024-01-15"` (avoid text such as `"1/2/2024"`: it can be read as January 2 or February 1 depending on locale)

#### Creating Your First Measure

**Click-by-Click:**
1. Click on a table in the Data pane
2. Click **Home** → **New Measure**
3. Type your formula in the formula bar
4. Press Enter

---

### Essential DAX Functions

#### Aggregation Functions

```dax
// SUM - Add up all values
Total Sales = SUM(Sales[Amount])

// AVERAGE - Calculate average
Avg Sales = AVERAGE(Sales[Amount])

// COUNT - Count rows with values
Transaction Count = COUNT(Sales[TransactionID])

// COUNTROWS - Count all rows in a table
Total Orders = COUNTROWS(Sales)

// DISTINCTCOUNT - Count unique values
Unique Customers = DISTINCTCOUNT(Sales[CustomerID])

// MIN and MAX
Lowest Sale = MIN(Sales[Amount])
Highest Sale = MAX(Sales[Amount])
```

---

#### CALCULATE - The Most Important Function

`CALCULATE` changes the filter context. It's the foundation of advanced DAX.

**Syntax:**
```dax
CALCULATE(expression, filter1, filter2, ...)
```

A simple filter such as `Products[Category] = "Electronics"` **replaces** any filter already on that column. To combine with the existing filter instead, wrap it: `KEEPFILTERS(Products[Category] = "Electronics")`.

**Real Examples:**

```dax
// Sales for a specific year
Sales 2024 = CALCULATE(SUM(Sales[Amount]), YEAR(Sales[Date]) = 2024)

// Sales for a specific category
Electronics Sales = CALCULATE(
    SUM(Sales[Amount]), 
    Products[Category] = "Electronics"
)

// Sales excluding a region
Sales Excl West = CALCULATE(
    SUM(Sales[Amount]), 
    NOT(Customers[Region] = "West")
)

// Remove all filters on a column
All Product Sales = CALCULATE(
    SUM(Sales[Amount]), 
    ALL(Products[Category])
)
```

---

#### Filter Functions

```dax
// FILTER - Returns a filtered table
High Value Sales = CALCULATE(
    SUM(Sales[Amount]),
    FILTER(Sales, Sales[Amount] > 1000)
)

// ALL - Removes filters
Total All Sales = CALCULATE(SUM(Sales[Amount]), ALL(Sales))

// ALLEXCEPT - Removes all filters except specified
Sales by Category Only = CALCULATE(
    SUM(Sales[Amount]),
    ALLEXCEPT(Sales, Products[Category])
)

// REMOVEFILTERS - Clearer name for ALL when used inside CALCULATE
// Empty brackets remove every filter in the model, including dates
Total Sales No Filter = CALCULATE(
    SUM(Sales[Amount]),
    REMOVEFILTERS()
)
```

---

#### Time Intelligence Functions

**Requires a proper Date table marked as date table!**

```dax
// Year-to-Date
YTD Sales = TOTALYTD(SUM(Sales[Amount]), DateTable[Date])

// Month-to-Date
MTD Sales = TOTALMTD(SUM(Sales[Amount]), DateTable[Date])

// Quarter-to-Date
QTD Sales = TOTALQTD(SUM(Sales[Amount]), DateTable[Date])

// Previous Year
PY Sales = CALCULATE(
    SUM(Sales[Amount]), 
    SAMEPERIODLASTYEAR(DateTable[Date])
)

// Year-over-Year Growth
YoY Growth = 
VAR CurrentYear = SUM(Sales[Amount])
VAR PreviousYear = CALCULATE(SUM(Sales[Amount]), SAMEPERIODLASTYEAR(DateTable[Date]))
RETURN
DIVIDE(CurrentYear - PreviousYear, PreviousYear)
// Format this measure as Percentage (Measure tools). Do not multiply by 100.
// No prior year = blank, not a misleading 0%.
// If the prior year can be negative (net income), the % is not meaningful.
// Partway through a year, a Year slicer compares months to date with the
// FULL prior year. Select only closed months.

// Previous Month
PM Sales = CALCULATE(
    SUM(Sales[Amount]),
    PREVIOUSMONTH(DateTable[Date])
)

// Rolling 12 Months
Rolling 12M Sales = CALCULATE(
    SUM(Sales[Amount]),
    DATESINPERIOD(DateTable[Date], MAX(DateTable[Date]), -12, MONTH)
)

// Moving Average of the last 3 monthly totals
// (iterate months, not dates - iterating dates averages DAILY sales)
3M Moving Avg = CALCULATE(
    AVERAGEX(
        VALUES(DateTable[YearMonth]),
        CALCULATE(SUM(Sales[Amount]))
    ),
    DATESINPERIOD(DateTable[Date], MAX(DateTable[Date]), -3, MONTH)
)
// Months with no sales are skipped, not counted as zero
```

---

#### Logical Functions

```dax
// IF - Simple condition
Sales Status = IF([Total Sales] > 10000, "High", "Low")

// Nested IF
Sales Category = 
IF([Total Sales] > 100000, "Excellent",
    IF([Total Sales] > 50000, "Good",
        IF([Total Sales] > 10000, "Average", "Poor")
    )
)

// SWITCH - Same result, cleaner than nested IFs (use one or the other)
Sales Category = SWITCH(TRUE(),
    [Total Sales] > 100000, "Excellent",
    [Total Sales] > 50000, "Good",
    [Total Sales] > 10000, "Average",
    "Poor"
)

// AND across tables - separate filters are combined with AND
// (one true/false filter cannot mix columns from two tables)
Complex Filter = CALCULATE(
    SUM(Sales[Amount]),
    Products[Category] = "Electronics",
    Customers[Region] = "East"
)

// OR on one column
East or West = CALCULATE(
    SUM(Sales[Amount]),
    Customers[Region] IN { "East", "West" }
)

// DIVIDE - Safe division; returns blank (not an error) when dividing by zero
Safe Division = DIVIDE([Numerator], [Denominator])

// Third argument = what to show instead of blank. Use 0 only if 0 is true
Safe Division Zero = DIVIDE([Numerator], [Denominator], 0)

// ISBLANK - Check for blanks
Has Value = IF(ISBLANK([Total Sales]), "No Data", "Has Data")
```

---

#### Text Functions

These are **calculated columns** (they read the current row). They will not work as measures as written.

```dax
// CONCATENATE / & operator
Full Name = Customers[FirstName] & " " & Customers[LastName]

// LEFT, RIGHT, MID
First 3 Chars = LEFT(Products[ProductCode], 3)
Last 4 Chars = RIGHT(Products[ProductCode], 4)
Middle Chars = MID(Products[ProductCode], 2, 4)

// LEN - Length of text
Code Length = LEN(Products[ProductCode])

// UPPER, LOWER (DAX has no PROPER; use Text.Proper in Power Query)
Upper Name = UPPER(Customers[CustomerName])
Lower Name = LOWER(Customers[CustomerName])

// TRIM - Remove extra spaces
Clean Name = TRIM(Customers[CustomerName])

// SUBSTITUTE - Replace text
Clean Phone = SUBSTITUTE(Customers[Phone], "-", "")

// FORMAT - Format dates/numbers as TEXT (the result cannot be summed)
Month Name = FORMAT(DateTable[Date], "MMMM")
Year = FORMAT(DateTable[Date], "YYYY")
```

---

#### Table Functions

```dax
// SUMMARIZE to group, ADDCOLUMNS to aggregate
// (avoid adding the totals inside SUMMARIZE itself)
SalesSummary = ADDCOLUMNS(
    SUMMARIZE(Sales, Products[Category]),
    "Total", CALCULATE(SUM(Sales[Amount])),
    "Count", CALCULATE(COUNTROWS(Sales))
)

// ADDCOLUMNS - Add columns to a table
EnhancedProducts = ADDCOLUMNS(
    Products,
    "Total Sales", CALCULATE(SUM(Sales[Amount]))
)

// DISTINCT - Get unique values
UniqueCategories = DISTINCT(Products[Category])

// VALUES - Like DISTINCT, but also includes the blank row Power BI adds
// when a fact row has no match in this dimension
AllCategories = VALUES(Products[Category])

// TOPN - Top N rows (ties can return more than N)
Top5Products = TOPN(5, Products, [Total Sales], DESC)
```

---

### Advanced DAX Patterns

#### Running Total

This runs from the first date in the data (like a balance), ignoring any year slicer's start date. For a total that restarts each year, use `TOTALYTD`.

```dax
Running Total = 
CALCULATE(
    SUM(Sales[Amount]),
    FILTER(
        ALL(DateTable),
        DateTable[Date] <= MAX(DateTable[Date])
    )
)
```

#### Rank

```dax
Product Rank = 
RANKX(
    ALL(Products[ProductName]),
    [Total Sales],
    ,
    DESC,
    Dense
)
```

#### Percentage of Total

```dax
// Share of everything the user has selected (respects slicers)
% of Selected Total = 
DIVIDE(
    SUM(Sales[Amount]),
    CALCULATE(SUM(Sales[Amount]), ALLSELECTED())
)

// Share of ALL sales ever - ignores every slicer, including the year
% of All Sales = 
DIVIDE(
    SUM(Sales[Amount]),
    CALCULATE(SUM(Sales[Amount]), ALL(Sales))
)

% of Category = 
DIVIDE(
    SUM(Sales[Amount]),
    CALCULATE(
        SUM(Sales[Amount]),
        REMOVEFILTERS(Products),      // drop the product filter...
        VALUES(Products[Category])    // ...but keep its category
    )
)
// Date and region filters still apply to both numbers.
// ALLEXCEPT(Sales, Products[Category]) would drop the date filter from
// the bottom number only and understate the percentage.
```

#### Parent-Child Hierarchy

```dax
// Both are calculated columns on the Employee table
// PATH function for hierarchies
Employee Path = PATH(Employee[EmployeeID], Employee[ManagerID])

// Get level in hierarchy
Hierarchy Level = PATHLENGTH(Employee[Employee Path])
```

#### Dynamic Measure Selection

```dax
// Create a "Measure" table with options
Selected Measure = 
SWITCH(
    SELECTEDVALUE(MeasureSelector[Measure]),
    "Sales", [Total Sales],
    "Quantity", [Total Quantity],
    "Profit", [Total Profit],
    [Total Sales]  // Default
)
```

**More patterns:** [Accounting and Finance Patterns](docs/accounting-finance-patterns.md) has a trial balance, a P&L with subtotals, and a WIP schedule, with sample data and expected results. [Newer DAX Features](docs/newer-dax-features.md) covers visual calculations and user-defined functions.

---

### Variables in DAX

Variables make DAX more readable and efficient.

```dax
Profit Margin % = 
VAR TotalSales = SUM(Sales[Amount])
VAR TotalCost = SUM(Sales[Cost])
VAR Profit = TotalSales - TotalCost
RETURN
DIVIDE(Profit, TotalSales)
```

**Benefits:**
- ✅ Code is easier to read
- ✅ Calculate value once, use multiple times (better performance)
- ✅ Easier debugging

---

## Measures vs Calculated Columns

This is one of the most important concepts in Power BI!

### Comparison Table

| Aspect | Measure | Calculated Column |
|--------|---------|-------------------|
| **When calculated** | At query time (when visual renders) | At refresh time (loaded into memory) |
| **Storage** | Not stored in model | Stored in model (uses memory) |
| **Aggregation** | Responds to filter context | Fixed value per row |
| **Use in slicers** | ❌ No | ✅ Yes |
| **Use in relationships** | ❌ No | ✅ Yes |
| **Performance** | No model size cost; calculated when the visual loads | Uses more memory |
| **Created with** | DAX | DAX (a Power Query custom column is often the better choice) |

### When to Use Each

**Use CALCULATED COLUMN when:**
- ✅ You need to slicer/filter by the value
- ✅ You need to use it in a relationship
- ✅ Value doesn't change with filter context
- ✅ You're categorizing data (High/Medium/Low)

**Use MEASURE when:**
- ✅ You're doing aggregations (SUM, AVG, COUNT)
- ✅ Value should change based on filters
- ✅ You want to optimize model size
- ✅ You need time intelligence

### Real Examples

**Calculated Column Example:**
```dax
// Add to Products table
Price Category = 
IF(Products[UnitPrice] > 100, "Premium",
    IF(Products[UnitPrice] > 50, "Standard", "Budget")
)
```
→ Creates one value per product, can be used in slicer

**Measure Example:**
```dax
Total Sales = SUM(Sales[Amount])
```
→ Changes based on what's filtered in report

**⚠️ Common Mistake:**
```dax
// DON'T do this as a calculated column!
Sales Total = SUM(Sales[Amount])  // Repeats the grand total on every row!
```

---

## Visualizations

### Available Chart Types

| Category | Charts | Best For |
|----------|--------|----------|
| **Comparison** | Bar, Column, Clustered | Comparing values across categories |
| **Trend** | Line, Area | Showing change over time |
| **Part-to-Whole** | Pie, Donut, Treemap | Showing proportions |
| **Distribution** | Column chart on binned values; Histogram and Box Plot are add-in visuals from AppSource | Showing data spread |
| **Relationship** | Scatter, Bubble | Showing correlations |
| **Geographic** | Azure Maps, Shape Map | Location-based data |
| **KPI** | Card, KPI | Single metrics |
| **Tables** | Table, Matrix | Detailed data views |
| **Other** | Gauge, Waterfall, Funnel | Specific use cases |

---

### Creating Visualizations

**Click-by-Click:**
1. Click on blank area of canvas
2. Select chart type from Visualizations pane
3. Drag fields to appropriate wells:
   - **Axis** / **X-Axis**: Categories/Dates
   - **Values** / **Y-Axis**: Numbers to show
   - **Legend**: Grouping/color coding
   - **Tooltips**: Additional info on hover
   - **Filters**: Visual-level filters

### Bar/Column Chart

**Best for:** Comparing values across categories

**Click-by-Click:**
1. Click **Clustered Bar Chart** icon
2. Drag `Category` to **Y-axis**
3. Drag `Sales` to **X-axis**

**Pro Tips:**
- Use bar (horizontal) when you have many categories
- Use column (vertical) for fewer categories
- Sort by value for easier reading

---

### Line Chart

**Best for:** Trends over time

**Click-by-Click:**
1. Click **Line Chart** icon
2. Drag `Date` to **X-axis**
3. Drag `Sales` to **Y-axis**
4. Optional: Drag `Category` to **Legend**

**Pro Tips:**
- Always use a continuous date axis
- Add markers for specific data points
- Use forecast feature for predictions

---

### Pie/Donut Chart

**Best for:** Part-to-whole comparisons (5 or fewer categories)

**Click-by-Click:**
1. Click **Pie Chart** or **Donut Chart** icon
2. Drag `Category` to **Legend**
3. Drag `Sales` to **Values**

**⚠️ Warning:** Don't use pie charts with more than 5 slices - use bar chart instead!

---

### Table and Matrix

**Table - Click-by-Click:**
1. Click **Table** icon
2. Drag fields to **Values** (each becomes a column)

**Matrix - Click-by-Click:**
1. Click **Matrix** icon
2. Drag fields to **Rows** (row headers)
3. Drag fields to **Columns** (column headers)
4. Drag measures to **Values**

**Real Example Matrix:**
```
Rows: Products[Category]
Columns: DateTable[Year]
Values: [Total Sales]

Result:
Category    | 2022    | 2023    | 2024
Electronics | $50,000 | $60,000 | $75,000
Clothing    | $30,000 | $35,000 | $40,000
```

---

### Card and Multi-Row Card

Since November 2025 one [Card visual](https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-card) does both jobs. The old Card and Multi-row Card are hidden from the pane, but existing ones keep working.

**One big number**
1. Click **Card** icon
2. Drag one measure to the values well

**Several metrics**
1. Drag more measures to the same Card

---

### Maps

**⚠️ Use Azure Maps for new reports.** Microsoft says the Bing-based **Map** and **Filled map** visuals are [scheduled for deprecation](https://learn.microsoft.com/en-us/azure/azure-maps/power-bi-visual-conversion). No date was published as of December 2026, and existing ones still work. Convert them with **Upgrade maps**. Azure Maps is not a substitute for viewers in China, Korea, or government clouds, and your admin must allow it.

**Azure Maps - Click-by-Click:**
1. Click **Azure Maps** icon
2. Drag location field to **Location** (City, State, Country, or Lat/Long)
3. Drag measure to **Size** (bubble size)
4. Optional: Drag category to **Legend** (colors)

**Colored regions (older Filled Map visual):**
1. Click **Filled Map** icon
2. Drag geographic field to **Location**
3. Color by value in the Format pane: **Fill colors** → **fx** (conditional formatting)

**⚠️ Common Mistakes:**
- Ambiguous places. Set each column's **Data category** (City, State, Country) and combine values where needed ("Springfield, Illinois"), or use latitude and longitude
- Privacy. Map visuals send location values to an online mapping service. Do not map client or employee home addresses without approval

---

### Formatting Visualizations

**Click-by-Click:**
1. Select visualization
2. Click **Format** icon (paint roller) in Visualizations pane
3. Expand sections to customize:

**Key Formatting Options:**

| Section | What You Can Change |
|---------|---------------------|
| **General** | Size, position, alt text |
| **Title** | Text, font, color, alignment |
| **Legend** | Position, font, colors |
| **Data labels** | Show values on chart |
| **Colors** | Change colors of bars/lines |
| **X-axis / Y-axis** | Labels, gridlines, range |
| **Data colors** | Conditional formatting |
| **Background** | Visual background color |
| **Border** | Add border around visual |

---

### Conditional Formatting

**Add Color Scales to Tables:**
1. Select table/matrix visual
2. Click dropdown on a measure
3. Click **Conditional formatting**
4. Choose: **Background color**, **Font color**, **Data bars**, or **Icons**

**Real Example - Color Scale:**
1. Click dropdown on `Sales` measure
2. **Conditional formatting** → **Background color**
3. Format style: **Gradient**
4. Minimum: Light Green, Maximum: Dark Green
5. Click **OK**

---

## Report Design and UX Principles

Creating effective reports is about more than just adding visuals. Good design helps users find insights quickly.

### The Dashboard Design Framework

**The 5-Second Rule:**
Users should understand the main message within 5 seconds of viewing your report.

```
┌─────────────────────────────────────────────────────────────────┐
│  TITLE/CONTEXT - What is this report about?                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐                         │
│  │ KPI 1   │  │ KPI 2   │  │ KPI 3   │  <-- KEY METRICS TOP    │
│  │ $1.2M   │  │ +15%    │  │ 847     │                         │
│  └─────────┘  └─────────┘  └─────────┘                         │
│                                                                 │
│  ┌────────────────────────────────────────┐  ┌─────────────┐   │
│  │                                         │  │  FILTERS    │   │
│  │         PRIMARY VISUALIZATION           │  │  [Region v] │   │
│  │         (Trend, Comparison)             │  │  [Year   v] │   │
│  │                                         │  │             │   │
│  └────────────────────────────────────────┘  └─────────────┘   │
│                                                                 │
│  ┌───────────────────┐  ┌───────────────────┐                  │
│  │ SUPPORTING DETAIL │  │ SUPPORTING DETAIL │                  │
│  │ (Table, breakdown)│  │ (Secondary chart) │                  │
│  └───────────────────┘  └───────────────────┘                  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Color Theory for Dashboards

**Recommended Color Approach:**

| Purpose | Color Choice |
|---------|-------------|
| Primary brand color | Use for main metrics/headers |
| Positive values | Green or blue |
| Negative values | Red or orange |
| Neutral values | Gray |
| Highlight/Alert | Bright accent color |

**Color Best Practices:**

- Limit to 3-5 colors per report
- Use color consistently (green always = good)
- Avoid pure red/green together (colorblind users)
- Use saturation/brightness for hierarchy
- Test your report in grayscale

**Accessible Color Combinations:**
```
Good: Blue (#2196F3) + Orange (#FF9800)
Good: Purple (#9C27B0) + Yellow (#FFEB3B)
Good: Teal (#009688) + Coral (#FF5722)

Avoid: Red (#F44336) + Green (#4CAF50) without other cues
```

### Typography and Readability

**Font Size Guidelines:**

| Element | Recommended Size |
|---------|-----------------|
| Report title | 24-32 pt |
| Section headers | 16-20 pt |
| Visual titles | 12-14 pt |
| Data labels | 8-10 pt |
| Axis labels | 8-10 pt |

**Text Hierarchy:**
1. **Bold** for emphasis and headers
2. *Regular* for body text
3. <span style="color:gray">Gray</span> for secondary information

### Layout Principles

**The Z-Pattern:**
Users scan in a Z-pattern (top-left → top-right → bottom-left → bottom-right).
Place most important content where eyes naturally go first.

**Visual Weight:**
- Larger elements draw attention first
- Darker colors appear heavier
- Place heavy elements at top or center

**White Space:**
- Don't fill every pixel
- Margins between visuals improve readability
- Group related visuals together
- Use consistent spacing

### Mobile-Friendly Design

Reports may be viewed on phones. Consider:

**Mobile Layout Best Practices:**

1. **Set Up the Mobile Layout:**
   - View > Mobile layout
   - Rearrange visuals for vertical scroll

2. **Mobile Design Tips:**
   - Use fewer visuals (4-6 per page)
   - Make touch targets large enough
   - Avoid horizontal scrolling
   - Test on actual devices

3. **Priority Content First:**
   - KPIs at top
   - Primary chart next
   - Supporting detail below

### Storytelling with Data

**Narrative Structure:**

1. **Context:** What are we looking at?
2. **Insight:** What's important or changed?
3. **Action:** What should we do about it?

**Techniques:**

| Technique | How to Apply |
|-----------|-------------|
| Annotations | Add text boxes explaining key points |
| Highlighting | Use conditional formatting for outliers |
| Comparison | Show vs. target, vs. last year |
| Progress | Show completion toward goals |

### Accessibility Guidelines

Make reports usable for everyone:

**Requirements:**

- [ ] Sufficient color contrast (4.5:1 ratio minimum)
- [ ] Don't rely on color alone (add shapes/labels)
- [ ] Add alt-text to visuals (Format > General > Alt text)
- [ ] Logical tab order for keyboard navigation
- [ ] Descriptive titles and labels

**Adding Alt Text:**
1. Select visual
2. Format pane > General > Alt text
3. Describe what the visual shows:
   - "Bar chart showing sales by region. East leads with $450K."

### Visual Selection Guide

Choose the right visual for your data:

| Question Type | Best Visual |
|---------------|-------------|
| How much? | Card, Gauge, KPI |
| How does it compare? | Bar chart, Column chart |
| What's the trend? | Line chart, Area chart |
| What's the composition? | Pie (5 items), Treemap (many items) |
| What's the relationship? | Scatter plot |
| Where? | Map |
| What's the detail? | Table, Matrix |
| What is associated with this? | Key Influencers |
| Which parts make up this number? | Decomposition Tree |
| How did we get from A to B? | Waterfall |

### Common Design Mistakes

**Avoid These:**

| Mistake | Why It's Bad | Solution |
|---------|-------------|----------|
| Too many visuals | Overwhelming, slow | Aim for 8-10 or fewer per page |
| Rainbow colors | Distracting, meaningless | Use purposeful colors |
| 3D charts | Hard to read accurately | Use 2D versions |
| Pie charts with many slices | Can't compare small values | Use bar chart instead |
| No titles/labels | Users don't understand | Always add context |
| Inconsistent formatting | Looks unprofessional | Create a style guide |
| Cluttered layout | Hard to focus | Use white space |

---

## Slicers and Filters

### Slicers

Slicers are visual filters that users can interact with.

**Creating a Slicer:**
1. Click **Slicer** icon in Visualizations pane
2. Drag a field to **Field** well

**Slicer Types:**

| Style | Best For | Setting |
|-------|----------|---------|
| **List** | Few options | Format → Slicer settings → Options → Style: Vertical list |
| **Dropdown** | Many options | Format → Slicer settings → Options → Style: Dropdown |
| **Between** | Date/Number ranges | (Automatic for numeric) |
| **Tile** | Visual buttons | Format → Slicer settings → Options → Style: Tile |

**Pro Tips:**
- Use **Sync slicers** to apply same slicer across pages
- Add **Select All** option: Format → Slicer settings → Selection → Show "Select all"
- Enable **Single select** or **Multi-select**

---

### Filter Types

| Filter Level | What It Affects | Where to Set |
|--------------|-----------------|--------------|
| **Visual filter** | One visualization | Filters pane → Filters on this visual |
| **Page filter** | All visuals on one page | Filters pane → Filters on this page |
| **Report filter** | All pages in report | Filters pane → Filters on all pages |
| **Drillthrough filter** | Target page | Drillthrough page setup |

**Click-by-Click to Add Filter:**
1. Click on Filters pane (right side)
2. Drag field to appropriate filter area
3. Configure filter type:
   - **Basic filtering**: Check/uncheck values
   - **Advanced filtering**: Contains, Starts with, etc.
   - **Top N**: Top/Bottom N values
   - **Relative date**: Last X days/months/years

---

### Interactions Between Visuals

By default, clicking one visual filters or highlights the others, depending on the visual type. You can customize this.

**Click-by-Click:**
1. Select a visualization
2. Click **Format** tab (in ribbon)
3. Click **Edit interactions**
4. For each other visual, choose:
   - **Filter** (funnel icon) - Recalculates to the selection only
   - **Highlight** (chart icon) - Dims the unselected part; not offered by every visual
   - **None** (circle with line)
5. Click **Edit interactions** again to exit

---

## Bookmarks

Bookmarks save the current state of a report page - including filters, slicer selections, and visual visibility.

### Creating Bookmarks

**Click-by-Click:**
1. Set up your page exactly how you want it
   - Apply filters/slicers
   - Hide/show visuals as needed
2. Click **View** tab
3. Click **Bookmarks** (checkmark it on)
4. In Bookmarks pane, click **Add**
5. Rename the bookmark (double-click)

### Bookmark Options

Right-click a bookmark to set:
- **Data**: Include current filters/slicers
- **Display**: Include visual show/hide states
- **Current page**: Jump to the page where the bookmark was made
- **All visuals**: Apply the bookmark to every visual on the page
- **Selected visuals**: Apply it only to the visuals selected when you created or updated it

Source: [Create report bookmarks](https://learn.microsoft.com/en-us/power-bi/create-reports/desktop-bookmarks).

### Using Bookmarks for Navigation

**Create a navigation button:**
1. Click **Insert** → **Buttons** → **Navigator** → **Bookmark navigator**
2. Or use **Insert** → **Buttons** → **Blank**
3. Select button, Format pane → **Action** → **On**
4. Type: **Bookmark**
5. Bookmark: Select your bookmark

**Real Example - Toggle between views:**
1. Create "Sales View" bookmark (show sales chart)
2. Create "Profit View" bookmark (show profit chart)
3. Add two buttons
4. Link each button to respective bookmark
5. Turn off **Data** on both bookmarks, or switching views will also reset the user's slicers
6. Users click buttons to switch views!

---

## Drill-Throughs

Drill-through lets users right-click on a data point and navigate to a detailed page.

### Creating a Drill-Through Page

**Click-by-Click:**
1. Create a new page for details
2. Name it (e.g., "Product Details")
3. With no visual selected, find the **Drill through** well in the Visualizations pane
4. Drag the field to drill through by (e.g., `ProductName`)
5. Build your detail visuals on this page

**Using Drill-Through:**
1. Go back to main report page
2. Right-click on any data point with that field
3. Click **Drill through** → **Product Details**
4. Page shows filtered to that specific product!

**Add a Back Button:**
1. On drill-through page, note the auto-created back button
2. Or: **Insert** → **Buttons** → **Back**

---

### Drill-Down vs Drill-Through

| Feature | Drill-Down | Drill-Through |
|---------|------------|---------------|
| **What** | Explore hierarchy levels | Navigate to detail page |
| **How** | Click the arrow icons on the visual (or +/- in a matrix) | Right-click → Drill through |
| **Example** | Year → Quarter → Month | Click product → See product details page |

---

### Creating Hierarchies for Drill-Down

**Click-by-Click:**
1. In the Data pane, right-click a field (e.g., Year)
2. Click **Create hierarchy**
3. Right-click the other fields (Quarter, Month, Day) and click **Add to hierarchy**, in order
4. Use hierarchy in visual
5. Use drill icons on visual to navigate levels

**Drill Icons on Visuals:**
- Single down arrow: **Drill mode** - Turn on, then click a data point to open just that item
- Up arrow: **Drill up** - Go one level higher
- Double down arrow: **Go to the next level** - Replace this level with the next one for all points
- Forked arrow: **Expand all down one level** - Show the next level under the current one

---

## AI Visuals and Smart Features

Power BI includes visuals that look for patterns in your data. Treat what they find as leads to check, not conclusions: they show association, not cause, and generated text can be wrong or miss context.

### Q&A Visual - Ask Questions in Plain English

**⚠️ Do not build new reports on Q&A.** Microsoft is retiring it in **February 2027** (the date was originally December 2026). That covers the Q&A visual, the dashboard question box, Q&A setup, and synonyms. After that, existing Q&A visuals show an error. Source: [Microsoft's retirement reminder](https://community.fabric.microsoft.com/blog/fbc_pbiupdatesblog/power-bi-qa-retirement-reminder-february-2027-timeline-update/5365841).

**What to do now:**
1. Open each report and look for Q&A visuals and Q&A buttons
2. Replace them with standard visuals, slicers, or [field parameters](#field-parameters)
3. If people need to ask questions in plain English, look at Copilot (below)
4. Tell users of dashboard Q&A before it disappears

**Copilot for Power BI** is Microsoft's recommended replacement. It is not free:
- It needs a paid **Fabric F2 or larger** (or Premium P1 or larger) capacity. Free, trial, Pro-only, and Premium Per User-only workspaces do not qualify on their own. See [Copilot requirements](https://learn.microsoft.com/en-us/power-bi/create-reports/copilot-introduction)
- An admin can set up a [Fabric Copilot capacity](https://learn.microsoft.com/en-us/fabric/enterprise/fabric-copilot-capacity) to serve users whose content sits in Pro or Premium Per User workspaces

**Pro Tips:**
- Clear names help Copilot too ("Total Sales" not "TS_001")
- Check every Copilot number against a measure you trust before you use it or send it on

### Key Influencers Visual

Ranks which factors are associated with a metric. It does not prove that a factor causes the result.

**Creating Key Influencers Visual:**
1. Click **Key Influencers** in Visualizations pane
2. Drag your target metric to **Analyze** (what you want to understand)
3. Drag potential factors to **Explain by**

**Real Example - Why Do Customers Churn?**
```
Analyze: Customer Churned (Yes/No)
Explain by:
- Contract Type
- Monthly Charges
- Customer Service Calls
- Account Age

Result (illustrative): "Customer is 3.5x more likely to churn when Contract Type is Month-to-Month"
```

**Two Tabs:**
- **Key Influencers** - Shows what increases/decreases your metric
- **Top Segments** - Groups of records with similar characteristics

### Decomposition Tree

Break a number down across several dimensions to see where it comes from.

**Creating Decomposition Tree:**
1. Click **Decomposition Tree** in Visualizations pane
2. Drag a measure to **Analyze**
3. Drag dimension fields to **Explain by**
4. Click the + icons to drill down by any dimension

**Real Example - Analyzing Revenue Drop:**
```
Analyze: Revenue Change vs Prior Year (showing -$50K)
Click + → By Region → "West" shows biggest drop
Click + → By Product → "Laptops" in West showing issues
Click + → By Salesperson → one territory stands out: ask why before concluding
```

**AI Splits:**
- Click the lightbulb icon for AI-suggested next drill dimension
- "High value" - finds dimension with highest values
- "Low value" - finds dimension with lowest values

### Smart Narrative

Automatically generates text descriptions of your data - great for executive summaries.

**Creating Smart Narrative:**
1. Click **Smart Narrative** (shown as **Narrative** in newer versions) in Visualizations pane
2. It automatically describes key insights from your data
3. Or select specific visuals first to summarize those

**Customizing:**
1. Click inside the text box
2. Edit text, add **dynamic values** using the + button
3. Create conditional text based on values

**Real Example Output:**
```
"Total Sales reached $1.2M in 2024, an increase of 15% compared
to the previous year. The East region contributed the most at
$450K, while the South region saw the largest growth at 23%."
```

### Anomaly Detection

Automatically finds unexpected spikes or dips in your data.

**Enabling Anomaly Detection:**
1. Select a **Line Chart** visual
2. Go to **Analytics** pane (magnifying glass icon)
3. Expand **Find Anomalies**
4. Toggle **On**
5. Configure sensitivity (higher = more anomalies detected)

**What You Get:**
- Dots appear on unusual data points
- Hover for **explanations** of why it's anomalous
- Explore potential causes automatically suggested

### Forecast

Predict future values based on historical trends.

**Adding Forecast:**
1. Select a **Line Chart** with time on X-axis
2. Go to **Analytics** pane
3. Expand **Forecast**
4. Toggle **On**
5. Configure:
   - **Forecast length** - How far to predict
   - **Confidence interval** - Show prediction range
   - **Seasonality** - Account for patterns (monthly, yearly)

**Best Practices:**
- Need at least 2 seasonal cycles of data
- Works best with consistent historical patterns
- Always show confidence intervals (predictions are uncertain!)

### Quick Insights

Let Power BI automatically analyze your data for interesting patterns.

**Using Quick Insights:**
1. In Power BI Service, go to your semantic model (Import models only, not DirectQuery)
2. Click **...** (more options) > **Quick Insights** (the label may vary)
3. Wait for analysis to complete
4. Review automatically discovered insights

**Types of Insights Found:**
- Significant trends
- Outliers and anomalies
- Correlations between fields
- Category segments

### Best Practices for AI Features

| Feature | Best For | Tips |
|---------|----------|------|
| Q&A | Nothing new - retires February 2027 | Replace existing Q&A visuals now |
| Key Influencers | Finding associations to investigate | Include diverse explanatory fields |
| Decomposition Tree | Root cause analysis | Order dimensions logically |
| Smart Narrative | Executive summaries | Read and edit every sentence before sending |
| Anomaly Detection | Monitoring dashboards | Adjust sensitivity for your data |
| Forecast | Planning/Budgeting | Show confidence intervals |

---

## Field Parameters

Field Parameters let users dynamically switch which fields appear in visuals - no custom DAX needed.

### What Are Field Parameters?

Instead of creating multiple visuals for different views, create ONE visual where users can select what data to display.

```
BEFORE Field Parameters:
- Bar Chart 1: Sales by Product
- Bar Chart 2: Sales by Region
- Bar Chart 3: Sales by Customer

AFTER Field Parameters:
- ONE Bar Chart: Sales by [User-Selected Dimension]
- Dropdown slicer to choose: Product, Region, or Customer
```

### Creating a Field Parameter

**Click-by-Click:**
1. Click **Modeling** tab
2. Click **New Parameter** > **Fields**
3. Name your parameter (e.g., "Select Dimension")
4. Select fields to include:
   - Check: Product[Category]
   - Check: Geography[Region]
   - Check: Customer[Segment]
5. Check **Add slicer to this page**
6. Click **Create**

### Using the Field Parameter

1. A slicer appears on your page with the fields
2. Create a visual (e.g., Bar Chart)
3. Drag your **Field Parameter** to the Axis
4. Drag a measure to Values
5. Users can now switch the axis using the slicer!

### Dynamic Measures with Field Parameters

You can also let users switch between different measures:

**Click-by-Click:**
1. **Modeling** > **New Parameter** > **Fields**
2. Name: "Select Metric"
3. Add measures:
   - Total Revenue
   - Total Quantity
   - Profit Margin
4. Click **Create**
5. Use in Values well of your visuals

### Real-World Example

**Executive Dashboard with Dynamic Analysis:**
```
Visual: Clustered Bar Chart
Axis: [Dimension Selector] parameter
Values: [Metric Selector] parameter
Filters: Year slicer

Users can now explore:
- Revenue by Product
- Revenue by Region
- Quantity by Product
- Quantity by Region
- Profit by Customer Segment
...all in ONE visual!
```

### The DAX Behind Field Parameters

When you create a field parameter, Power BI creates this DAX:

```dax
Select Dimension = {
    ("Product", NAMEOF('Product'[Category]), 0),
    ("Region", NAMEOF('Geography'[Region]), 1),
    ("Customer", NAMEOF('Customer'[Segment]), 2)
}
```

You can edit this manually to add more fields or customize display names.

---

## Calculation Groups

Calculation Groups apply the same calculation logic (like YTD, Previous Year, etc.) to multiple measures without writing repetitive DAX.

### The Problem They Solve

**Without Calculation Groups:**
```dax
Sales YTD = TOTALYTD([Total Sales], DateTable[Date])
Quantity YTD = TOTALYTD([Total Quantity], DateTable[Date])
Profit YTD = TOTALYTD([Total Profit], DateTable[Date])

Sales PY = CALCULATE([Total Sales], SAMEPERIODLASTYEAR(DateTable[Date]))
Quantity PY = CALCULATE([Total Quantity], SAMEPERIODLASTYEAR(DateTable[Date]))
Profit PY = CALCULATE([Total Profit], SAMEPERIODLASTYEAR(DateTable[Date]))

// 6 measures... and you need more for MTD, QTD, YoY%, etc.!
```

**With Calculation Groups:**
```
One calculation group with items: YTD, PY, MTD, QTD, YoY%
Apply to ANY measure automatically!
3 base measures × 5 time calculations = 15 combinations from just 8 definitions
```

### Creating Calculation Groups

You can create them directly in Power BI Desktop. Source: [Create calculation groups](https://learn.microsoft.com/en-us/power-bi/transform-model/calculation-groups).

**Click-by-Click:**
1. Click **Model View**
2. On the **Home** ribbon, click **Calculation group**
3. Accept the prompt to turn on **Discourage implicit measures**. From then on you must use explicit measures (`Total Sales = SUM(...)`); dragging a numeric column into Values no longer sums it
4. In the Data pane (**Model** tab), rename the group "Time Intelligence" and its column "Time Calculation"
5. Right-click **Calculation items** > **New calculation item** for each formula below

**Optional:** Tabular Editor (free version) and TMDL view can also create them, which is faster for many items.

### Common Calculation Items

**Actual (no change):** without this item you cannot show the plain value next to the others.
```dax
SELECTEDMEASURE()
```

**YTD (Year-to-Date):**
```dax
TOTALYTD(SELECTEDMEASURE(), DateTable[Date])
```

**Previous Year:**
```dax
CALCULATE(
    SELECTEDMEASURE(),
    SAMEPERIODLASTYEAR(DateTable[Date])
)
```

**YoY Change:**
```dax
VAR CurrentValue = SELECTEDMEASURE()
VAR PYValue = CALCULATE(SELECTEDMEASURE(), SAMEPERIODLASTYEAR(DateTable[Date]))
RETURN
CurrentValue - PYValue
```

**YoY % Change:**
```dax
VAR CurrentValue = SELECTEDMEASURE()
VAR PYValue = CALCULATE(SELECTEDMEASURE(), SAMEPERIODLASTYEAR(DateTable[Date]))
RETURN
DIVIDE(CurrentValue - PYValue, PYValue)
```
Turn on **Dynamic format string** for this item and enter `"0.0%"`. Otherwise 11% of a dollar measure displays as $0.

### Using Calculation Groups in Reports

1. The calculation group appears as a column in the Data pane
2. Add it to a slicer or matrix rows/columns
3. Select a calculation item
4. All measures automatically use that time calculation!

**⚠️ Watch out:** the item applies to *every* measure in the visual, including ones where it makes no sense (YTD of a margin % is fine, YTD of a year-end balance is not).

**Example Matrix:**
```
Rows: Product Category
Columns: Time Intelligence (calculation group)
Values: Total Sales

Result:
              | Actual | YTD    | PY     | YoY %
Electronics   | $50K   | $200K  | $45K   | 11%
Clothing      | $30K   | $150K  | $28K   | 7%
```

---

## Composite Models and DirectQuery

### Understanding Storage Modes

| Mode | How It Works | Best For |
|------|--------------|----------|
| **Import** | Data loaded into Power BI memory | Small-medium datasets, best performance |
| **DirectQuery** | Queries run live against source | Real-time data, huge datasets |
| **Dual** | Table acts as Import or DirectQuery, whichever suits the query | Dimensions shared by both kinds of fact table |
| **Composite** | Model that mixes storage modes | Large detail plus fast summaries |
| **Direct Lake** | Reads OneLake tables without a separate import copy | Large data already in Microsoft Fabric (needs Fabric capacity; see [overview](https://learn.microsoft.com/en-us/fabric/fundamentals/direct-lake-overview)) |

**DirectQuery limits:** a query fails if it, or a step inside it, returns more than 1,000,000 rows (capacity admins can raise this), and queries time out after 4 minutes. Source: [About DirectQuery](https://learn.microsoft.com/en-us/power-bi/connect-data/desktop-directquery-about).

### When to Use DirectQuery

**Use DirectQuery when:**
- Data is too large to import, even after removing columns and summarizing (see [model size limits](#data))
- Need real-time data (stock prices, IoT sensors)
- Source requires data to stay in place (compliance)
- Data changes frequently throughout the day

**Avoid DirectQuery when:**
- You can import the data (Import is faster!)
- Complex DAX calculations (slower in DirectQuery)
- Source database can't handle frequent queries

### Creating a Composite Model

You can mix Import and DirectQuery in the same model:

**Click-by-Click:**
1. Connect to first source (e.g., SQL Server - DirectQuery)
2. Connect to second source (e.g., Excel - Import)
3. Power BI shows a security notice about combining sources. Read it (see below)
4. Click **OK** if that is acceptable
5. Create relationships between tables
6. Tables show storage mode icon

**⚠️ Data can cross sources.** Values from one source can be placed in the queries sent to another, where its administrators could see them. Do not combine confidential data (payroll, client lists) with a DirectQuery source whose operators should not see it. Source: [Composite models - security implications](https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-composite-models).

### Aggregations for Performance

Speed up DirectQuery with pre-aggregated Import tables:

**Example:**
```
FactSales (DirectQuery) - 500 million rows
SalesAggregated (Import) - 50,000 rows (pre-summarized by Month/Region)

When user views monthly data → Uses fast Import table
When user drills to daily detail → Queries DirectQuery
```

**Setting Up Aggregations:**
1. Create aggregated table in Power Query
2. In Model view or the Data pane, right-click the aggregated table
3. Click **Manage aggregations**
4. Map aggregated columns to detail columns (the detail table must be DirectQuery)
5. Check that a monthly total from the aggregate equals the total from the detail

---

## Dataflows

Dataflows centralize data preparation - transform once, use in many reports.

**Gen1 or Gen2?**

| Type | License | Status (December 2026) |
|------|---------|------------------------|
| **Dataflow Gen1** | Pro, Premium Per User, or capacity | Microsoft calls it legacy with no new investment, but it is still supported and has no announced end date |
| **Dataflow Gen2** | Fabric capacity | Where new features go; can write to a lakehouse or warehouse |

The steps below are for Gen1. Pro-only teams can keep using it; choose Gen2 for new work if you have Fabric capacity.

### What Are Dataflows?

```
BEFORE Dataflows:
Report 1 → Connects to SQL → Transforms data
Report 2 → Connects to SQL → Transforms same data again
Report 3 → Connects to SQL → Transforms same data again
(Duplicated effort, inconsistent transformations)

AFTER Dataflows:
Dataflow → Connects to SQL → Transforms data → Stores in Azure
Report 1 → Uses Dataflow (no transformation needed)
Report 2 → Uses Dataflow
Report 3 → Uses Dataflow
(Single source of truth, consistent data)
```

### Creating a Dataflow

**Click-by-Click:**
1. Go to **Power BI Service**
2. Open a workspace
3. Click **+ New item** > **Dataflow** (Gen1; labels vary by workspace)
4. Choose **Define new tables** (linking tables from other dataflows needs Premium Per User or a capacity)
5. Connect to your data source
6. Apply transformations in Power Query Online
7. Click **Save & Close**
8. Set refresh schedule

### Using a Dataflow in Power BI Desktop

**Click-by-Click:**
1. In Power BI Desktop, click **Get Data**
2. Select **Power Platform** > **Dataflows**
3. Sign in and select your workspace
4. Select the dataflow tables
5. Click **Load** (data is already transformed!)

### Benefits of Dataflows

| Benefit | Description |
|---------|-------------|
| **Single source of truth** | Transform once, use everywhere |
| **Reduced refresh time** | Reports connect to pre-transformed data |
| **IT/Self-service separation** | IT manages dataflows, analysts build reports |
| **Incremental refresh** | Only refresh new/changed data ([needs Premium Per User or a capacity](https://learn.microsoft.com/en-us/power-bi/transform-model/dataflows/dataflows-premium-features)) |
| **Reusability** | Same dataflow feeds multiple reports |

---

## Row-Level Security (RLS)

RLS restricts data access based on who's viewing the report.

**⚠️ RLS only restricts people with the workspace Viewer role (or who get the content through an app or share link without edit rights).** Workspace **Admins, Members, and Contributors see all rows**, whatever roles you set up. Never add someone to a workspace as Contributor "so they can see the report" if they should see only part of the data. Source: [Row-level security in Power BI](https://learn.microsoft.com/en-us/power-bi/enterprise/service-admin-rls).

RLS also does nothing for anyone who has the .pbix file, or for exported Excel, PDF, and PowerPoint copies passed on to others.

### Creating Roles

**Click-by-Click:**
1. Click **Modeling** tab
2. Click **Manage roles**
3. Click **Create**
4. Name the role (e.g., "East Region")
5. Select a table
6. Click **Add filter** → Write DAX filter expression
7. Click **Save**

**Real Example - Regional Access:**
```dax
// Role: East Region
// Table: Sales
// Filter: 
[Region] = "East"

// Now users with this role only see East region data
```

**Real Example - User-Based Access:**
```dax
// Role: Sales Reps
// Table: Sales
// Filter:
[SalesRepEmail] = USERPRINCIPALNAME()

// Users only see their own sales
```

Where you can, put the filter on a dimension table (for example `Region[Region]`), so it flows to every related fact table. A filter on `Sales` alone leaves other fact tables, such as Budget or Payroll, wide open.

### Testing RLS

**Click-by-Click:**
1. Click **Modeling** → **View as**
2. Check the role to test
3. To test USERPRINCIPALNAME(), also check **Other user** and enter an email address
4. Click **OK**
5. View report as that role
6. Click **Stop viewing** when done

### Applying RLS in Power BI Service

1. Publish report to Power BI Service
2. Go to workspace
3. Click **...** (more options) on the semantic model
4. Click **Security**
5. Add users/groups to roles (groups are easier to maintain)
6. Click **Save**
7. Next to the role name, click **...** > **Test as role** and check the results
8. Have one real Viewer in each role open the report and confirm the total against a figure you know

For a full test plan with expected numbers, see [Testing Row-Level Security](docs/rls-testing.md).

---

## Publishing to Power BI Service

### Publishing Your Report

**Click-by-Click:**
1. Save your .pbix file
2. Click **Home** → **Publish**
3. Sign in with work/school account
4. Select workspace destination
5. Click **Select**
6. Wait for publishing to complete
7. Click link to open in browser

### Workspaces

| Workspace Type | Who Can Access | Best For |
|----------------|----------------|----------|
| **My workspace** | You, plus anyone you share with | Personal reports, testing |
| **Workspace** | People you give a role | Team collaboration, and the source for an app |

("App workspace" is an old term. Today you publish an **app** *from* a normal workspace.)

**Roles:** Admin (full control), Member (edit and share), Contributor (edit), Viewer (read). Give the lowest role that works. Only Viewers are limited by RLS. See [workspace roles](https://learn.microsoft.com/en-us/power-bi/collaborate-share/service-roles-new-workspaces).

**Creating a Workspace:**
1. In Power BI Service, click **Workspaces**
2. Click **Create a workspace**
3. Enter name and description
4. Configure access (optional)
5. Click **Save**

### Creating an App

Apps package reports and dashboards for easy distribution.

**Click-by-Click:**
1. Go to your workspace
2. Click **Create app**
3. Fill in **Setup**: Name, description, logo
4. **Content**: Choose which reports to include, set order
5. **Audience**: Who can access the app, and which items each group sees
6. Click **Publish app**
7. After you change a report, click **Update app**, or some changes will not reach app users

Source: [Publish a workspace app](https://learn.microsoft.com/en-us/power-bi/collaborate-share/service-create-distribute-apps).

---

## Scheduled Refresh

### Prerequisites

For on-premises data (Excel on your computer, local SQL Server):
1. Install the **on-premises data gateway** (standard mode for shared use) on a computer that stays on
2. Configure gateway in Power BI Service

For cloud data (SharePoint, Azure SQL):
- Just need credentials configured

### Setting Up Scheduled Refresh

**Click-by-Click:**
1. Go to Power BI Service
2. Navigate to your workspace
3. Click **...** on your semantic model
4. Click **Settings**
5. Expand **Scheduled refresh**
6. Turn the refresh schedule **On**
7. Set refresh frequency:
   - **Daily** at specific times
   - **Weekly** on specific days
8. Add an email address for failure notices
9. Click **Apply**

**⚠️ Silent stale data:** Power BI turns the schedule off after 4 failed refreshes in a row, and the report keeps showing old numbers. Put a "Data as of" date on every report. Source: [Configure scheduled refresh](https://learn.microsoft.com/en-us/power-bi/connect-data/refresh-scheduled-refresh).

### Refresh Frequency Limits

| License | Max Refreshes per Day |
|---------|----------------------|
| **Pro** | 8 |
| **Premium Per User** | 48 |
| **Fabric capacity (F SKU) or legacy Premium capacity (P SKU)** | 48 |

The Pro limit also counts refreshes started through the REST API. On a capacity, XMLA and API refreshes are not bound by the 48. Source: [Data refresh in Power BI](https://learn.microsoft.com/en-us/power-bi/connect-data/refresh-data).

### Configuring Data Source Credentials

**Click-by-Click:**
1. In the semantic model settings, expand **Data source credentials**
2. Click **Edit credentials** for each source
3. Choose the sign-in method (OAuth2 for Microsoft 365 and most cloud sources; username and password only where the source needs it)
4. Set **Privacy level** (use **Organizational** or **Private** for company data, not Public)
5. Click **Sign in**

### Gateway Configuration

**For On-Premises Data:**
1. Download and install the on-premises data gateway
2. Sign in with your work or school account
3. Register the gateway and store the recovery key somewhere safe
4. Add data sources to gateway
5. In Power BI Service, map the semantic model to the gateway

---

## Performance Optimization Deep Dive

Slow reports frustrate users and waste resources. Here's how to make your reports fast.

### Using Performance Analyzer

The built-in Performance Analyzer shows exactly what's slow.

**Click-by-Click:**
1. Click **Optimize** tab (the **View** tab has the same button)
2. Click **Performance analyzer**
3. Click **Start recording**
4. Interact with your report (change slicers, etc.)
5. Click **Stop**
6. Review results - sort by duration

**What Each Metric Means:**

| Metric | What It Measures |
|--------|------------------|
| **DAX query** | Time to calculate measures |
| **Visual display** | Time to render the visual |
| **Other** | Preparing queries, waiting for other visuals, background work ([definition](https://learn.microsoft.com/en-us/power-bi/create-reports/performance-analyzer)) |

### The Performance Checklist

#### 1. Data Model Optimization

| Issue | Solution |
|-------|----------|
| Too many columns | Remove unused columns in Power Query |
| High cardinality columns | Remove or aggregate (GUIDs, timestamps) |
| Wide tables | Split into fact and dimension tables |
| Complex calculated columns | Move calculations to source or Power Query |
| No relationships | Use star schema with proper relationships |

**High Cardinality Warning:**
```
BAD:  Unique Transaction IDs = 10 million distinct values
GOOD: Aggregated Transaction Count = 1 value per category/day
```
Keep the transaction ID if users must trace a total back to a voucher or invoice; that audit trail can be worth the size.

#### 2. DAX Optimization

**SUMX is not automatically slow.** `SUM(Sales[Amount])` is shorthand for `SUMX(Sales, Sales[Amount])`, and simple row arithmetic runs in the fast storage engine. These perform about the same:
```dax
Sales with Tax = SUMX(Sales, Sales[Amount] * 1.1)
Sales with Tax = SUM(Sales[Amount]) * 1.1
```

**Iterators get slow when each row triggers a measure (context transition):**
```dax
// SLOW - evaluates [Total Sales] once per sales row
Avg Sale = AVERAGEX(Sales, [Total Sales])

// FAST - reads the column directly
Avg Sale = AVERAGE(Sales[Amount])
```
The slow version can also be wrong if the table has duplicate rows.

**Use Variables for Repeated Calculations:**
```dax
// SLOW - may calculate [Previous Year] twice
Growth = (SUM(Sales[Amount]) - [Previous Year]) / [Previous Year]

// FAST - calculates it once, uses it twice
Growth =
VAR CurrentSales = SUM(Sales[Amount])
VAR PreviousSales = [Previous Year]
RETURN DIVIDE(CurrentSales - PreviousSales, PreviousSales)
```

**Avoid These Slow Patterns:**
```dax
// SLOW - FILTER with big table
CALCULATE(SUM(Sales[Amount]), FILTER(Sales, Sales[Region] = "East"))

// FAST - Filter one column; KEEPFILTERS keeps the user's own Region filter
CALCULATE(SUM(Sales[Amount]), KEEPFILTERS(Sales[Region] = "East"))

// OFTEN SLOWER - COUNTROWS with FILTER
COUNTROWS(FILTER(Sales, Sales[Amount] > 100))

// OFTEN FASTER - CALCULATE with COUNTROWS
CALCULATE(COUNTROWS(Sales), KEEPFILTERS(Sales[Amount] > 100))
```
Without `KEEPFILTERS` the short version is not the same calculation: it *replaces* the user's filter on that column. With "West" selected it would still return East.

#### 3. Visual Optimization

| Issue | Impact | Solution |
|-------|--------|----------|
| Too many visuals per page | Each visual sends at least one query | Aim for 8-10 or fewer visuals per page |
| Tables with many columns | More data to load | Show only essential columns |
| High cardinality in visuals | Thousands of data points | Aggregate or filter data |
| Complex custom visuals | Heavy JavaScript rendering | Use native visuals when possible |
| Matrix with many rows/columns | Massive data transfer | Use hierarchies, limit expansion |

#### 4. Report Design for Speed

**Use Report-Level Filters:**
- Set once and applied to every visual, so pages stay consistent
- Each visual still runs its own query, but on less data

**Turn on query reduction (most useful for DirectQuery):**
1. Click **Optimize** > **Optimization presets** > **Query reduction**
2. Users click "Apply" for filters instead of instant filtering
3. To fine-tune: **File** > **Options and settings** > **Options** > **Query reduction**

Source: [Optimize ribbon](https://learn.microsoft.com/en-us/power-bi/create-reports/desktop-optimize-ribbon).

**Page Display Tips:**
- A page's visuals query when someone opens the page, so extra pages mainly cost maintenance. Delete unused ones, and remember that hiding a page is not security
- Splitting a crowded page into two is usually faster than stacking visuals
- Design "summary" pages with fewer visuals for initial load

### Model Size Optimization

**Check Current Size:**
1. The .pbix file size is only a rough guide: the file is compressed, and the model in memory is normally larger
2. For real numbers, use DAX Studio (External Tools) > **Advanced** > **View Metrics**

**Reduce Model Size:**

| Technique | How To |
|-----------|--------|
| Remove columns | Power Query: Right-click > Remove |
| Reduce precision | Use Whole Number for counts and **Fixed decimal number** for money. Never drop cents to save space |
| Summarize data | Aggregate daily to monthly if detail not needed |
| Disable auto date/time | File > Options and settings > Options > Data Load > uncheck "Auto date/time" |
| Integer keys | Use integer IDs instead of text keys |

### Incremental Refresh

Only refresh new/changed data instead of everything.

**Setting Up Incremental Refresh:**
1. Create parameters in Power Query:
   - `RangeStart` (Date/Time)
   - `RangeEnd` (Date/Time)
2. Filter your date column: **is after or equal to** `RangeStart` **And** **is before** `RangeEnd`. If both ends say "or equal to", boundary rows load twice
3. Check that this filter step [folds](#query-folding---the-secret-to-performance). If it does not, every period still reads the whole table
4. In the Data pane, right-click the table > **Incremental refresh**
5. Configure:
   - Archive data: Store X years
   - Incremental refresh: Refresh last X days
   - Detect data changes (optional)
6. Publish, then refresh in the Service. The policy only takes effect there

**Example Configuration:**
```
Archive: 3 years of data (loaded once, then left alone)
Incremental: Last 10 days (refreshed each time)
Detect changes: Yes (only refresh if data changed)
```

**⚠️ For accounting data:** changes to older rows are **not** picked up. With the setup above, a journal entry posted today but dated last month never appears, and the report stops agreeing with the ledger. Make the refresh window longer than your latest possible back-dated entry, and run a full refresh after close. Rows older than the archive period are dropped.

Source: [Incremental refresh overview](https://learn.microsoft.com/en-us/power-bi/connect-data/incremental-refresh-overview).

---

## External Tools

External tools extend Power BI's capabilities for power users. They come from third parties, not Microsoft. Get your IT team's approval, download only from the publisher's own site, and back up the .pbix before you let a tool write to it.

### Tabular Editor (Free)

Version 2 is free. Version 3 is a paid product.

**What It Does:**
- Create/edit calculation groups
- Batch rename objects
- Copy measures between files
- Best practice analysis
- Much faster than Power BI UI for bulk changes

**Installation:**
1. Download from [tabulareditor.com](https://tabulareditor.com)
2. Install the .msi file
3. Opens automatically in Power BI's External Tools tab

**Common Uses:**
```
- Create time intelligence calculation groups
- Batch format all measures
- Search/replace across all DAX
- Export documentation
```

### DAX Studio (Free)

**What It Does:**
- Write and test DAX queries
- Analyze query performance
- View detailed model statistics
- Export data

**Installation:**
1. Download from [daxstudio.org](https://daxstudio.org)
2. Install
3. Access from External Tools tab

**Key Features:**

| Feature | What It Shows |
|---------|---------------|
| **Server Timings** | Exact time for formula engine vs storage engine |
| **Query Plan** | How DAX executes your measure |
| **Metrics** | Model size, table sizes, column cardinality |
| **DMV Queries** | Internal model metadata |

**Sample Query to Find Large Columns:**
```sql
SELECT
    DIMENSION_NAME,
    ATTRIBUTE_NAME,
    DICTIONARY_SIZE
FROM $SYSTEM.DISCOVER_STORAGE_TABLE_COLUMNS
ORDER BY DICTIONARY_SIZE DESC
```
`DICTIONARY_SIZE` is in **bytes** and covers only the column's list of distinct values, not its row data. For full column sizes use **View Metrics**. Source: [rowset reference](https://learn.microsoft.com/en-us/previous-versions/sql/sql-server-2012/gg492118(v=sql.110)).

### ALM Toolkit (Free)

**What It Does:**
- Compare two semantic models (not report pages)
- Deploy changes between environments
- Track model differences
- Automate deployments

**Use Cases:**
- Dev → Test → Production deployments
- Compare what changed between versions
- Selective deployment of measures/tables

### Best Practice Analyzer

Built into Tabular Editor - checks your model against a set of rules you load (Microsoft publishes a common set):

**Typical Rules:**
- Relationship key columns that should be hidden
- Measures with no format string
- Division with `/` instead of `DIVIDE`
- Decimal columns that could use a smaller type
- Unused hidden objects

**Running BPA:**
1. Open model in Tabular Editor
2. Click **Tools** > **Best Practice Analyzer**
3. Review and fix issues

### Power BI Helper (Free)

A RADACAD tool. We could not confirm that it is still maintained or works with current Desktop versions. Test it on a copy first.

**What It Does:**
- Document your model
- Generate data dictionary
- Export measure definitions
- Visualize model dependencies

---

## Best Practices

### Data Modeling

✅ **DO:**
- Use star schema design
- Create a proper date table
- Use surrogate keys (integers) for relationships
- Keep dimension tables narrow (few columns)
- Remove unnecessary columns before loading

❌ **DON'T:**
- Create unnecessary Many-to-Many relationships
- Use bi-directional filters everywhere
- Import more data than you need
- Store calculated columns that could be measures

### DAX

✅ **DO:**
- Use variables for readability and performance
- Use DIVIDE() instead of / when the bottom number can be zero or blank
- Use ISBLANK() to handle missing data
- Keep measures simple and focused
- Document complex measures with comments

❌ **DON'T:**
- Use calculated columns for aggregations
- Nest too many IF statements (use SWITCH)
- Create circular dependencies
- Use FILTER on a whole table when a simple column filter in CALCULATE is sufficient

### Visualizations

✅ **DO:**
- Use appropriate chart types for your data
- Keep visualizations clean and uncluttered
- Use consistent colors throughout report
- Add titles and labels
- Design for the user, not for yourself

❌ **DON'T:**
- Use pie charts with more than 5 slices
- Overcrowd pages with too many visuals
- Use 3D charts (hard to read)
- Rely solely on color to convey meaning

### Performance

✅ **DO:**
- Use Import mode when possible
- Create aggregations for large datasets
- Optimize DAX calculations
- Remove unused columns and tables
- Use Performance Analyzer to identify bottlenecks

**Using Performance Analyzer:**
1. Click **Optimize** (or **View**) → **Performance analyzer**
2. Click **Start recording**
3. Click **Refresh visuals**
4. Review times for each visual
5. Identify slow visuals and optimize

---

## Common Mistakes and How to Avoid Them

### Mistake 1: Not Using a Date Table

**Problem:** Time intelligence functions don't work, inconsistent date handling.

**Solution:**
```dax
DateTable = 
ADDCOLUMNS(
    CALENDAR(DATE(2020,1,1), DATE(2030,12,31)),
    "Year", YEAR([Date]),
    "Month", MONTH([Date]),
    "MonthName", FORMAT([Date], "MMMM")
)
```
Mark it as a date table!

---

### Mistake 2: Calculated Columns for Aggregations

**Problem:** Creates a value for every row, wastes memory, doesn't filter correctly.

**Wrong:**
```dax
// As calculated column
Sales Total = SUM(Sales[Amount])  // Same value in every row!
```

**Right:**
```dax
// As measure
Total Sales = SUM(Sales[Amount])  // Responds to filters!
```

---

### Mistake 3: Dividing by Zero

**Problem:** Error values appear in your report.

**Wrong:**
```dax
Profit Margin = [Profit] / [Sales]
```

**Right:**
```dax
Profit Margin = DIVIDE([Profit], [Sales])
```
This returns blank when there are no sales. Adding `, 0` would show a 0% margin, which reads as a real result.

---

### Mistake 4: Many-to-Many Relationships

**Problem:** Ambiguous results, poor performance.

**Solution:**
- Create a bridge table
- Or use bi-directional filtering carefully
- Or redesign your data model

---

### Mistake 5: Importing Unnecessary Data

**Problem:** Slow performance, large file sizes.

**Solution:**
- Remove unnecessary columns in Power Query
- Filter rows you don't need
- Use query folding when possible

---

### Mistake 6: Not Testing RLS

**Problem:** Users see data they shouldn't.

**Solution:**
- Always use "View as" to test each role
- Test with actual user emails
- Verify filters are correctly applied
- Check workspace roles: Admins, Members, and Contributors bypass RLS

---

### Mistake 7: Using Wrong Aggregation

**Problem:** Averages of averages, double-counting, etc.

**Wrong:**
```dax
// MarginPct is a column: each job's profit / revenue
Avg Margin = AVERAGE(Jobs[MarginPct])  // A tiny job counts as much as a huge one
```

**Right:**
```dax
Overall Margin = DIVIDE(SUM(Jobs[Profit]), SUM(Jobs[Revenue]))
```

**Example:** Job A earns $10,000 on $100,000 (10%). Job B earns $500 on $1,000 (50%). The average of the two percentages is 30%. The true overall margin is $10,500 / $101,000 = 10.4%.

---

### Mistake 8: Circular Dependencies

**Problem:** "Circular dependency" error.

**Solution:**
- Calculated columns may reference other calculated columns, but never in a loop (A uses B, B uses A)
- Watch for hidden loops: a calculated column that calls a measure or `CALCULATE` depends on *every* column in its table, so two such columns can depend on each other
- Redesign your calculations

---

### Mistake 9: Hardcoding Values

**Problem:** Report breaks when data changes.

**Wrong:**
```dax
Sales 2024 = CALCULATE([Total Sales], Sales[Year] = 2024)
```

**Right:**
```dax
Sales Current Year = CALCULATE([Total Sales], YEAR(TODAY()) = DateTable[Year])
```

Or better - use proper time intelligence! (In the Service, `TODAY()` uses UTC, so the date can be a day off from yours. For closed periods, let the user pick the period with a slicer.)

---

### Mistake 10: Not Using Parameters

**Problem:** Hard to maintain connection strings, thresholds, etc.

**Solution:**
- Use Power Query parameters for connection strings
- Use **Numeric range** parameters (formerly "What-If") for threshold values
- Never store passwords or keys in a parameter: anyone with the file can read them

---

## Troubleshooting Guide

When things go wrong, here's how to diagnose and fix common issues.

### Error: "Can't connect to data source"

**Symptoms:**
- Refresh fails
- "Can't connect" error message
- Timeout errors

**Solutions:**

| Possible Cause | Solution |
|----------------|----------|
| Wrong credentials | Update credentials in the semantic model settings |
| Firewall blocking | Use an on-premises data gateway inside the network. Do not open a database to the internet; ask IT |
| VPN required | Desktop: connect to VPN first. Service: use a gateway inside the network |
| Gateway offline | Restart gateway service |
| Source renamed/moved | Update connection in Power Query |

### Error: "Circular Dependency Detected"

**Symptoms:**
- Error when creating calculated column or measure
- "A circular dependency was detected"

**Solutions:**

1. **Check calculated column references:**
   ```dax
   // BAD - Column A references Column B which references Column A
   Column A = [Column B] + 1
   Column B = [Column A] * 2
   ```

2. **Use measures instead of calculated columns for aggregations**

3. **Break the circle by restructuring:**
   - Create intermediate columns
   - Move calculation to Power Query
   - Use different calculation approach

### Error: "Memory Allocation Failed"

**Symptoms:**
- Power BI crashes
- "Out of memory" errors
- Extremely slow performance

**Solutions:**

| Action | How To |
|--------|--------|
| Close other applications | Free up RAM |
| Reduce data volume | Filter in Power Query |
| Remove unused columns | Delete in Power Query |
| Aggregate data | Summarize at higher level |
| Use DirectQuery | For large datasets |
| Upgrade RAM | 16GB+ recommended for large models |

### Error: "Can't load model"

**Symptoms:**
- File won't open
- "Can't load model" message
- Corrupted file

**Solutions:**

1. **Update Power BI Desktop.** A file saved in a newer version may not open in an older one
2. **Extract and inspect:**
   - Copy the file first, then rename the copy from .pbix to .zip
   - Extract contents
   - Look for corrupt files (look only; an edited and re-zipped file often will not open)
3. **Recover from autosave:** Find the folder in **File** > **Options and settings** > **Options** > **Auto recovery**. For the downloaded version it is usually `%localappdata%\Microsoft\Power BI Desktop\AutoRecovery`
4. **Use backup:** Always keep recent backups!

### Visual Not Showing Data

**Symptoms:**
- Blank visual
- "No data" message
- Missing values

**Checklist:**

- [ ] Is the field in the correct well (Axis/Values/Legend)?
- [ ] Are there active filters hiding data?
- [ ] Is the data type correct (text vs number)?
- [ ] Is there a relationship connecting the tables?
- [ ] Check Filters pane for hidden filters
- [ ] Test with a simple table first

### Slow Report Performance

**Symptoms:**
- Visuals take seconds to render
- Interactions are sluggish
- Refresh takes too long

**Diagnosis Steps:**

1. **Use Performance Analyzer:**
   - Optimize (or View) > Performance analyzer > Start recording
   - Identify slow visuals

2. **Check DAX query time:**
   - High DAX time = complex measure
   - High visual display time = too many data points

3. **Review model:**
   - Check cardinality
   - Look for unnecessary columns
   - Verify relationships

**Common Fixes:**
- Reduce visual count per page
- Add more filters
- Simplify DAX measures
- Remove high-cardinality columns

### Refresh Failures in Service

**Symptoms:**
- Scheduled refresh fails
- "Refresh failed" notification
- Data is stale

**Troubleshooting Steps:**

1. **Check refresh history:**
   - Semantic model > **...** > Refresh history
   - Read error message details

2. **Common causes:**

| Error Message | Solution |
|---------------|----------|
| "Credentials expired" | Re-enter credentials (often after a password change) |
| "Gateway unreachable" | Check gateway status |
| "Query timeout" | Optimize queries, increase timeout |
| "Data source error" | Check source availability |

3. **Test in Desktop:**
   - Open .pbix file
   - Click Refresh
   - See if same error occurs

### Relationships Not Working

**Symptoms:**
- Filters don't propagate
- Wrong totals
- "Blank" appearing in visuals

**Diagnosis:**

1. **Check relationship exists:**
   - Model view > verify connection line

2. **Verify cardinality:**
   - Is it 1:Many as expected?
   - Many:Many relationships are tricky

3. **Check cross-filter direction:**
   - Filters should flow from the dimension (1) to the fact (many)
   - Do not switch to Both just to make a number appear: it can create ambiguous paths and wrong totals. Fix the model instead

4. **Look for duplicate keys:**
   ```dax
   // Measure: how many CustomerIDs appear more than once (blank = none)
   Duplicate Keys =
   COUNTROWS(
       FILTER(
           VALUES(Customers[CustomerID]),
           CALCULATE(COUNTROWS(Customers)) > 1
       )
   )
   ```

---

## FAQ - Frequently Asked Questions

### Getting Started

**Q: Is Power BI free?**
A: Power BI Desktop is completely free to download and use. Sharing with others needs a paid license. US list prices as of December 2026, paid yearly:

| Plan | Price | What you get |
|------|-------|--------------|
| **Free** | $0 | Desktop, plus publishing to My workspace. No sharing |
| **Pro** | $14.00/user/month | Share and collaborate; 1 GB models; 8 refreshes a day |
| **Premium Per User** | $24.00/user/month | 100 GB models; 48 refreshes a day |
| **Fabric capacity** | Varies by size | Free users can *view* on F64 or larger |

Pro was $10 and Premium Per User $20 until March 31, 2025. Source: [Microsoft pricing page](https://www.microsoft.com/en-us/power-platform/products/power-bi/pricing). Check it before you budget; prices vary by country and change.

**Q: What are the system requirements?**
A: Microsoft lists 64-bit Windows 10 or Windows Server 2016 or later, 2 GB RAM minimum, and 4 GB or more recommended ([requirements](https://learn.microsoft.com/en-us/power-bi/fundamentals/desktop-get-the-desktop)). Our advice: use Windows 11, because Windows 10 left standard support on October 14, 2025, and 8 GB of RAM or more (16 GB for large models). Desktop does not run natively on a Mac.

**Q: Can I use Power BI on Mac?**
A: Power BI Desktop requires Windows. Options for Mac users:
- Use Parallels or VMware to run Windows
- Use Power BI Service in a browser. You can now create reports and edit semantic models there, not just view them, though Desktop still has more features
- Use Azure Virtual Desktop

**Q: What's the difference between Power BI Desktop and Power BI Service?**
A:
- **Desktop**: Free Windows app for building reports
- **Service**: Cloud platform (app.powerbi.com) for sharing and viewing reports

### Data

**Q: What data sources can Power BI connect to?**
A: 100+ sources including Excel, SQL Server, SharePoint, Salesforce, Google Analytics, web APIs, Azure services, and many more.

**Q: How much data can Power BI handle?**
A:
- Import mode, per model: 1 GB on Pro, 100 GB on Premium Per User. On Fabric capacity it depends on the size you buy (F64 = 25 GB, and refresh needs spare room within that)
- DirectQuery: no cap on the size of the source, but a query that returns over 1,000,000 rows fails and queries time out after 4 minutes
- Practical limit depends on your RAM and acceptable performance

**Q: Can I combine data from multiple sources?**
A: Yes! Power BI excels at combining data. Use Power Query to merge/append data from different sources into a unified model.

### DAX

**Q: Do I need to learn DAX?**
A: For basic reports, no - drag-and-drop works fine. For advanced analysis (YoY comparisons, custom calculations), yes - DAX is essential.

**Q: What's the difference between CALCULATE and FILTER?**
A:
- **CALCULATE**: Modifies filter context, evaluates expression
- **FILTER**: Returns a filtered table (often used inside CALCULATE)
- Use CALCULATE for simple filters; use FILTER when you need complex conditions

**Q: When should I use SUMX vs SUM?**
A:
- **SUM**: Simple sum of a column
- **SUMX**: Row-by-row calculation, then sum. Use it when you must multiply before adding, such as quantity × price. It is slow only when the row expression is complex

### Performance

**Q: Why is my report slow?**
A: Common causes:
1. Too many visuals on one page
2. High cardinality columns (millions of unique values)
3. Complex DAX measures
4. Large data model
5. DirectQuery to slow source

**Q: Import vs DirectQuery - which should I use?**
A:
- **Import** (default): Best performance, data loaded into memory
- **DirectQuery**: Current data and no copy of the source, but slower and with query limits
- **Direct Lake**: Worth a look if your data is already in Microsoft Fabric
- Use Import unless you have a specific reason for DirectQuery

**Q: How do I reduce file size?**
A:
1. Remove unused columns in Power Query
2. Disable Auto date/time (File > Options and settings > Options > Data Load)
3. Use integers instead of text for keys
4. Aggregate data where possible

### Sharing

**Q: How do I share reports with others?**
A: Options (you need Pro or Premium Per User; see [Licensing](#licensing) for viewers):
1. Publish to workspace, give access (Viewer role if they only read)
2. Create an App
3. Share directly via link
4. Embed in SharePoint/Teams
5. Export to PDF/PowerPoint (a static copy: it goes stale, and anyone who receives it can read it)

**Q: Can external users view my reports?**
A: Yes, as guests in Microsoft Entra B2B (formerly Azure AD B2B). They sign in, and they need a license or content on a large enough capacity.

**⚠️ Never use "Publish to web" for client, employee, or company data.** It creates a public link with no sign-in: [anyone on the internet can view the report](https://learn.microsoft.com/en-us/power-bi/collaborate-share/service-publish-to-web). Use it only for data you would post publicly. Ask your admin to turn it off if you do not need it.

**Q: What's the difference between a workspace and an app?**
A:
- **Workspace**: Where content is created and managed (for creators)
- **App**: Published collection of reports/dashboards (for consumers)

### Licensing

**Q: What license do I need?**

| Activity | License Needed |
|----------|----------------|
| Build reports in Desktop | Free |
| Publish to My workspace | Free |
| Publish to any other workspace | Pro or Premium Per User |
| Share with a few colleagues | Everyone needs Pro (or Premium Per User) |
| Share with many read-only users | Content on Fabric F64 or larger: viewers can be free. Authors still need Pro or Premium Per User |
| Embed in applications | For your own signed-in staff: same as above. For customers: a capacity (Fabric F SKU or Power BI Embedded) |

Sources: [Fabric licenses](https://learn.microsoft.com/en-us/fabric/enterprise/licenses), [features by license](https://learn.microsoft.com/en-us/power-bi/fundamentals/service-features-license-type).

**What happened to Premium capacity?** Microsoft is phasing out the Premium P SKUs in favor of Fabric F SKUs. New customers have not been able to buy P SKUs since July 1, 2024, and existing customers move over at the end of their agreement. Pro and Premium Per User are not being retired. Source: [Microsoft's announcement](https://www.microsoft.com/en-us/licensing/news/power-bi-premium-sku-retirement).

**Q: Can free users view reports?**
A: Only content on a Fabric capacity of F64 or larger (or a legacy P1 or larger), with the Viewer role or through an app. On smaller capacities (F2 to F32) and in Pro workspaces, every viewer needs Pro or Premium Per User.

### Troubleshooting

**Q: My visual shows (Blank) - why?**
A: Common causes:
1. No relationship between tables
2. Filter hiding all data
3. Wrong data type (text vs number)
4. NULL values in data

**Q: Changes in Power Query aren't showing up?**
A: Make sure to click "Close & Apply" to apply changes. Also check if there's an error in a step that's preventing completion.

**Q: My scheduled refresh keeps failing?**
A: Check:
1. Credentials haven't expired
2. Gateway is running (for on-premises data)
3. Data source is accessible from cloud
4. Query doesn't timeout

---

## Quick Reference Cheat Sheet

### Essential DAX Functions

| Function | Purpose | Example |
|----------|---------|---------|
| `SUM` | Add values | `SUM(Sales[Amount])` |
| `AVERAGE` | Average | `AVERAGE(Sales[Amount])` |
| `COUNT` | Count values | `COUNT(Sales[ID])` |
| `COUNTROWS` | Count rows | `COUNTROWS(Sales)` |
| `DISTINCTCOUNT` | Unique count | `DISTINCTCOUNT(Sales[CustomerID])` |
| `CALCULATE` | Change context | `CALCULATE(SUM(Sales[Amount]), Products[Category]="Toys")` |
| `FILTER` | Filter table | `FILTER(Sales, Sales[Amount]>100)` |
| `ALL` | Remove filters | `CALCULATE([Total Sales], ALL(Sales))` |
| `RELATED` | Get related value | `RELATED(Products[Category])` |
| `DIVIDE` | Safe division (blank if [B] is 0) | `DIVIDE([A], [B])` |
| `IF` | Condition | `IF([Sales]>100, "High", "Low")` |
| `SWITCH` | Multiple conditions | `SWITCH([Value], 1, "A", 2, "B", "Other")` |

### Time Intelligence

| Function | Purpose |
|----------|---------|
| `TOTALYTD` | Year-to-date total |
| `TOTALMTD` | Month-to-date total |
| `TOTALQTD` | Quarter-to-date total |
| `SAMEPERIODLASTYEAR` | Same period last year |
| `PREVIOUSMONTH` | Previous month |
| `PREVIOUSYEAR` | The whole previous year (use `SAMEPERIODLASTYEAR` for like-for-like) |
| `DATESINPERIOD` | Rolling period |
| `PARALLELPERIOD` | Shifted period |

### Power Query M Functions

| Function | Purpose | Example |
|----------|---------|---------|
| `Table.RemoveColumns` | Remove columns | `Table.RemoveColumns(Source,{"Col1"})` |
| `Table.SelectRows` | Filter rows | `Table.SelectRows(Source, each [Amount] <> null)` |
| `Table.AddColumn` | Add column | `Table.AddColumn(Source, "New", each [A]+[B])` |
| `Table.TransformColumnTypes` | Change types | `Table.TransformColumnTypes(Source,{{"Col",type number}})` |
| `Text.Upper` | Uppercase | `Text.Upper([Name])` |
| `Text.Trim` | Remove leading/trailing spaces | `Text.Trim([Name])` |
| `Date.Year` | Extract year | `Date.Year([Date])` |

### Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl + S` | Save |
| `Ctrl + Z` | Undo |
| `Ctrl + Y` | Redo |
| `Ctrl + C` | Copy |
| `Ctrl + V` | Paste |
| `Ctrl + A` | Select all visuals |
| `Ctrl + Click` | Multi-select visuals |
| `Shift + Enter` | New line in the DAX formula bar |
| `Ctrl + Enter` | Submit the DAX formula |
| `Shift + ?` | Show all keyboard shortcuts |
| `Alt + F4` | Close Power BI Desktop |

Source: [Keyboard shortcuts in Power BI Desktop](https://learn.microsoft.com/en-us/power-bi/create-reports/desktop-accessibility-keyboard-shortcuts).

---

## Retirements and Deadlines

Features that stopped or have an announced end, as of December 2026. Dates have moved before, so check the source before you plan around one.

### Already happened

| Feature | Date | What it means |
|---------|------|---------------|
| Old Excel/CSV import *in the Service* | August 31, 2026 | Models created that way no longer load. Models built in Desktop are not affected ([source](https://community.fabric.microsoft.com/blog/fbc_pbiupdatesblog/deprecation-of-old-excel-and-csv-import-experience-in-power-bi-service/5173941)) |
| R and Python visuals in "embed for your customers" | May 1, 2026 | They show blank ([source](https://community.fabric.microsoft.com/blog/fbc_pbiupdatesblog/announcing-the-retirement-of-r-and-python-visuals-in-power-bi/5400748)) |
| Scorecard hierarchies and heatmap | April 15, 2026 | Removed. Scorecards themselves continue ([source](https://learn.microsoft.com/en-us/power-bi/create-reports/service-goals-get-started-hierarchies)) |

### Coming up

| Feature | Date | What to do |
|---------|------|------------|
| Standalone Copilot page | January 15, 2027 (from [a copy of a Microsoft notice](https://msmessagecenter.com/MC1546429/)) | Use the Copilot pane inside reports |
| Q&A on iPhone and iPad | January 22, 2027 | Same as Q&A below ([source](https://learn.microsoft.com/en-us/power-bi/explore-reports/end-user-q-and-a)) |
| **Q&A** (visual, dashboard question box, setup) | **February 2027** | Replace it now. See [Q&A Visual](#qa-visual---ask-questions-in-plain-english) |
| **R and Python visuals** | **May 2027** | They stop in the Service, including in old reports, and leave later Desktop versions. Rebuild them with built-in visuals. R and Python *steps in Power Query* are not affected ([source](https://community.fabric.microsoft.com/blog/fbc_pbiupdatesblog/announcing-the-retirement-of-r-and-python-visuals-in-power-bi/5400748)) |
| New streaming and push models | October 31, 2027 | You cannot create new ones after this. Existing streaming models are not affected ([source](https://learn.microsoft.com/en-us/power-bi/connect-data/service-real-time-streaming)) |

### No end date announced

| Feature | Status |
|---------|--------|
| Bing-based Map and Filled map visuals | "Scheduled for deprecation," no date. Use Azure Maps for new work. See [Maps](#maps) |
| Dataflow Gen1 | Legacy, still supported. See [Dataflows](#dataflows) |
| Premium P SKUs | Phased out as agreements end. See [Licensing](#licensing) |

**Find what affects you:** make a list of your published reports, open each one, and note any Q&A, R, Python, or Bing map visuals. Rebuild the ones people rely on first, and compare the numbers before you delete the old version.

---

## Learning Path Progression

### Beginner (Week 1-2)
- [ ] Install Power BI Desktop
- [ ] Connect to Excel file
- [ ] Create basic visualizations
- [ ] Add slicers
- [ ] Publish first report

### Intermediate (Week 3-4)
- [ ] Master Power Query transformations
- [ ] Understand star schema
- [ ] Create relationships
- [ ] Write basic measures (SUM, AVERAGE, COUNT)
- [ ] Use CALCULATE function
- [ ] Apply formatting and themes

### Advanced (Month 2+)
- [ ] Master time intelligence
- [ ] Create complex DAX calculations
- [ ] Implement Row-Level Security
- [ ] Optimize performance
- [ ] Build dynamic reports with bookmarks
- [ ] Save a report as a [project](docs/pbip-tmdl-git.md) and track changes

---

## Certification Exams

You do not need a certificate to use Power BI. If you want one, two Microsoft exams cover it:

| Exam | For | Skills measured (Microsoft outline) |
|------|-----|-------------------------------------|
| [PL-300](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/pl-300) Power BI Data Analyst | People who build reports and models | Prepare data 25-30%, model data 25-30%, visualize and analyze 25-30%, manage and secure 15-20% (outline dated April 20, 2026) |
| [DP-600](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/dp-600) Fabric Analytics Engineer | People who build larger solutions in Microsoft Fabric | Maintain a solution 25-30%, prepare data 45-50%, semantic models 25-30% (outline dated October 19, 2026) |

Read the current outline before you study, because it changes. This guide is not an exam course and does not cover everything on either exam.

---

## Additional Resources

- **Microsoft Learn:** [Power BI Documentation](https://learn.microsoft.com/en-us/power-bi/) and [What's new](https://learn.microsoft.com/en-us/power-bi/fundamentals/whats-new)
- **SQLBI:** Advanced DAX patterns - [sqlbi.com](https://sqlbi.com)
- **DAX Guide:** Function reference - [dax.guide](https://dax.guide)
- **Power BI Community:** Forums and discussions - [community.fabric.microsoft.com](https://community.fabric.microsoft.com)

---

## Congratulations!

You now have a solid base for building Power BI reports. Remember:

1. **Start simple** - Build basic reports first
2. **Learn DAX gradually** - Master basics before advanced
3. **Practice regularly** - Try new techniques on real data
4. **Ask for help** - Community forums are friendly!
5. **Keep learning** - Power BI changes every month, so check dates on anything you read, including this guide
6. **Tie out your numbers** - A report is only useful if its totals agree with the source

---

## Important Disclaimer

**THIS GUIDE IS FOR INFORMATIONAL AND EDUCATIONAL PURPOSES ONLY.**

**AI-Assisted Content:** This guide was written and edited with the help of artificial intelligence (AI), using publicly available information about Power BI. AI can produce statements that sound right and are wrong. The formulas and scripts were not all run in Power BI before publication, and you should not assume a licensed professional has checked every statement.

**Not Professional Advice:** This guide is not accounting, tax, legal, security, or technical advice, and it does not replace a professional who knows your facts. Your data, systems, and reporting requirements are your own, and the examples may not fit them.

**No Professional Relationship:** Reading, downloading, or using this guide, opening an issue, or suggesting a change does not create a CPA-client, attorney-client, or any other professional relationship with the authors, contributors, or any firm associated with them. Replies to issues are general information too. Professional services are provided only under a signed engagement letter. That letter governs those services, and nothing here changes it.

**Accuracy Not Guaranteed:** The content may be incomplete, out of date, or wrong. Features, prices, limits, and dates change. Confirm them with Microsoft before you buy, plan, or rely on them.

**Your Responsibility:** You are responsible for:
- Testing formulas, code, and techniques on a copy of your data before you use them
- Agreeing report totals with your source records before anyone relies on a report
- Testing security, including row-level security, before you share a report
- Backing up your files, and following the laws, contracts, and policies that apply to your data

**Sample Data:** The companies, people, and amounts in the examples and sample files are invented.

**No Warranty:** This guide, including its templates, examples, formulas, and sample files, is provided **"AS IS" and "AS AVAILABLE," WITHOUT WARRANTY OF ANY KIND**, express or implied, including any implied warranty of merchantability, fitness for a particular purpose, accuracy, or non-infringement.

**Limitation of Liability:** **TO THE FULLEST EXTENT PERMITTED BY LAW, THE AUTHORS, CONTRIBUTORS, PUBLISHERS, AND ANY FIRM OR ORGANIZATION ASSOCIATED WITH THEM ARE NOT LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, CONSEQUENTIAL, OR PUNITIVE DAMAGES, OR FOR ANY LOST PROFITS, LOST DATA, TAXES, PENALTIES, OR INTEREST, ARISING FROM THIS GUIDE OR ITS USE. THIS APPLIES WHATEVER THE LEGAL THEORY, INCLUDING NEGLIGENCE**, and even if they were told such damages were possible. Some places do not allow some of these limits, so part of this may not apply to you. If one part cannot be enforced, the rest still applies.

**No Affiliation:** Power BI, Microsoft Fabric, Excel, and Azure are trademarks of the Microsoft group of companies. This is an independent guide. It is not endorsed by, sponsored by, or affiliated with Microsoft. Other product names belong to their owners and are used only to identify the products.

**Do Not Post Confidential Information:** Issues and pull requests can be read by others. Do not include client data, credentials, or personal information. Nothing you post here is confidential or privileged.

**Outside Links:** Links are for convenience. We do not control or endorse those sites, and their content can change.

**If you do not agree with this disclaimer, please do not use this guide.**

---

**The Ultimate Power BI Guide**

*Contributions and corrections are welcome!*

*Last updated: December 2026*