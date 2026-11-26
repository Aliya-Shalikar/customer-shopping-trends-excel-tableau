*Customer Shopping Trends Analysis (Excel + Tableau)*
Overview. This project analyses 3,900 retail purchases to find out what drives revenue and customer spending. Data was prepared and analysed in Excel (Tables, formulas, PivotTables, slicers) and presented in two interactive dashboards: one in Excel and one in Tableau Public.

Live dashboard: https://public.tableau.com/authoring/CustomerShoppingTrends_17950232224880/Dashboard#1

Dataset. 
Customer Shopping Trends dataset from Kaggle: 3,900 rows and 18 columns covering customer age and gender, item and category, purchase amount, location, season, review rating, subscription status, discount and promo use, previous purchases, payment method and purchase frequency. 

Source: https://www.kaggle.com/datasets/iamsouravbanerjee/customer-shopping-trends-dataset

Business questions
• Which categories, items and states drive revenue?
• Does spending differ by age, gender, season, subscription or payment method?
• Do discounts increase spending?
• Do customers with more past purchases spend or rate differently?

Tools used
• Excel: Tables, nested IF formulas, PivotTables, PivotCharts, slicers, SUMIFS and AVERAGEIFS
• Tableau Public: calculated fields, filled map, treemap, rank filter, dashboard actions

Data preparation (Excel)
• Kept the raw data untouched and worked on a copy, converted to an Excel Table.
• Checked for duplicates, blanks, spelling inconsistencies and data types.
• Standardised purchase-frequency labels ("Every 3 Months" and "Quarterly" merged, "Bi-Weekly" and "Fortnightly" merged).
• Created Age Band, Spend Band and Purchase History Tier columns, plus 1/0 flags for subscription and discount so shares can be calculated in PivotTables.

Analysis
Eleven PivotTables covering category, age and gender, season, discounts, subscription, top items, top states, purchase frequency, purchase history, payment method and spend band. A Summary sheet holds formula-based KPIs.

Dashboards
• Excel: five KPI cards that update with slicers (built from a connected KPI PivotTable) and four PivotCharts.
• Tableau: KPI strip, state revenue map, category treemap, season, top items and age band charts, with filters and click-to-filter actions.

Key findings
• Total revenue is $233,081 across 3,900 purchases; average order value is $59.76.
• Clothing (44.7%) and Accessories (31.8%) generate about 77% of revenue.
• Spend per purchase is nearly uniform at about $60 across age, gender, subscription status, payment method and purchase frequency.
• Demand is spread evenly across seasons (Fall highest at 25.8%) and states.
• Discounts were used in 43% of purchases but did not raise order value ($59.28 with a discount vs $60.13 without).

Recommendations
• Focus inventory and marketing on Clothing and Accessories.
• Test whether discounts are worth their margin cost, since they did not increase spending.

Limitations and next steps
• Differences between most groups are small; statistical tests would show which are meaningful.
• The data has no cost or margin field, so discount profitability cannot be measured.
• Next steps: add a statistical test in Python or R and a margin analysis if cost data is available.
