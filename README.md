# Mock-finance-data-power-bi
Financial dashboard from a dummy shop where I used false data and practiced some of data visualization skills.
# Sales & Profitability Dashboard – Power BI

![Dashboard preview](images/dashboard-preview.png)

## View the Dashboard

[Open the report in Power BI](https://app.powerbi.com/groups/me/reports/3c7f231e-2138-458b-8d2c-1f6f884ae7a7/9d7f54cb876c606d8587?experience=power-bi)

> If the link asks you to sign in, download the `.pbix` file from this repository and open it with [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free).

---

## Project Objective

Build an interactive Power BI dashboard to practice data cleaning, data modeling and visual storytelling, analyzing sales, costs and profitability of a retail business from 2011 to 2014.

## Data

- **Source:** Mock (simulated) dataset created for practice. It contains no real or confidential information.
- **Content:** Orders of office products with information on sales, cost of goods sold (COGS), profit, customers, cities, product sub-categories and ship modes.
- **Files in this repository:** the dataset and the `.pbix` dashboard file.

## Tools

- Power BI Desktop (Power Query for data cleaning)

## Dashboard Features

- **Year selector (2011–2014):** buttons to change the analysis period.
- **KPI cards:** Sales, COGS, Profit and Profit margin, each compared with the previous year.
- **Filters (slicers):** City, Sub-Category, Customer Name and Ship Mode.
- **Navigation with bookmarks:** buttons to switch between the *Categories*, *Clients*, *Location* and *Shipments* views.
- **Charts:** Number of orders by Ship Mode (pie chart), Top 10 products by number of orders and Top 10 products by sales.

## Process

1. **Data cleaning (Power Query):** Cleaned and transformed the raw data to prepare it for analysis.
2. **Dashboard design:** Built the KPI cards, charts and filters, with a consistent layout.
3. **Interactivity:** Added slicers and bookmarks so the user can explore the data by period, location, customer and shipping method.

## Key Insights (2014 vs. 2013)

*These findings come from simulated data and describe what the dashboard shows, not real-world results.*

- **Growth:** Sales reached $83,088 (+37.46% vs. 2013) and profit reached $9,202 (+25.73%).
- **Margin:** Costs grew faster than sales (COGS up about 39%), so the profit margin fell to 11.08%, down from about 12.1% in 2013.
- **Shipping:** The Economy ship mode accounts for about 60% of orders (1,562 of 2,613), followed by Economy Plus (520), Priority (393) and Immediate (138).
- **Products:** The Eldon File Cart leads both rankings, with 10 orders and $4,876 in sales, followed in sales by the Rogers Lockers ($3,497).

## How to Use

1. Download the `.pbix` file from this repository.
2. Open it with Power BI Desktop.
3. Choose a year, use the filters and click the navigation buttons to explore each view.

## Author

**Juan Antonio Moreno Sanchez** – Ingeniero Financiero | Data Analyst
[GitHub](https://github.com/JuanMosa) · morsanjuan@gmail.com
