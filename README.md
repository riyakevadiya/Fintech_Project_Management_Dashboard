# 🏦 Fintech Project Management Dashboard | Power BI

## 📌 Project Overview

The **Fintech Project Management Dashboard** is an interactive business intelligence project developed using **Microsoft Power BI** to monitor and analyze project performance, resource allocation, budget utilization, operational efficiency, and delivery progress.

The dashboard provides a comprehensive overview of fintech project operations across multiple departments, countries, job roles, and experience levels.

It helps stakeholders identify project risks, monitor financial performance, evaluate workforce utilization, and make data-driven decisions.

## 🎯 Project Objectives

- Monitor overall project performance and completion status.
- Analyze planned budgets against actual spending.
- Identify projects that are delayed or at risk.
- Evaluate employee and resource utilization.
- Track task completion and milestone performance.
- Compare operational efficiency across departments and countries.
- Support data-driven project management decisions.

## 📊 Dashboard Overview

The dashboard consists of three interactive pages:

### 1. Executive Dashboard

Provides a high-level overview of project performance and delivery progress.

**Key Performance Indicators (KPIs):**
- Total Projects: 72
- Active Projects: 62
- Budget Variance: -48.20%
- Average Delay: 10.10 Days
- Average Completion: 55.11%

**Visualizations:**
- Budget Utilization and Progress by Department
- Total Projects by Risk Status
- Project Lifecycle Trend Over Time
- Department-wise Project Performance
- Project Status and Risk Analysis

### 2. Resource & Cost Analysis

Focuses on financial performance, workforce distribution, and resource utilization.

**Key Performance Indicators (KPIs):**
- Planned Budget: ₹106M
- Actual Spend: ₹55M
- Actual Labour Cost: ₹3M
- Cost Performance: 95.73%
- Resource Utilization: 65.65%

**Visualizations:**
- Department Workforce Cost & Efficiency Benchmark
- Workforce Cost Distribution by Experience Level
- Monthly Cost Performance
- Geographical Cost & Performance Summary
- Department-wise Labour Cost Analysis

### 3. Operational Insights

Analyzes task execution, milestone completion, and operational efficiency.

**Key Performance Indicators (KPIs):**
- Task Completion: 38.14%
- Tasks On Hold: 112
- Task Efficiency: 4.29 / 5
- Milestone Completion Rate: 44.44%
- Schedule Performance: 85.78%

**Visualizations:**
- Schedule Performance & Resource Utilization by Country
- Total Tasks by Priority
- Planned vs Actual Task Hours – Monthly Trend
- Task Efficiency vs Cost Performance Index
- Department-level Operational Performance

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Microsoft Power BI Desktop | Dashboard development and visualization |
| Power Query | Data preparation and transformation |
| DAX | Measures, KPIs and calculations |
| Microsoft Excel | Dataset and data source |
| Data Modeling | Table relationships and analysis |

## 📁 Dataset Description

The project uses a synthetic fintech project management dataset containing the following tables:

| Table | Records | Description |
|---|---:|---|
| Projects | 72 | Project details, budgets, departments and status |
| Employees | 120 | Employee details, roles and experience levels |
| Tasks | 624 | Task assignments, priorities and working hours |
| Milestones | 288 | Project milestones and completion tracking |
| Calendar | 1,096 | Date, month and year information |
| Validation | 24 | Dashboard metric validation checks |

**Note:** The dataset is synthetic and generated for dashboard development and analysis. It does not contain real company or employee information.

## 🔄 Data Modeling

The dashboard uses relationships between the Projects, Employees, Tasks, Milestones, and Calendar tables.

Key relationships include:

- Projects → Tasks (ProjectID)
- Projects → Milestones (ProjectID)
- Employees → Tasks (EmployeeID)
- Calendar → Tasks (TaskDate)
- Calendar → Projects (StartDate)

These relationships support integrated analysis across project performance, workforce, cost, and operational metrics.

## 📈 Key Skills Demonstrated

- Data Cleaning and Transformation
- Data Modeling and Relationships
- DAX Calculations and Measures
- KPI Development
- Interactive Dashboard Design
- Financial and Budget Analysis
- Project Performance Analysis
- Resource Utilization Analysis
- Operational and Risk Analysis
- Data Visualization and Business Intelligence

## 📂 Repository Structure

```text
Fintech_Project_Management_Dashboard/
│
├── Fintech_Project_Management_Dataset.xlsx
│
├── rk_fintech_project_mgmt_dashboard.pbix
│
├── rk_fintech_project_mgmt_dashboard.pdf
│
└── README.md
```

## 🚀 How to Use This Project

1. Download or clone this repository.
2. Install Microsoft Power BI Desktop.
3. Open `rk_fintech_project_mgmt_dashboard.pbix` to explore the interactive dashboard.
4. To explore the underlying dataset, open `Fintech_Project_Management_Dataset.xlsx`.
5. To import the dataset into Power BI, select **Get Data → Excel Workbook**.
6. Select the Projects, Employees, Tasks, Milestones, and Calendar sheets.
7. Explore the dashboard using available filters, slicers, and interactive visualizations.

## 📄 Dashboard Preview
## 📸 Dashboard Preview

### 1. Executive Dashboard

![Executive Dashboard](images/executive-dashboard.png.png)

### 2. Resource & Cost Analysis

![Resource & Cost Analysis](images/resource-cost-analysis.png.png)

### 3. Operational Insights

![Operational Insights](images/operational-insights.png.png)

---

Explore the complete interactive dashboard by downloading the PBIX file from this repository.

## 👩‍💻 Author

**Riya Kevadiya**

GitHub: [@riyakavadiya](https://github.com/riyakavadiya)

---

⭐ If you find this project useful, feel free to star the repository!
