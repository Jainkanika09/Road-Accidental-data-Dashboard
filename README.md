# 🚦 Road Accident Analysis | Executive-Level Power BI Dashboard

### Transforming Road Accident Data into Actionable Road Safety Intelligence

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Data Analytics](https://img.shields.io/badge/Data%20Analytics-Insights-blue?style=for-the-badge)
![Excel](https://img.shields.io/badge/Data%20Source-Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Domain](https://img.shields.io/badge/Domain-Road%20Safety-orange?style=for-the-badge)

---

## 📌 Executive Overview

Road accidents are a significant public safety challenge. Understanding accident patterns, casualty distribution, road conditions, vehicle categories, and environmental factors is essential for developing effective road safety strategies.

This project presents an **interactive Road Accident Analysis Dashboard developed using Microsoft Power BI**, designed to transform raw accident records into meaningful insights and executive-level intelligence.

The dashboard analyzes accident trends across multiple dimensions, including:

- Accident frequency and casualty distribution.
- Vehicle categories and their contribution to casualties.
- Speed limits and accident-related casualties.
- Road types and accident severity.
- Weather and lighting conditions.
- Road surface conditions and carriageway hazards.
- Urban versus rural accident patterns.
- Time-based accident trends.

The objective is not just to report historical numbers, but to help stakeholders identify high-risk conditions, understand patterns, prioritize interventions, and support data-driven road safety decisions.

---

## 🎯 Business Objectives

The project addresses the following analytical questions:

1. How many road accidents occurred during the selected reporting period?
2. What is the total number of casualties and vehicles involved?
3. Which vehicle categories contribute the highest number of casualties?
4. Which speed limits are associated with the highest casualty numbers?
5. Which road types account for the largest share of casualties?
6. How does accident severity vary across different road types?
7. How do weather and lighting conditions relate to casualties?
8. What differences exist between urban and rural accident patterns?
9. How can road safety authorities identify areas requiring preventive interventions?

**Business Goal:** Convert accident data into actionable intelligence that supports road safety planning, risk assessment, and resource allocation.

---

## 📊 Project at a Glance

| Project Attribute | Details |
|---|---|
| Project Name | Road Accident Analysis |
| Domain | Transportation & Public Safety Analytics |
| BI Platform | Microsoft Power BI |
| Data Source | Excel |
| Dataset Records | 307,973 |
| Total Columns | 19 |
| Reporting Period | January 2021 – December 2022 |
| Dashboard Period | 01 January 2021 – 24 December 2022 |
| Primary Focus | Accidents, Casualties & Road Safety |
| Dashboard Type | Interactive Executive Dashboard |

### Executive KPI Snapshot

The following figures represent the dashboard's selected reporting period.

| KPI | Dashboard Result |
|---|---:|
| Total Accidents | 307K |
| Total Casualties | 416K |
| Total Vehicles | 561K |
| Average Accidents per Day | 424 |

*Note: Dashboard values are displayed in rounded format.*

---

## 🖥️ Dashboard Preview

![Road Accident Analysis Dashboard](assets/road-accident-dashboard.png)

*Executive dashboard showcasing road accident KPIs, casualty trends, vehicle categories, road conditions, and accident severity.*

---

## 📈 Dashboard Components & Analytical Capabilities

### 1. Executive KPI Cards

Provides an immediate overview of road safety performance.

- Average Accidents per Day
- Total Casualties
- Total Vehicles
- Total Accidents
- Highest Casualties by Vehicle Type

**Business Value:** Enables management and decision-makers to understand the overall accident situation without navigating through multiple reports.

### 2. Casualties by Speed Limit

Analyzes casualty distribution across different speed-limit categories.

**Key observation:**
- The 30 mph speed-limit category represents the highest casualty volume.
- The 60 mph category is another significant contributor.
- Other speed-limit categories provide additional insights into casualty distribution.

**Business Value:** Helps identify speed-limit categories that warrant further investigation and targeted road safety assessments.

### 3. Casualties by Road Type

Analyzes the distribution of casualties across road infrastructure categories.

**Key observation:**
- Single carriageways account for approximately 74.12% of casualties in the displayed dashboard.
- Dual carriageways contribute approximately 16.1%.
- Roundabouts and other road categories contribute smaller proportions.

**Business Value:** Supports prioritization of road infrastructure assessments, engineering improvements, and targeted safety interventions.

### 4. Accident Severity by Road Type

Compares accident severity across different road categories.

The dashboard includes:

- Single carriageway
- Dual carriageway
- Roundabout
- One-way street
- Slip road

**Business Value:** Helps stakeholders investigate which road categories are associated with higher accident severity and where additional safety assessments may be required.

### 5. Casualties by Vehicle Type

Examines the contribution of different vehicle categories to casualty numbers.

Vehicle categories include:

- Cars
- Motorcycles
- Buses and coaches
- Goods vehicles
- Taxis and private hire vehicles
- Other vehicle categories

**Key observation:** Cars account for the largest casualty volume in the displayed dashboard.

**Business Value:** Helps identify vehicle categories requiring focused safety awareness, risk analysis, and preventive measures.

### 6. Weather Conditions Analysis

Evaluates casualties across different weather conditions:

- Fine weather with and without high winds
- Rain with and without high winds
- Snow
- Fog or mist
- Other weather conditions

**Business Value:** Supports investigation of environmental risk factors and weather-related road safety patterns.

### 7. Road Surface Conditions

Examines casualty distribution across:

- Dry roads
- Wet or damp roads
- Frost or ice
- Snow
- Flooded roads

**Business Value:** Helps identify road-surface conditions that deserve further investigation and infrastructure maintenance attention.

### 8. Light Conditions Analysis

Analyzes casualties across daylight and different darkness categories.

**Business Value:** Helps stakeholders investigate visibility-related patterns and evaluate the need for lighting and visibility improvements.

### 9. Urban vs Rural Analysis

Provides an interactive comparison between urban and rural accident environments.

**Business Value:** Enables stakeholders to investigate differences in accident patterns and prioritize location-specific safety initiatives.

---

## 🎛️ Interactive Dashboard Features

The dashboard incorporates interactive filtering capabilities to support detailed exploration.

**Available slicers and filters:**

- Carriageway Hazards
- Vehicle Type
- Light Conditions
- Road Surface Conditions
- Accident Index
- Accident Date Range

**Interactive elements:**

- Date range selection.
- Urban and rural comparison buttons.
- Dynamic KPI cards.
- Cross-filtering between visualizations.
- Category-based filtering.
- Interactive chart selections.

These features allow users to move from high-level reporting to detailed analytical investigation.

---

## 🗂️ Dataset Structure

The project uses an accident dataset containing **307,973 records and 19 columns**.

### Data Dictionary

| Column | Description |
|---|---|
| Accident_Index | Unique accident identifier |
| Accident Date | Date of accident |
| Day_of_Week | Day when the accident occurred |
| Junction_Control | Type of junction control |
| Junction_Detail | Junction configuration |
| Accident_Severity | Accident severity classification |
| Light_Conditions | Lighting conditions |
| Local_Authority_(District) | Local authority district |
| Carriageway_Hazards | Hazards affecting the carriageway |
| Number_of_Casualties | Number of casualties |
| Number_of_Vehicles | Vehicles involved |
| Police_Force | Police force associated with the accident |
| Road_Surface_Conditions | Road surface condition |
| Road_Type | Type of road |
| Speed_limit | Applicable speed limit |
| Time | Accident occurrence time |
| Urban_or_Rural_Area | Urban or rural classification |
| Weather_Conditions | Weather at the time of accident |
| Vehicle_Type | Vehicle category |

---

## 🧠 Analytical Approach

The project follows a structured data analytics workflow.

### Phase 1: Data Understanding

- Examined dataset structure and column definitions.
- Identified numerical and categorical variables.
- Reviewed accident dates and reporting periods.
- Evaluated key analytical dimensions.

### Phase 2: Data Preparation

- Reviewed missing and blank values.
- Examined date and time fields.
- Checked numerical data types.
- Prepared fields for analytical reporting.
- Organized data for meaningful visual comparisons.

### Phase 3: Data Modeling & Calculations

Designed analytical calculations around core performance indicators:

- Total Accidents
- Total Casualties
- Total Vehicles
- Average Accidents per Day
- Average Casualties per Accident
- Average Vehicles per Accident
- Casualties by Vehicle Type
- Casualties by Road Type
- Accident Severity Distribution
- Casualties by Speed Limit

### Phase 4: Dashboard Development

Developed interactive visualizations to communicate key findings through:

- KPI Cards
- Line Charts
- Pie Charts
- Horizontal Bar Charts
- Interactive Slicers
- Date Range Filters
- Urban/Rural Selection

### Phase 5: Business Interpretation

Translated analytical findings into meaningful observations that can support road safety investigations and strategic decision-making.

---

## 💡 Key Business Insights

Based on the displayed dashboard:

| Analytical Area | Key Finding | Business Implication |
|---|---|---|
| Road Type | Single carriageway contributes approximately 74.12% of casualties | Prioritize investigation of single-carriageway safety |
| Speed Limit | 30 mph category has the highest casualty volume | Investigate speed-related risk patterns |
| Vehicle Type | Cars contribute the largest casualty volume | Focus on vehicle-specific safety initiatives |
| Urban/Rural | Urban and rural comparison is available | Develop location-specific safety strategies |
| Road Surface | Multiple surface conditions are analyzed | Investigate environmental and infrastructure risks |
| Weather | Fine and adverse weather categories are compared | Evaluate weather-related patterns |

**Important analytical consideration:** These are descriptive associations, not proof that a particular road condition or speed limit causes accidents. Further statistical analysis is required to establish causal relationships.

---

## 🏢 Strategic Business Recommendations

The analytical findings can help road safety authorities, transportation departments, and infrastructure planners explore the following opportunities.

**1. Infrastructure Prioritization**

Investigate single-carriageway locations with consistently high accident and casualty volumes.

**2. Speed Management**

Evaluate speed-related accident patterns and identify locations where targeted speed-management interventions may be appropriate.

**3. Vehicle Safety Awareness**

Develop targeted awareness initiatives for vehicle categories contributing significantly to casualties.

**4. Environmental Risk Assessment**

Examine the relationship between weather, visibility, and road surface conditions to identify potential safety improvement opportunities.

**5. Urban and Rural Planning**

Use location-specific accident patterns to support differentiated road safety strategies.

**6. Performance Monitoring**

Monitor accident and casualty indicators over time to evaluate whether safety interventions are associated with improvements.

---

## ⚙️ Technology Stack

| Technology | Application |
|---|---|
| Microsoft Power BI | Interactive dashboard development |
| Microsoft Excel | Source dataset |
| Data Analytics | Exploratory analysis and insight generation |
| DAX | Analytical measures and KPI calculations |
| Data Visualization | Executive reporting and storytelling |

---

## 📌 Project Outcomes

This project demonstrates the application of business intelligence and data analytics to a real-world public safety problem.

Key outcomes include:

- Converted a dataset containing more than 307K accident records into an interactive reporting solution.
- Developed an executive-level KPI overview.
- Analyzed casualty distribution across road types and speed limits.
- Evaluated vehicle-category contributions.
- Explored accident severity and environmental conditions.
- Created interactive filtering capabilities.
- Translated quantitative findings into actionable business recommendations.

---

## 🔍 Data Quality & Analytical Considerations

A reliable dashboard begins with reliable data.

During dataset inspection, the following observations were identified:

- The Carriageway_Hazards field contains a substantial number of blank values.
- The Time field contains a small number of missing values.
- Blank hazard values should not automatically be interpreted as the absence of hazards.
- Accident Index uniqueness and numerical aggregation should be validated before calculating KPIs.
- Dashboard date filters must be considered when reconciling reported totals.

These checks are important to maintain analytical accuracy and prevent misleading conclusions.

---

## 🚀 Future Enhancements

Potential extensions to this project include:

- Accident hotspot identification using geographic mapping.
- Year-over-year accident and casualty comparisons.
- Monthly and weekly accident trend analysis.
- Peak-hour and day-of-week analysis.
- Advanced severity and risk analysis.
- Statistical investigation of environmental risk factors.
- Predictive modeling for accident risk assessment.
- Integration with additional geographical and road infrastructure datasets.

---

## 👨‍💻 About This Project

This project reflects my interest in transforming raw data into meaningful business intelligence.

As an aspiring Data Analyst with an interest in Power BI, data visualization, and analytical problem-solving, I focus on developing solutions that go beyond reporting numbers and help stakeholders understand what the data actually represents.

**My approach:**

Data → Analysis → Insights → Business Decisions

---

## ⭐ Let's Connect

I welcome feedback, collaboration, and discussions around Power BI, Data Analytics, Business Intelligence, and data-driven decision-making.

If you find this project useful, consider giving the repository a ⭐ Star.

**Let's turn data into decisions!**
https://jainkanika09.github.io/jainkanika09.git.io/
https://www.linkedin.com/in/kanika-jain-a46816228/
https://app.powerbi.com/groups/me/reports/0ab6cc83-e07c-43fc-ac17-f0811ed2ab2e/0f8b1ebb0bd066823939?experience=power-bi

#PowerBI #DataAnalytics #BusinessIntelligence #RoadSafety #DataVisualization #DashboardDevelopment
