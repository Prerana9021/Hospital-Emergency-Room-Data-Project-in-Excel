# Hospital Emergency Room Dashboard

An interactive **Hospital Emergency Room (ER) Dashboard** designed to monitor patient visits, waiting time, satisfaction, admission status, attendance status, gender distribution, age groups, and departmental referrals.

The dashboard provides a monthly view of emergency-room activity and includes year and month selectors to help users explore the available data.



![Hospital Emergency Room Dashboard](images/Hospital_Dashboard.webp.png)

## Project Objectives

- Monitor the number of patients visiting the emergency room.
- Track the average patient waiting time.
- Review the patient satisfaction score.
- Compare admitted and not-admitted patients.
- Understand the split between delayed and on-time attendance.
- Explore patient distribution by gender and age group.
- Identify the departments receiving the most referrals.

## Dashboard Features

### 1. Filters
- **Year selector:** 2023 and 2024.
- **Month selector:** January to December.

These selectors allow users to view the report for a chosen period, depending on the data available in the dashboard.

### 2. Key Performance Indicators (KPIs)
The dashboard highlights three headline measures:
- **Number of Patients:** 466
- **Average Wait Time:** 35.06
- **Patient Satisfaction Score:** 4.95

The values above are those displayed in the supplied dashboard screenshot. The screenshot does not specify the unit for average wait time or the scale used for the satisfaction score.

### 3. Admission Status
A table compares patients by admission status. The screenshot displays:
- **Admitted:** 269 (52%)
- **Not Admitted:** 244 (48%)

### 4. Patient Attendance Status
A pie chart shows:
- **Delayed:** 57%
- **On time:** 43%

### 5. Gender-wise Analysis
A doughnut chart displays the gender distribution:
- **Female:** 49%
- **Male:** 51%

### 6. Patients by Age Group
A column chart compares patient counts across these age groups:
- 0–9
- 10–19
- 20–29
- 30–39
- 40–49
- 50–59
- 60–69
- 70–79

### 7. Departmental Referral
A horizontal bar chart displays the number of patients referred to departments, including General Practice, Orthopedics, Physiotherapy, Gastroenterology, Neurology, Cardiology, and Renal. It also includes a **None** category for records without a departmental referral.

## Tools and Technologies

Update this list to match the tools actually used to build your project:
- Microsoft Excel or Power BI (specify the tool used)
- Data cleaning and transformation
- Data visualization and dashboard design

## Key Observations from the Dashboard

Based on the values visible in the supplied screenshot:
- The attendance chart shows a larger delayed share (57%) than on-time share (43%).
- The gender split is relatively balanced, with 51% male and 49% female.
- The 40–49 age group has the highest displayed count among the age bands.
- General Practice is the largest named departmental referral category shown; the **None** category is longer than the named department bars.

These are descriptive observations from the screenshot, not conclusions about causes or hospital performance.





hospital-er-dashboard/

├── images/
│   └── Hospital_Dashboard.webp.png
│
├── data/
│   └── Hospital Emergency Room Data.csv
│
│
└── README.md



## How to Use

1. Open the dashboard file in the software used to create it.
2. Select a year using the year selector.
3. Select a month from the month list.
4. Review the KPI cards and charts to explore the selected reporting period.
5. Compare admission, attendance, gender, age-group, and referral patterns.


Prerana Maheshwari
https://github.com/Prerana9021



