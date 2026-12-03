# Student-Enrollment-Course-Analytics-Dashboard (Interactive Dashboard creation using Microsoft Power BI)

![Dashboard Preview](./screenshot.png)

## Project Objective
The objective of this project is to build an interactive Power BI dashboard analyzing student enrollments, course fee revenue, certification completion, and student demographics so training administrators and stakeholders can understand enrollment patterns, top-performing courses, and learner segments to plan future batches and grow admissions.

## Dataset used
* `**student-enrollment-data.xlsx`** — Excel dataset containing student demographic/personal details, city/location, course enrollments, fee amounts, and certification status.
* `Student Enrollment and Course Analytics.pbix` — Power BI report, data model, and interactive dashboard visuals connected to the dataset.

## Questions (KPIs)
* What is the total fee revenue collected and total number of enrolled students?
* Which courses generate the highest total fees?
* How do student course enrollments vary across months throughout the year?
* How many enrolled students are certified (`certifyCountYes`) relative to total students?
* What is the distribution of course enrollments across student age groups?
* How do metrics change when filtered dynamically by Year, City, and Course?

## Dashboard Interaction
* Use the top filter dropdowns (**Year**, **City**, and **Course**) to dynamically filter KPI cards, charts, and breakdowns across the report.
* Hover over or click visual elements (course bars, monthly columns, gauge segments, or age-group donut slices) to inspect exact values and proportions.

## Process
* Inspected and prepared the student personal and enrollment data (`student-enrollment-data.xlsx`) for reporting and aggregation.
* Modeled the dataset in Power BI (`Student Enrollment and Course Analytics.pbix`) to support total fee revenue, student count, certification count, monthly enrollment counts, and age-group distributions.
* Built interactive visuals—including KPI cards, dropdown slicers, a horizontal bar chart of fees by course, a column chart of enrollments by month, a gauge chart for `certifyCountYes`, and a donut chart by age group.

## Project Insight
* Total fee revenue stands at **₹ 6,878K** across **772** total students, with **504** students certified (~65.3%).
* Creative and 3D/design courses lead fee revenue—**DaVinci Resolve (₹ 1,400K)**, **Adobe After Effects (₹ 1,188K)**, and **Autodesk 3Ds Max (₹ 1,175K)**—followed by computer/office and accounting courses such as **DCA (₹ 846K)**, **MS Excel (₹ 781K)**, **Tally ERP (₹ 650K)**, **CCA (₹ 552K)**, and **WordPress (₹ 286K)**.
* Enrollments peak in **November (116)** and **April (91)** and drop lowest in **February (13)**.
* Learners aged **21 to 29** represent the largest share of enrollments at **402 (52.07%)**, followed by **32 to 39** at **260 (33.68%)**, **41 to 44** at **76 (9.84%)**, and **Below 20** at **34 (4.4%)**.

## Final Conclusion
To grow enrollments and fee revenue, focus promotional efforts on the core **21–29** and **32–39** age groups—which together account for over 85% of enrollments—while highlighting high-demand creative/design programs (**DaVinci Resolve**, **Adobe After Effects**, and **Autodesk 3Ds Max**) ahead of peak enrollment windows like April and November, and running targeted outreach to lift slower months such as February.
