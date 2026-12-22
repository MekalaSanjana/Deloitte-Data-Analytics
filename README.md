# Deloitte Australia – Data Analytics Job Simulation

![Deloitte](https://img.shields.io/badge/Company-Deloitte-86BC25)
![Platform](https://img.shields.io/badge/Platform-Forage-blue)
![Domain](https://img.shields.io/badge/Domain-Data%20Analytics-orange)
![Tools](https://img.shields.io/badge/Tools-Tableau%20%7C%20Excel-green)

## About This Project

This repository contains my work from the **Deloitte Australia Data Analytics Job Simulation** offered through Forage.

The simulation provided practical experience in solving business problems using data analysis, data visualization, and forensic technology.

It consists of two tasks:

1. Data Analytics – Machine Telemetry Analysis using Tableau.
2. Forensic Technology – Gender Pay Equality Analysis using Excel.

---

## Task 1: Data Analytics – Machine Telemetry Analysis

### Objective
Analyze machine telemetry data collected by Daikibo Industries to identify factory downtime and machine breakdown patterns.

### Background
Daikibo collected telemetry data from four factories:

- Daikibo Factory Meiyo – Tokyo, Japan
- Daikibo Factory Seiko – Osaka, Japan
- Daikibo Berlin – Berlin, Germany
- Daikibo Shenzhen – Shenzhen, China

Each factory contains nine types of machines. The telemetry data was collected over one month (May 2021).

### Tasks Performed

- Imported and explored the JSON telemetry dataset in Tableau.
- Created a calculated field named `Unhealthy`.
- Assigned a value of 10 minutes to every unhealthy machine status.
- Created a bar chart showing **unhealthy machine readings by factory**.
- Created another bar chart showing **unhealthy machine readings by device type**.
- Developed an interactive Tableau dashboard.
- Connected the charts using dashboard filter actions to explore machine downtime by factory.

### Key Findings

- The four factories recorded 1,030 minutes of machine downtime in total (20 + 110 + 480 + 420).
- daikibo-factory-seiko had the highest downtime at 480 minutes (8 hours), followed by daikibo-shenzhen at 420 minutes (7 hours), daikibo-factory-meiyo at 110 minutes and daikibo-berlin at 20 minutes.
- In Shenzhen, 390 of the 420 minutes (about 93%) came from the LaserCutter. CNC, ConveyorBelt and SpotWelder had 10 minutes each, and the other five device types had none.

### Dashboard

<img width="1917" height="1035" alt="Dashboard" src="https://github.com/user-attachments/assets/347f60a3-86ee-4cd9-bac5-4cf3f6722d6f" />


### Tools & Technologies

- Tableau
- JSON
- Data Analysis
- Data Visualization
- Dashboard Development

### Deliverables

- Tableau Dashboard
- Dashboard Screenshot
- Machine Downtime Analysis

---

## Task 2: Forensic Technology – Gender Pay Equality Analysis

### Objective
Investigate potential gender pay inequality across job roles and company locations using an employee compensation dataset.

### Background

Daikibo Industries wanted to investigate internal complaints about gender inequality in employee salaries.

The Forensic Technology team developed an algorithm to calculate an Equality Score for different job roles across company locations.

The provided Excel dataset contains three columns:

- Factory
- Job Role
- Equality Score

The Equality Score ranges from -100 to +100, where 0 represents the ideal equality score.

### Tasks Performed

- Opened and examined the Equality Table in Excel.
- Reviewed the Factory, Job Role, and Equality Score columns.
- Created a fourth column named `Equality Class`.
- Classified the equality scores into three categories.

### Equality Classification

| Equality Score | Classification |
|---|---|
| -10 to +10 | Fair |
| Above 10 up to 20, or below -10 down to -20 | Unfair |
| Above +20 or below -20 | Highly Discriminative |

*The higher-severity classification takes priority at the threshold values.*

### Key Findings

- Of the 37 factory and job-role combinations, 19 were Fair, 11 were Unfair and 7 were Highly Discriminative.
- The Highly Discriminative cases were in Daikibo Factory Meiyo (C-Level, VP and Operational Support), Daikibo Factory Seiko (Sr. Manager, Manager and Jr. Manager) and Daikibo Shenzhen (Sr. Manager). Daikibo Berlin had none.
- The lowest score was -26 (VP at Daikibo Factory Meiyo). Every Unfair and Highly Discriminative score in the table is negative.

### Tools & Technologies

- Microsoft Excel
- Excel Formulas
- Data Classification
- Data Analysis

### Deliverables

- Completed Equality Table
- Equality Score Classification

---

## Skills Demonstrated

| Technical Skills | Business Skills |
|---|---|
| Tableau | Problem Solving |
| Microsoft Excel | Analytical Thinking |
| Data Visualization | Business Understanding |
| JSON Data Analysis | Data Interpretation |
| Dashboard Development | Attention to Detail |
| Data Classification | Decision Support |

---

## Repository Structure

```text
Deloitte-Data-Analytics/
│
├── README.md
├── Deloitte_Data_Analytics_Certificate.pdf
│
├── Task - 1/
│   ├── Telemetry_Downtime_Dashboard.twb
│   ├── Dashboard.png
│   ├── Downtime_By_Factory.png
│   └── Downtime_By_Device_Type.png
│
└── Task - 2/
    └── Equality_Table_Completed.xlsx

Note: The original Forage dataset is not included. To open the Tableau workbook, use the Daikibo telemetry dataset provided in the Forage simulation.
```

---

## Key Learning Outcomes

Through this job simulation, I gained practical experience in:

- Analyzing real-world business datasets.
- Identifying machine downtime patterns.
- Creating interactive dashboards using Tableau.
- Working with JSON telemetry data.
- Using Excel to classify and analyze data.
- Understanding how data analytics supports business investigations.
- Communicating data-driven insights to support business decisions.

---

## About the Simulation

**Company:** Deloitte Australia  
**Platform:** Forage  
**Program:** Data Analytics Job Simulation  
**Projects:** Data Analytics & Forensic Technology

---

 [View My Completion Certificate](https://www.theforage.com/completion-certificates/9PBTqmSxAf6zZTseP/io9DzWKe3PTsiS6GG_9PBTqmSxAf6zZTseP_6a106b1c4d281cf98fa87f0f_1784735156105_completion_certificate.pdf)

---

## Author

**Name:** Mekala Sanjana

**Project:** Deloitte Australia – Data Analytics Job Simulation

**Platform:** Forage

**GitHub:** [MekalaSanjana](https://github.com/MekalaSanjana)

**Skills:** Data Analytics | Tableau | Microsoft Excel | Data Visualization

**LinkedIn:** [MekalaSanjana](https://www.linkedin.com/in/mekala-sanjana)


---

Entry-Level Data Analyst | B.Tech CSE (AI & ML) 2026. This repository contains my work from the Deloitte Australia Data Analytics Job Simulation on Forage.

**Note:** Original Forage simulation datasets and restricted materials are not included in this public repository. Please refer to the respective task folders for permitted project deliverables.

---


