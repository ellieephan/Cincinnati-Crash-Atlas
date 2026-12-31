# Cincinnati Crash Atlas

**Yen (Ellie) Phan · Neighborhood Safety Group · University of Cincinnati**

Where do reported crashes concentrate in Cincinnati, and how does the collision mix change across neighborhoods?

[Interactive map](https://ellieephan.github.io/Cincinnati-Crash-Atlas/) · [Case study](https://ellieephan.github.io/Cincinnati-Crash-Atlas/report.html) · [Download aggregate data](crash_summary.csv)

![Neighborhood map and five largest reported crash counts](preview.svg)

## What the map shows

Westwood recorded 8,257 mapped crashes and Downtown recorded 7,140. Rear-end crashes led in Westwood (2,273), while angle crashes led Downtown (1,921). Downtown had 1,670 sideswipes, almost exactly as many as its 1,672 rear-end crashes.

The busiest four-hour window was 4–8 PM, with 27,778 reports (26.9%). Of all mapped reports, 22,681 involved wet roads and 15,414 occurred in rain. Wet pavement and rain are separate fields and can overlap.

Compare rear-end patterns in Westwood with angle and sideswipe patterns Downtown. Before ranking sites for review, obtain traffic counts for the same periods and check whether unmatched reports cluster near neighborhood boundaries.

## My role

I worked on KNIME data preparation, dashboard design and interactive filters for the Neighborhood Safety Group. This web edition rebuilds the team’s Tableau and KNIME visualization plan using the supplied CPD crash extract and Cincinnati SNA 2020 boundaries.

## Data and limitations

The two Excel exports match row for row on nine shared fields. I used the export with coordinates once. Its 258,672 rows represent 133,873 distinct INSTANCEID values. I retained one row per ID and selected 2015–2020 by crash date, giving 106,403 reports. A point-in-polygon join matched 103,188 reports to 50 statistical neighborhoods. The map excludes 3,215 unmatched reports. All years use the same 2020 boundaries.

These are counts of recorded crashes, not risk per trip. Traffic volumes, road length and reporting practices can affect comparisons. The 2020 total was 14,691 versus 17,254 in 2019. The extract alone cannot explain that difference.

## Using the files

Open index.html in a browser. Choose a neighborhood by map or dropdown. Year, weather and lighting update the citywide comparison and local charts.

The CSV contains one row per observed area, year, weather and lighting combination. Sum reports for totals. Columns starting with hour, crash and road are separate breakdowns of the same reports. Do not add them across families. Hour values mark the beginning of four-hour windows. Exact coordinates and person-level data are excluded.
