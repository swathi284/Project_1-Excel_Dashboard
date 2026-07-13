# Project_1-Excel_Dashboard
# Data Science Jobs Salary Dashboard

# Excel Salary Dashboard

<img width="800" height="324" alt="DataScience_Salary_Dashboard" src="https://github.com/user-attachments/assets/e9d70285-1164-4e20-a5fb-65cb71440398" />

# Introduction

This data jobs salary dashboard was created to help job seekers investigate salaries for their desired jobs and ensure they are being adequately compensated.

The data is from my Excel course, which provides a foundation in analyzing data using this powerful tool. The data contains detailed information on job titles, salaries, locations, and essential skills that are presented here.

# Dashboard File

My final dashboard is in Salary_Dashboard.xlsx.

# Excel Skills Used
The following Excel skills were utilized for analysis:

📉 Charts

🧮 Formulas and Functions

❎ Data Validation

# Data Jobs Dataset
The dataset used for this project contains real-world data science job information from 2023. The dataset is available via my Excel course, which provides a foundation for analyzing data using Excel. It includes detailed information on:

👨‍💼 Job titles

💰 Salaries

📍 Locations

🛠️ Skills

# Dashboard Build
## 📉 Charts

### 📊 Data Science Job Salaries - Bar Chart

<img width="563" height="323" alt="Salary_Dashboard_Chart1" src="https://github.com/user-attachments/assets/6152a60b-f474-498d-983a-85004330e31a" />

🛠️ Excel Features: Utilized bar chart feature (with formatted salary values) and optimized layout for clarity.

🎨 Design Choice: Horizontal bar chart for visual comparison of median salaries.

📉 Data Organization: Sorted job titles by descending salary for improved readability.

💡 Insights Gained: This enables quick identification of salary trends, noting that Senior roles and Engineers are higher-paying than Analyst roles.

### 🗺️ Country Median Salaries - Map Chart

<img width="800" height="430" alt="1_Salary_Dashboard_Country_Map" src="https://github.com/user-attachments/assets/5ac58330-9cb1-4802-8b96-bea7fb016d59" />

🛠️ Excel Features: Utilized Excel's map chart feature to plot median salaries globally.

🎨 Design Choice: Color-coded map to visually differentiate salary levels across regions.

📊 Data Representation: Plotted median salary for each country with available data.

👁️ Visual Enhancement: Improved readability and immediate understanding of geographic salary trends.

💡 Insights Gained: Enables quick grasp of global salary disparities and highlights high/low salary regions.

## 🧮 Formulas and Functions

### 💰 Median Salary by Job Titles

```
=MEDIAN(
IF(
    (jobs[job_title_short]=A2)*
    (jobs[job_country]=country)*
    (ISNUMBER(SEARCH(type,jobs[job_schedule_type])))
    (jobs[salary_year_avg]<>0),
    jobs[salary_year_avg]
)
)
```

🔍 Multi-Criteria Filtering: Checks job title, country, schedule type, and excludes blank salaries.

📊 Array Formula: Utilizes MEDIAN() function with nested IF() statement to analyze an array.

🎯 Tailored Insights: Provides specific salary information for job titles, regions, and schedule types.

🔢 Formula Purpose: This formula populates the table below, returning the median salary based on job title, country, and type specified.

### 🍽️ Background Table

<img width="265" height="220" alt="1_Salary_Dashboard_Screenshot1" src="https://github.com/user-attachments/assets/d5bf5a66-0669-4a4b-8f7d-3c9016402793" />

### 📉 Dashboard Implementation

<img width="299" height="326" alt="Salary_Dashboard_Job_Title" src="https://github.com/user-attachments/assets/2eea05d4-ce4c-4c43-bad7-659412820b0f" />

### ⏰ Count of Job Schedule Type

```
=FILTER(J2#,(NOT(ISNUMBER(SEARCH("and",J2#))+ISNUMBER(SEARCH(",",J2#))))*(J2#<>0))
```

🔍 Unique List Generation: This Excel formula below employs the FILTER() function to exclude entries containing "and" or commas, and omit zero values.

🔢 Formula Purpose: This formula populates the table below, which gives us a list of unique job schedule types.

### 🍽️ Background Table

<img width="195" height="119" alt="1_Salary_Dashboard_Screenshot2" src="https://github.com/user-attachments/assets/19d3d782-991b-40e3-b29c-72001a12bdd5" />

### 📉 Dashboard Implementation:

<img width="299" height="328" alt="Dashboard_implementation" src="https://github.com/user-attachments/assets/7b63d0e0-a9c2-4710-8b53-00250564b0cf" />

## ❎ Data Validation

### 🔍 Filtered List

🔒 Enhanced Data Validation: Implementing the filtered list as a data validation rule under the Job Title, Country, and Type option in the Data tab ensures:

🎯 User input is restricted to predefined, validated schedule types

🚫 Incorrect or inconsistent entries are prevented

👥 Overall usability of the dashboard is enhanced

<img width="576" height="642" alt="Salary_Dashboard_Jobtype" src="https://github.com/user-attachments/assets/1b2449ec-56ee-4ade-941a-a855ace5c2a8" />

# Conclusion

I created this dashboard to showcase insights into salary trends across various data-related job titles. Utilizing data from my Excel course, this dashboard allows users to make informed decisions about their career paths. Exploring the functionalities to understand how location and job type influence salaries.




















