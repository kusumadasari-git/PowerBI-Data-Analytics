# PowerBI-Data-Analytics
My Power BI dashboards and Data Analytics projects
# Integrated Manufacturing Production, Quality & Cost Dashboard

**Domain:** Manufacturing / Operations Analytics  **Tools:** Power BI, DAX, Excel/CSV (data source)

A single-page Power BI dashboard that brings **production, quality and cost** into one view, so a plant team can see how output affects defects, scrap and cost per unit, and which machines, shifts and products need attention.



---

## Problem statement

The manufacturing team used separate reports for production, quality and cost. That made it hard to:

- see how production output affects quality and cost
- find machines with high scrap and defects
- analyse trends across dates and shifts
- monitor energy use and resource utilisation
- make data-driven cost-control decisions

## Project goal

Build one integrated dashboard with end-to-end visibility into **production performance, quality efficiency, and cost and energy consumption**, using only the data already available in the dataset.

---

## Dataset

`Manufacturing_Dataset.csv` has **3,000 rows** (one production record per day) and 20 columns, covering **1 Jan 2020 to 18 Mar 2028**.

| Group | Columns |
|---|---|
| Identifiers | Production ID, Date, Product Type, Machine ID, Shift |
| Production | Units Produced, Production Time Hours, Production Volume Cubic Meters, Operator Count |
| Quality | Defects, Scrap Rate, Rework Hours, Quality Checks Failed |
| Cost and resources | Material Cost Per Unit, Labour Cost Per Hour, Energy Consumption kWh |
| Equipment and environment | Maintenance Hours, Down time Hours, Average Temperature C, Average Humidity Percent |

- **Product types (5):** Automotive, Appliances, Electronics, Furniture, Textiles
- **Machines:** 20 (IDs 1 to 20)
- **Shifts:** Day, Night, Swing

### Data preparation notes
- Dates are in `DD-MM-YYYY` format, so set the locale or format when importing.
- About 10% of rows are blank in `Defects` (299), `Maintenance Hours`, `Down time Hours` and `Rework Hours` (300 each). Blanks are not treated as zero.
- The `Production ID` column came through as date-like values in the CSV, so it is not used for analysis.
- Energy cost depends on an **Energy Rate** table (a slicer in the report), because the dataset only has kWh.

---

## KPI definitions

| KPI | Logic |
|---|---|
| Total Units | `SUM(Units Produced)` |
| Units Per Hour | `Units Produced / Production Time` |
| Defect % | `Total Defects / Total Units` |
| Scrap Rate % | `Average Scrap Rate` |
| Quality Checks Failed | `SUM(Quality Checks Failed)` |
| Material Cost | `Units Produced × Material Cost Per Unit` |
| Labour Cost | `Production Time × Labour Cost Per Hour` |
| Total Energy (kWh) | `SUM(Energy Consumption kWh)` |
| Cost Per Unit | `(Material + Labour + Energy cost) / Units Produced` |

---

## Dashboard layout

**Header:** title and slicers for Date, Shift, Machine, Product Type and Energy Rate.

**KPI cards:** Total Units, Defect %, Scrap Rate %, Cost Per Unit, Total Energy (kWh), Units Per Hour.

| Section | Visual | Fields |
|---|---|---|
| Production performance | Line chart | Units by month |
| | Bar chart | Units by machine |
| | Bar chart | Units by shift |
| Quality analysis | Column chart | Defects by machine |
| | Line chart | Defect % by month |
| | Donut chart | Scrap rate by machine |
| | Bar chart | Quality checks failed by machine |
| Cost and resource use | Clustered column | Material vs labour vs energy cost by product type |
| | Line chart | Energy consumption by month |
| | Bar chart | Cost per unit by machine |

### Data model

| Table | Role |
|---|---|
| `Prod` | Fact table (production records) |
| `Calendar` | Date dimension |
| `Energy Rate` | Energy rate selector |
| `_Measures` | All DAX measures |

---

## Key insights

Figures below come from the full dataset with no slicers applied. Cost per unit here is **material + labour only**, because energy cost depends on the selected energy rate.

**Overall**
- **375,113 units** produced across 3,000 production records.
- **Defect rate 3.32%** (12,459 defects) and **average scrap rate 3.03%**.
- **9.94 units per hour**, with **3,008 quality checks failed**.
- **899,686 kWh** used, about **2.40 kWh per unit**.
- Material cost is about **93%** of material + labour cost (11.33M vs 0.85M), so material price is the main cost lever.

**Machines**
- **Machine 1** is the top producer (22,619 units, 6.0% of output). **Machine 15** is the lowest (15,787 units).
- **Machine 15** also has the **highest defect rate (3.78%)** and the lowest units per hour (9.15), so it is the first candidate for investigation.
- Machines 16 and 19 follow at 3.69% defect rate. **Machine 2** has the lowest (2.88%).
- **Machine 2** has the lowest defects but the **highest cost per unit (35.08)**, while **Machine 7** has the lowest (29.87). A low defect rate alone does not mean a cheap machine.
- Fastest machines: **6** (10.90 units/hour), **12** and **9**.

**Shifts**
- **Swing** produces the most (127,772 units, 34.1%) and has the best rate (10.04 units/hour). **Day** is lowest (122,194 units).
- Defect rate is almost the same across shifts (3.28% to 3.35%), so quality does not depend on the shift.

**Products**
- **Automotive** has the highest output (82,557 units, 22.0%). **Electronics** has the lowest (69,722).
- **Furniture** has the highest cost per unit (33.68) and **Textiles** the lowest (31.19).
- **Electronics** has the highest scrap rate (3.12%) and the lowest speed (9.49 units/hour).

**Trends**
- Yearly output is steady at about 45.6K to 47.0K units. **2024** was the best year for speed (10.44 units/hour) and had the lowest defect rate (3.17%).
- Defect rate rose to about **3.44%** in 2025 and 2026, and units per hour dropped to **9.40** in 2026.
- **January** is the strongest month (34,765 units across all years) and **April** the weakest (29,441).
- 2028 holds only 78 days (to 18 March), so treat it as a partial year.

**Other**
- Scrap rate, rework hours, defects and downtime show almost no correlation with each other (all between -0.03 and 0.04), so no single driver explains quality loss in this data.

---

## Business value

- One source of truth for production, quality and cost
- Better visibility into quality losses
- Tighter control of energy and production cost
- Faster root-cause analysis by machine, shift and product
- Supports continuous improvement work



---

## How to use

1. Clone or download this repository.
2. Open `Manufacturing_dashboard.pbix` in **Power BI Desktop** (a recent version, as the file uses the newer PBIR format).
3. If prompted, point the data source to `data/Manufacturing_Dataset.csv` and refresh.
4. Use the slicers to filter every visual by date, shift, machine, product type or energy rate.



