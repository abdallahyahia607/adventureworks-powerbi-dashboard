# AdventureWorks Sales Dashboard

A Business Intelligence solution analysing AdventureWorks' reseller and internet sales to support decisions on global expansion. Individual university assignment.

**Tools:** SQL Server Management Studio, SQL Server Analysis Services (SSAS), MDX, Power BI

## Approach
- Followed the CRISP-DM methodology
- Used the AdventureWorksDW2019 sample data warehouse
- Built a multidimensional cube with 2 fact tables and 9 dimension tables
- Wrote MDX calculations for total sales, profit margins, channel share, discount ratio, year-over-year growth and top product line

## Dashboards

### Overall Sales Performance
![Overall Sales Performance](Images/sales-performance.png)

### Market Trends and Customer Preferences
![Market Trends and Customer Preferences](Images/market-trends-and-customer-preferences.png)

## Key Insights
- Resellers generated about $80M of roughly $110M total sales (73%).
- Internet sales rose from $5.8M in 2022 to $16.4M in 2023.
- The United States was the largest market, at about $63M across both channels.
- Internet sales exceeded reseller sales in Australia and Germany.
- Road, mountain and touring bikes brought in about $95M.
- About 93% of sales had no discount.

*2020 and 2024 contain only partial data.*

## Recommendations
- Invest in e-commerce while maintaining reseller growth.
- Tailor channel strategy to each country.
- Bundle accessories with bikes.
- Focus promotions on volume discounts and review weak ones.

## Files
- [Dashboard PDF](Adventure%20Works.pdf): view without Power BI
- [Power BI file](Adventure%20Works.pbix): requires Power BI Desktop. It may not refresh, as the original SSAS cube is not included.

## Contact
Abdallah Yahia | https://www.linkedin.com/in/abdallahyahia/ | abdallahyahia521@gmail.com