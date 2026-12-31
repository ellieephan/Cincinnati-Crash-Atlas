# Cincinnati Crash Atlas

**Yen (Ellie) Phan · Neighborhood Safety Group · University of Cincinnati**

Where do reported crashes concentrate in Cincinnati, and how does the collision mix change across neighborhoods?

[Interactive map](https://ellieephan.github.io/Cincinnati-Crash-Atlas/) · [Case study](https://ellieephan.github.io/Cincinnati-Crash-Atlas/report.html) · [Download aggregate data](crash_summary.csv)

[![Where crashes cluster — 8,257 Westwood reports](overview.svg)](https://ellieephan.github.io/Retail-Margin-Lab/studio.html#Cincinnati)

**[Explore all seven dashboards](https://ellieephan.github.io/Retail-Margin-Lab/studio.html#Cincinnati)** · Expand any comparison below to stay on GitHub.

<details>
<summary><b>Westwood</b> · 8,257 Westwood reports</summary>

Collision | Reports | Local share | City share
--- | ---: | ---: | ---:
Rear-end | 2273 | 27.5% | 25.2%
Angle | 2184 | 26.5% | 25.7%
Not two moving vehicles | 1809 | 21.9% | 21.9%
Sideswipe | 1137 | 13.8% | 18.5%
Backing | 360 | 4.4% | 3.7%
Other | 257 | 3.1% | 2.8%
Head-on | 189 | 2.3% | 1.8%
Rear-to-rear | 48 | 0.6% | 0.4%

2015–2020 • 103,188 mapped reports. Counts do not account for traffic volume.

</details>

<details>
<summary><b>Downtown</b> · 7,140 Downtown reports</summary>

Collision | Reports | Local share | City share
--- | ---: | ---: | ---:
Angle | 1921 | 26.9% | 25.7%
Rear-end | 1672 | 23.4% | 25.2%
Sideswipe | 1670 | 23.4% | 18.5%
Not two moving vehicles | 1429 | 20.0% | 21.9%
Backing | 253 | 3.5% | 3.7%
Other | 138 | 1.9% | 2.8%
Head-on | 42 | 0.6% | 1.8%
Rear-to-rear | 15 | 0.2% | 0.4%

2015–2020 • 103,188 mapped reports. Counts do not account for traffic volume.

</details>

<details>
<summary><b>Avondale</b> · 5,242 Avondale reports</summary>

Collision | Reports | Local share | City share
--- | ---: | ---: | ---:
Angle | 1545 | 29.5% | 25.7%
Rear-end | 1403 | 26.8% | 25.2%
Sideswipe | 962 | 18.4% | 18.5%
Not two moving vehicles | 905 | 17.3% | 21.9%
Backing | 191 | 3.6% | 3.7%
Other | 121 | 2.3% | 2.8%
Head-on | 96 | 1.8% | 1.8%
Rear-to-rear | 19 | 0.4% | 0.4%

2015–2020 • 103,188 mapped reports. Counts do not account for traffic volume.

</details>

<details>
<summary><b>CUF</b> · 5,233 CUF reports</summary>

Collision | Reports | Local share | City share
--- | ---: | ---: | ---:
Angle | 1471 | 28.1% | 25.7%
Not two moving vehicles | 1159 | 22.1% | 21.9%
Rear-end | 1148 | 21.9% | 25.2%
Sideswipe | 932 | 17.8% | 18.5%
Backing | 213 | 4.1% | 3.7%
Other | 206 | 3.9% | 2.8%
Head-on | 86 | 1.6% | 1.8%
Rear-to-rear | 18 | 0.3% | 0.4%

2015–2020 • 103,188 mapped reports. Counts do not account for traffic volume.

</details>

<details>
<summary><b>East Price Hill</b> · 4,477 East Price Hill reports</summary>

Collision | Reports | Local share | City share
--- | ---: | ---: | ---:
Not two moving vehicles | 1297 | 29.0% | 21.9%
Angle | 1160 | 25.9% | 25.7%
Sideswipe | 855 | 19.1% | 18.5%
Rear-end | 718 | 16.0% | 25.2%
Backing | 186 | 4.2% | 3.7%
Other | 125 | 2.8% | 2.8%
Head-on | 122 | 2.7% | 1.8%
Rear-to-rear | 14 | 0.3% | 0.4%

2015–2020 • 103,188 mapped reports. Counts do not account for traffic volume.

</details>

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
