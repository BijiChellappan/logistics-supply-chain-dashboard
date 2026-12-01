# Logistics & Supply Chain Dashboard (Power BI)

An operations review for a German distributor with four warehouses. It shows where orders ship late or incomplete, where cash is tied up in stock, and which suppliers let the business down. The dashboard is built in Power BI from simulated SAP LE and SAP MM extracts.

![Overview page](images/01_overview.jpg)

## The business question
Service levels sit below target, and stock and supplier problems are spread across four sites. Which warehouse, category and supplier should operations fix first?

## Dataset
This is **synthetic data** for a fictional distributor. It is **not** real company data, and all supplier and customer names are fictional codes.
- **SAP LE outbound deliveries:** 24 monthly CSV files (Dec 2024 – Nov 2026), about 95,000 deliveries (VBELN, WERKS, WADAT, WADAT_IST, LFIMG…)
- **SAP MM extracts:** month-end stock (MARD), cycle counts (IKPF/ISEG) and purchase-order receipts (EKKO/EKPO/EKBE)
- **Operations data:** labour hours by pick zone, and supply-chain cost by cost element
- **Master data:** 4 DCs (Berlin, Hamburg, Leipzig, Dortmund), 5 categories, 200 SKUs, 20 suppliers, 240 customers
- **Documentation:** a data dictionary (SAP field, business name, SAP source) and KPI definitions are included in the Excel workbook

## How it was built
- **Power Query:** the monthly delivery CSVs are combined with "From Folder", so a new month is just a refresh. SAP field names are renamed to business names.
- **Data model:** a star schema. Six fact tables share Calendar, Plant and Category dimensions, plus Material, Supplier and Customer, through 23 one-to-many relationships.
- **DAX:** around 20 measures, including:
  - fulfilment and on-time dispatch
  - annualised inventory turnover
  - lines per labour hour
  - stock accuracy and supplier on-time
  - supply-chain cost
  - traffic-light colour measures
- **Interactivity:** Period, Warehouse and Category slicers are synced across all pages.

## Pages
| Page | What it shows |
|---|---|
| Overview | 7 KPIs, service levels by month, inventory mix, productivity, turnover, stock accuracy |
| Warehouses & Suppliers | On-time dispatch by warehouse, supplier on-time ranking, warehouse scorecard |
| Inventory & Stock | Month-end stock value by category, turnover heatmap (warehouse × category), top 10 SKUs by stock value |
| About the data | Sources, model, measure definitions and key findings |

## Key findings (Dec 2025 – Nov 2026)
- **Service:** fulfilment is 96.3% and on-time dispatch 94.6%, both below target. Dortmund is the weakest site (92.0% on time) and Leipzig the best (96.5%).
- **Stock accuracy:** 98.6% against a 99% target. Only Leipzig (99.5%) meets the target, and Dortmund is at 97.7%.
- **Productivity:** there is a 31% gap between Leipzig (123.6 lines per labour hour) and Dortmund (94.6).
- **Suppliers:** 93.1% are on time overall, but two Household suppliers deliver only 78–80% on time.
- **Inventory turnover:** Personal care (7.0×) and Household (8.0×) turn slowest, so they are the first place to look for ageing stock.
- **Seasonality:** service dips every winter (Dec–Feb) as volume peaks.

## Recommendations
1. Cycle-count fast-moving and high-value lines at Dortmund, instead of relying on the annual stock take.
2. Agree delivery windows and a weekly scorecard with the two weakest Household suppliers.
3. Set ageing-stock rules for slow categories, and add temporary pick labour from November.

## Files
| File | Description |
|---|---|
| `Logistics_SupplyChain_Dashboard.pbix` | Power BI report (open with Power BI Desktop, which is free) |
| `Logistics_SupplyChain_Dashboard.pdf` | All four pages as a PDF |
| `Logistics_SupplyChain_Data.zip` | The SAP LE delivery CSVs plus the SAP MM workbook with its data dictionary |
| `Logistics_Portfolio_Theme.json` | Power BI theme file |
| `images/` | Screenshots of each page |

To refresh the report on your own computer, unzip the data and update the folder path in Power Query (**Transform data → Data source settings**).

## Author
**Biji Chellappan**, Business & Data Analytics Professional
[LinkedIn](https://www.linkedin.com/in/biji-chellappan-801b0a24/) · [Portfolio](https://biji-sales-coordinator.netlify.app/)
