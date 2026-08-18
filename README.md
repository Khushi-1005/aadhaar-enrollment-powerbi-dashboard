# Aadhaar Enrollment Analysis Dashboard

## About the Project

I created this Power BI dashboard to analyze Aadhaar enrollment data and understand how enrollment varies across different states, districts, pincodes, age groups, and time periods.

The main purpose of this project was to take the available enrollment data, clean and prepare it for analysis, and build an interactive dashboard that makes the important patterns easier to understand.

The dashboard is divided into three pages:

- Page 1 : Executive Overview
- Page 2 : Geographic Analysis
- Page 3 : Demographic Analysis


## Tools Used

- Power BI
- Power Query
- DAX
- Data Cleaning
- Data Visualization


## Dashboard Pages

### 1. Executive Overview

This page gives an overall view of the enrollment data.

It includes:

- Total enrollment
- Age-group enrollment
- Enrollment trend over time
- State-wise enrollment
- Top districts
- Age-group distribution
- Interactive filters

![Executive Overview](screenshots/page1-executive-overview.png)


### 2. Geographic Analysis

This page focuses on the geographic distribution of enrollment.

It includes:

- State-wise enrollment
- Geographic map
- Top 10 districts
- Bottom 10 districts
- Total states
- Total districts
- Dynamic top enrollment insights

![Geographic Analysis](screenshots/page2-geographic-analysis.png)


### 3. Demographic Analysis

This page focuses on enrollment across different age groups.

It includes:

- Enrollment by age group
- Age-group enrollment trend
- Age-group percentage share
- 0–5, 5–17 and 18+ enrollment analysis
- Interactive filtering

![Demographic Analysis](screenshots/page3-demographic-analysis.png)


## Data Preparation

Before creating the dashboard, I worked on preparing the data for analysis.

The main steps included:

- Checking and correcting data types
- Cleaning the dataset
- Transforming the required fields
- Creating measures using DAX
- Creating an age-group table for demographic analysis
- Preparing the data for interactive visualizations


## Dashboard Features :

### Interactive Slicers

The dashboard can be filtered using:

- Date Range
- State
- District
- Pincode

### KPI Cards

The dashboard contains KPI cards for important enrollment metrics such as:

- Total Enrollment
- Age-group Enrollment
- Total States
- Total Districts
- Top Enrollment State
- Top Enrollment District

### Visualizations

I used different Power BI visuals to analyze the data, including:

- Bar/Column Charts
- Line Charts
- Donut Chart
- KPI Cards
- Map
- Slicers


## Key Observations :

From the analysis, I observed that:

- The 0–5 age group has the largest share of enrollment.
- Enrollment differs significantly between states and districts.
- The top and bottom district analysis shows differences in enrollment levels across regions.
- The geographic view makes it easier to compare enrollment across states.
- The trend analysis helps understand how enrollment changes over time.


## What I Learned :

While working on this project, I improved my understanding of:

- Power BI dashboard development
- Power Query for data preparation
- DAX measures
- Data modeling
- Interactive slicers
- KPI creation
- Geographic visualization
- Demographic analysis
- Dashboard layout and design
- Presenting data-driven insights



## Project Files

```text
Aadhaar-Enrollment-PowerBI-Dashboard/
│
├── README.md
├── Aadhaar_Enrollment_Demographic_Intelligence.pbix
│
└── screenshots/
    ├── page1-executive-overview.png
    ├── page2-geographic-analysis.png
    └── page3-demographic-analysis.png


## Author

**Khushi Nichang**

**Aspiring Data Analyst**

Skills: SQL | Python | Excel | Power BI | Data Analytics