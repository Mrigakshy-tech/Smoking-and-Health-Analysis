# Smoking and Health Analysis Dashboard

An interactive healthcare analytics dashboard developed using
**Microsoft Power BI**. The project explores patient
demographics, smoking patterns, blood pressure risk categories,
cholesterol levels, and recorded health conditions.

## Project Overview

The dashboard brings key patient and smoking-related information
together using KPI cards, DAX calculated columns, charts, and
interactive slicers. It is intended for exploratory analysis of the
dataset.

## Project Objectives

- Analyze the total number of patients and current smokers.
- Identify patients with a recorded organ category and recorded health
  condition.
- Create DAX calculated columns for age groups and blood pressure risk
  categories.
- Explore cigarette consumption by smoking status.
- Analyze the distribution of recorded health conditions across organ
  categories.
- Compare average cholesterol across blood pressure risk categories.
- Examine current smokers across age groups.
- Explore recorded health conditions across estimated smoking exposure
  levels.

## Tools and Technologies

- Microsoft Power BI Desktop
- Power Query
- DAX (Data Analysis Expressions)
- CSV dataset

## Dashboard KPIs

The dashboard includes these key performance indicators:

---

KPI Description

---

Total Patients Total number of patient records

Current Smokers Number of patients classified as
current smokers

Patients with Recorded Organ Number of patients with a recorded
organ category

Patients with Health Condition Number of patients with a recorded
health condition

---

## DAX Calculated Columns

### Age Group

Patients are categorized into the following age groups:

- 18--29
- 30--44
- 45--59
- 60+

### BP Risk Category

Patients are grouped into blood pressure risk categories:

- Lower Range
- Elevated
- High

The exact category assignment follows the DAX conditions implemented in
the Power BI report.

## Dashboard Visualizations

1.  Average Cigarettes Consumed per Day by Smoking Status
2.  Organ-wise Health Condition Distribution
3.  Smoking Status Distribution
4.  Average Cholesterol Across BP Risk Categories
5.  Current Smokers Across Age Groups
6.  Health Conditions Across Smoking Exposure Levels

## Interactive Features

The report includes slicers for exploring subsets of the data,
including:

- Gender
- Region
- Smoking Status
- Age Group
- Diagnosed Organ
- Diagnosis Date

Selecting slicer values filters the dashboard visuals to support
interactive analysis.

## Repository Structure

```text
Smoking-and-Health-Analysis/
│
├── README.md
├── dataset/
│   └── Smoking_Health_Data.csv
├── powerbi/
│   └── Smoking_and_Health_Analysis.pbix
├── screenshots/
│   ├── dashboard.png
│   └── dashboard.pdf
└── documentation/
    └── project_details.md
```

> The filenames above are suggested names. If your actual files use
> different names, update the repository structure and references
> accordingly.

## How to View the Dashboard

1.  Clone or download this repository.
2.  Open `powerbi/Smoking_and_Health_Analysis.pbix` in Microsoft Power
    BI Desktop.
3.  If Power BI cannot locate the source CSV, update the file path in
    the data source settings or Power Query.
4.  Refresh the data.
5.  Use the dashboard visuals and slicers to explore the dataset.

You can also view the exported dashboard PDF in the `screenshots/`
folder.

## Project Documentation

Additional project information is available in
[`documentation/project_details.md`](documentation/project_details.md).

## Limitations and Responsible Use

- The analysis is limited to the fields and records available in the
  supplied dataset.
- The dashboard is intended for educational and exploratory analysis.
  It does not provide medical advice or establish medical diagnoses.
- Observed patterns or associations do not prove that smoking causes a
  particular health condition.

## Author

**\[Mrigakshy Kalita\]**

## Acknowledgement

This project was developed as a healthcare, using Microsoft Power BI.
