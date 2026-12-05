# Food Service Business Analytics: Combo Performance Dashboard (Excel)

An Excel analytics project for a three-branch food service business (Head Office Café, Plant 1 Canteen, Plant 2 Canteen). It compares **combo vs single orders** on ticket size, profit and margin, and includes an interactive dashboard.

Built as part of the Advanced Excel Internship at Ivy Professional School (Jun–Jul 2026).

![Dashboard](dashboard.png)

## Business Questions
- Do combo orders earn a higher ticket size and profit than single-item orders?
- How does combo adoption differ by branch and shift?
- Which category combinations are ordered most?
- How do revenue and margin compare across branches and months?

## Dataset
- 11 worksheets: Orders, OrderLines, Menu, Inventory, Suppliers, Staff, WasteLog, Feedback, Daily Summary, Day-6 and DashBoard
- 360 orders and 924 order lines
- 3 branches, 19 menu items
- Period: July–August 2025

## Excel Skills Used
- **Lookup and logic:** XLOOKUP, IF, AND, IFERROR
- **Aggregation:** SUMIFS, COUNTIFS, AVERAGEIFS
- **Analysis:** PivotTables, Branch and Shift slicers
- **Calculated fields:** net revenue, gross profit, gross margin, combo/single order flag, category combination
- **Presentation:** interactive dashboard, conditional formatting, data validation

## Key Findings
- Combo orders were **24% of all orders** (86 of 360).
- Average ticket: **₹544 for combo vs ₹313 for single** orders, about ₹231 more per order.
- Gross margin was nearly identical: **50.8% combo vs 50.9% single**, so combos increased profit per order without lowering margin.
- Combo share by branch: Head Office Café 29%, Plant 2 Canteen 28%, **Plant 1 Canteen 14%**, which is the biggest opportunity.
- Combo share by shift was highest at **dinner (28%)**.
- Total revenue was about **₹1.33 lakh**. August revenue was up about **7.5%** over July.
- Hot meals contributed about **60% of revenue**.
- Orders flagged as high discount had lower average margin (**49.2% vs 51.3%**).

## Recommendations
- Promote combos at Plant 1 Canteen, where adoption is lowest.
- Push combo offers during breakfast and lunch, where the combo share is lower than at dinner.
- Review high-discount orders, since they reduce margin.

## Files
- `Food-Service-Business-Analytics.xlsx`: full workbook with data, formulas, PivotTables and dashboard
- `dashboard.png`: dashboard screenshot

## Author
Rahul Roy | [LinkedIn](https://www.linkedin.com/in/rahul-roy-1b53b7442)