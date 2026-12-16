# Energy Operations | Power BI Dashboard

A business intelligence portfolio project focused on energy operations and maintenance performance. The dashboard brings operational data into one interactive report to help identify cost drivers, recurring faults, and outage trends.

![Energy Operations Dashboard showing maintenance costs, outages and faults](./energy-dashboard-preview.webp)

## Business questions

| Analysis area | Question |
| --- | --- |
| Station performance | Which stations have the highest maintenance costs? |
| Maintenance strategy | Which maintenance types cost the most overall? |
| Operational reliability | How do faults and outage hours change by month? |
| Regional performance | Which regions have the most recorded faults? |
| Asset management | Is higher asset age associated with higher maintenance costs? |

## Practice dataset and data quality

The original Excel practice workbook contains **1,808 raw operational records and 12 fields**, covering January–December 2025. It includes a data dictionary, a practice plan, and business questions. The fields cover station and region, energy generation and consumption, faults, outage hours, maintenance costs and types, asset age, and planned maintenance.

A review of the raw workbook identified:

| Data quality issue | Raw count |
| --- | ---: |
| Duplicate Record_ID occurrences beyond the first | 8 |
| Missing region values | 8 |
| Missing outage hours | 11 |
| Missing maintenance costs | 10 |
| Negative maintenance costs | 3 |

Station names also contain inconsistent capitalization and trailing spaces. These are raw-data audit observations, not the final cleaned dataset or dashboard KPI totals. The practice data should not be interpreted as actual utility-company performance.

## Analytical workflow

1. **Data preparation:** Cleaned and organized the data in Power Query, reviewing missing values and data quality.
2. **Data analysis:** Created DAX measures for key operational metrics and compared performance across stations, regions, and maintenance types.
3. **Data visualization:** Built interactive report visuals and filters for Region, Station, and Maintenance Type.
4. **Business interpretation:** Designed the report to support investigation of maintenance spending, reliability, and asset performance.

## Dashboard KPIs

- Total maintenance cost (SAR)
- Average maintenance cost (SAR)
- Recorded faults
- Total outage hours

The report also includes maintenance cost breakdowns by station and maintenance type, a monthly faults and outage hours chart, a regional fault comparison, and a scatter plot exploring asset age versus maintenance cost. Region, Station, and Maintenance Type slicers support interactive exploration, with a button to clear all slicers.

## Dashboard results | 2025

The following values are taken from the dashboard with all slicers set to **All**. Values shown in millions or thousands are rounded as displayed in Power BI.

| KPI | Dashboard value |
| --- | ---: |
| Total maintenance cost | SAR 8.89M |
| Average maintenance cost | SAR 4.94K |
| Total outage hours | 7.18K hours |
| Recorded faults | 4K |

### Key insights

- **Maintenance cost:** Corrective maintenance is the largest displayed cost category (SAR 3.4M), followed by preventive maintenance (SAR 3.0M), emergency maintenance (SAR 1.8M), and inspection (SAR 0.7M).
- **Regional reliability:** Among the displayed regions, Eastern has the most recorded faults (951), followed by Western (933), Central (890), and Northern (732).
- **Station performance:** Riyadh North and Jeddah lead the displayed station comparison at approximately SAR 1.22M each.
- **Monthly trends:** February has the highest displayed outage hours (701), while December has the highest displayed monthly fault count (325).
- **Asset age:** The scatter plot shows substantial maintenance-cost variation across asset ages; the displayed trend line is only slightly upward. This visual alone does not establish causation.

### Business recommendations

Prioritize investigation of corrective maintenance spending, review recurring faults in the Eastern region, and investigate the operational factors behind the February outage peak. Evaluate maintenance costs alongside asset condition and operating context before making replacement or maintenance decisions.

## Tools and skills

Power BI · Power Query · DAX · Excel · Data cleaning · KPI analysis · Data visualization

## Explore the dashboard

Download the [Power BI report (.pbix)](./Energy%20Operations%20Dashboard.pbix) and open it in Power BI Desktop. Use the filters to explore the report by region, station, and maintenance type.

[Download the Excel practice workbook](./energy_operations_practice_dataset.xlsx) to review the raw records, data dictionary, practice plan, and business questions.

## Author

Nouf Alrasheedi — Data Science portfolio project.
