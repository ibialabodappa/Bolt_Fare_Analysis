
# Bolt Fare Pricing and Driver Earnings in Port Harcourt

A data analytics case study investigating why Bolt drivers in Port Harcourt charge above the app's quoted fare, and why Bolt has not revised its in-app pricing for the Nigerian market. The analysis uses 116 real Bolt trips on the **Rukpokwu/SARS Road → University of Port Harcourt (UNIPORT)** route.

**Programme:** Harvoxx Tech Hub, Data Analytics Accelerator Program
**Tools:** Microsoft Excel (PivotTables, Data Analysis ToolPak, Regression, Correlation, Slicers)

## Overview

Many Bolt drivers in Nigeria negotiate a higher fare than the one quoted on the app, especially since the removal of the fuel subsidy. This project uses real trip data to answer three questions:

1. Why do drivers charge more than the Bolt app's quoted fare?
2. Does fuel cost meaningfully explain what a driver takes home per ride?
3. Why has Bolt not adjusted its fare structure despite rising costs?

## Objectives

- Find out why drivers charge above the app fare
- Test whether estimated fuel cost explains driver take-home earnings
- Identify the time of day and vehicle types that generate the most revenue
- Test whether a driver's completed ride count affects the fare Bolt quotes
- Build an interactive Excel dashboard for technical and non-technical audiences
- Recommend practical changes for Bolt and similar platforms

## Dataset

- **Source:** 116 real Bolt trips collected directly from ride activity in Port Harcourt
- **Time bands:** 7:00–9:00 a.m., 12:00–2:00 p.m., 5:00–9:00 p.m., and 9:00 p.m. onward

| Category | Fields |
|---|---|
| Trip details | Date and time, pickup, destination, time-of-day range |
| Vehicle details | Plate number, vehicle model, distance travelled |
| Fare details | Bolt app fare, driver-negotiated fare, driver take-home after Bolt's 25% commission |
| Driver activity | Number of rides completed by the driver |
| Fuel details | Fuel price per litre, vehicle fuel efficiency range (km/L, low and high) |
| Derived fields | Estimated low and high fuel cost per trip |

The **low (worst-case) fuel efficiency** estimate was used throughout, giving a conservative, upper-bound view of fuel cost.

## Data Cleaning and Preparation

- **Outlier treatment:** distances that looked inconsistent with the route (likely manual entry errors) were checked and corrected using Google Maps
- **Feature engineering:** driver take-home after the 25% commission, fuel efficiency ranges, estimated fuel used, and low and high fuel cost per trip
- **Categorical handling:** vehicle type and time-of-day range were standardised and grouped for reliable comparison

## Analytical Approach

- **PivotTables and PivotCharts** to summarise revenue by time of day and vehicle type
- **Correlation analysis and multiple linear regression** (Data Analysis ToolPak) on fare, distance, fuel cost and take-home earnings
- **Scatter plots with trendlines** to test relationships between key variables
- **Conditional formatting** to build a correlation heatmap
- **Interactive dashboard** with slicers for time range, vehicle type and fuel efficiency (km/L)

## Key Findings

| # | Question | Finding |
|---|---|---|
| 1 | Which time of day earns the most? | Revenue peaks in the evening and night periods, followed by the 7:00–9:00 a.m. rush, matching peak commuting times |
| 2 | Which vehicles earn the most? | Toyota models dominate the sample. Bolt's fare is not vehicle-specific, so this likely reflects how common these cars are among drivers |
| 3 | How do fare and fuel cost compare by time range? | The gap between fare and fuel cost changes through the day, so a one-size-fits-all price does not adjust to traffic, distance or demand |
| 4 | Does ride count affect the fare? | No. The relationship is essentially zero (R² ≈ 2E-08), so Bolt does not reward driver experience or loyalty |
| 5 | Why do drivers choose certain vehicles? | Toyota Corolla and Camry balance low fuel consumption, affordable maintenance and easy access to spare parts |
| 6 | Does fuel cost explain driver earnings? | Only weakly. **R² = 0.258**, so fuel cost explains about 26% of take-home variation, and it was not statistically significant (p = 0.452) |

**Dashboard averages (full sample):**

| Metric | Value |
|---|---|
| Average Bolt fare | ₦3,744 |
| Average negotiated fare | ₦6,541 |
| Average estimated fuel cost | ₦2,890 |
| Average distance | 15.66 km |
| Average vehicle efficiency | 7.69 km/L |

## Visualisations
### Revenue by time of day
![Revenue by time of day](bolt_chart1.png)
### Revenue by vehicle model
![Revenue by vehicle model](bolt_chart2.png)
### Fare vs fuel cost by time range
![Fare vs fuel cost by time range](bolt_chart3.png)
### [Rides completed vs Bolt fare
![Rides completed vs Bolt fare](bolt_chart4.png)
### Vehicle type vs fare and fuel cost
![Vehicle type vs fare and fuel cost](bolt_chart5.png)
### Estimated fuel cost vs driver take-home
![Estimated fuel cost vs driver take-home](bolt_chart6.png)

### Interactive Dashboard

![Interactive Excel dashboard](bolt_dashbord.png)

## Interpretation

Fuel cost alone does not strongly predict what a driver takes home. This suggests Bolt's fare model, like the fuel estimate used in this study, may rely on generalised or manufacturer-stated efficiency figures rather than real day-to-day pressures: fuel price swings, government policy, heavy traffic and poor road conditions. Many drivers feel the app fare does not cover their costs, so they negotiate directly with passengers. This creates inconsistent pricing and risks driver retention.

> This is an informed inference. Bolt's internal pricing methodology is proprietary and cannot be verified directly.

## Recommendations

- Add a structured **driver feedback system** covering fuel price, traffic and trip difficulty, not only passenger ratings
- **Review the fare algorithm at regular intervals** (for example, every six months), especially after fuel policy changes such as the subsidy removal
- Use **localised, real-world fuel and operating cost data** instead of manufacturer-stated efficiency figures
- Introduce a **loyalty or reward system** for drivers with a strong ride history

## Limitations and Next Steps

- **Fuel cost is an estimate, not a recorded value.** It uses public efficiency ratings under a worst-case assumption, which may have inflated costs uniformly and hidden differences between vehicles. Driver-reported or metered fuel data would improve this.
- **Small sample and single route.** 116 trips across about 100 vehicle models means some vehicle types have very few records, and findings should be validated in other Nigerian cities.
- **Next steps:** collect driver-reported cost data across several cities and test the pattern on more routes.

## Repository Structure

```
├── data/                  # Cleaned dataset (CSV)
├── excel/                 # Excel workbook with PivotTables and dashboard
├── images/                # Charts and dashboard screenshots
├── report/                # Full technical report (PDF)
└── README.md
```

## References

- Guardian Nigeria (2025). Bolt, Uber drivers groan over 25 per cent commission. https://guardian.ng/features/executive-motoring/bolt-uber-drivers-groan-over-25-per-cent-commission/
- WeeTracker (2026). Nigeria's e-hailing drivers are taking 'offline trips' to dodge fees amid rising unease. https://weetracker.com/2026/05/14/e-hailing-offline-trips-lagos-nigeria-cash-rides/
- Guardian Nigeria (2025). Impact of fuel subsidy removal on Nigeria's economy. https://guardian.ng/opinion/impact-of-fuel-subsidy-removal-on-nigerias-economy/
- BusinessDay NG (2024). How high fuel costs hindered transport sector growth in 2023. https://businessday.ng/transport/article/how-high-fuel-costs-hindered-transport-sector-growth-in-2023/

## Contact

**Ibialabo Dappa**: Data Analyst | Data Scientist
Email: ibialabodappa@gmail.com
LinkedIn: _add link_ | GitHub: _add link_
