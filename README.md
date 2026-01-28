# Deloitte – Data Analytics & Visualisation Tasks  

## Project Overview

This repository documents the completion of two data analytics tasks conducted
as part of the **Deloitte virtual experience program**.  
The tasks focus on:

- Analysing industrial telemetry data using **Tableau**
- Assessing workplace equality using **Excel-based data classification**

The work demonstrates practical skills in **data visualisation, calculated
fields, dashboard design, and data classification**, aligned with real-world
consulting and analytics responsibilities.

---

## Task 1: Telemetry Data Analysis using Tableau  
**Dataset:** `daikibo-telemetry-data.json`

### Objective

To analyse telemetry data collected by **Daikibo** in Tableau in order to
identify factories and device types experiencing the highest downtime due to
unhealthy machine statuses.

---

### Tools Used

- Tableau (Free Trial)
- JSON data source
- Tableau Dashboards and Calculated Fields

---

### Steps Performed

1. Installed Tableau and registered using the same email used for downloading
   the software.
2. Downloaded and unzipped the `daikibo-telemetry-data.json.zip` file.
3. Imported the JSON telemetry data into Tableau.
4. Created a **calculated measure field** named `Unhealthy`:
   - Assigned a value of **10** for each `Unhealthy` status
   - This represents **10 minutes of potential downtime** since the previous
     telemetry message
5. Created a **bar chart** titled:
   - **“Down Time per Factory”**
6. Created a second worksheet with a bar chart titled:
   - **“Down Time per Device Type”**
7. Built a **dashboard** combining both charts.
8. Configured the **“Down Time per Factory”** chart to act as a **filter** so
   that selecting a factory dynamically updates the device-level downtime view.
9. Identified the factory with the **highest total downtime** by selecting the
   largest bar.
10. Captured a **screenshot of the dashboard** showing the selected factory and
    its corresponding device downtime.

---

### Outcome

- Successfully identified the factory contributing the most downtime.
- Enabled interactive filtering to support root-cause analysis by device type.
- Delivered a clear, executive-ready dashboard highlighting operational risk.

---

## Task 2: Employee Equality Analysis  
**Dataset:** `Equality Table.xlsx`

### Objective

To classify employee equality scores into meaningful categories that highlight
potential fairness and discrimination issues across factories and job roles.

---

### Dataset Description

The provided Excel file contains three columns:

- **Factory**
- **Job Role**
- **Equality Score** (integer between -100 and +100)

---

### Task Requirement

Create a **4th column** named `Equality Class` that categorises each row based on
the Equality Score using the following rules:

| Equality Score Range | Equality Class |
|---------------------|----------------|
| -10 to +10 | Fair |
| Less than -10 or greater than +10 | Unfair |
| Less than -20 or greater than +20 | Highly Discriminative |

---

### Examples

- `10` → Fair  
- `-9` → Unfair  
- `-30` → Highly Discriminative  

---

### Steps Performed

1. Opened the provided `Equality Table.xlsx` file.
2. Added a new column titled **Equality Class**.
3. Applied conditional logic to classify each Equality Score according to the
   defined thresholds.
4. Ensured consistency and correctness across all rows.
5. Saved the edited Excel file for submission.

---

### Outcome

- Successfully classified all equality scores into clear, interpretable
  categories.
- Enabled easy identification of factories and roles with potential equality
  concerns.
- Produced a clean, analysis-ready dataset suitable for reporting and review.

---

## Files Included

- `daikibo_telemetry_dashboard.png` – Screenshot of Tableau dashboard  
- `Equality Table.xlsx` – Updated file with Equality Class column  
- `README.md` – Project documentation  

---

## Key Skills Demonstrated

- Tableau calculated fields and dashboards
- Interactive data visualisation
- Operational downtime analysis
- Spreadsheet-based data classification
- Business-focused analytical reasoning

---

## Final Notes

These tasks simulate realistic analytics work performed in a consulting
environment, requiring both technical accuracy and clear communication of
insights. The outputs align with professional standards expected in Deloitte’s
data analytics and advisory roles.
