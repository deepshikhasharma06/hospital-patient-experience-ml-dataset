# Hospital Patient Experience & Operations ML Dashboard

## Project Overview

This project focuses on analyzing hospital patient experiences and operational performance using a synthetic dataset of 100 patient interaction records.

The project combines healthcare analytics, machine learning concepts, and Excel dashboard visualization to identify operational issues and understand patient experience.

## Project Files

| File Name | Description |
|---|---|
| Hospital_100_Patients_ML_Dashboard.xlsx | Main Excel workbook containing patient data and dashboard |
| New DOCX Document.docx | Dataset specifications and master prompt |
| README.md | Project documentation |

## Dataset Overview

- Total Records: 100
- Total Columns: 29
- Total Scenarios: 20
- Variants per Scenario: 5
- Domain: Hospital Management and Patient Experience
- Format: Excel (.xlsx)
- Data Type: Synthetic Data

## Dataset Features

The dataset includes the following information:

- Patient Identification
- Interaction Date and Time
- Hospital Scenarios
- Responsible Departments
- Priority Levels
- Service Level Agreements (SLA)
- Communication Styles
- Patient Information Flags
- Structured Handover Flags
- Issue Summary
- Suggested Follow-up
- Patient Experience Classification

## Hospital Scenarios

The dataset covers 20 hospital operational scenarios:

1. Delayed Medication Administration
2. Patient Call-Bell Response
3. Discharge Instructions Clarification
4. Missing Allergy Documentation
5. Fall-Risk Precautions
6. Delayed Test Result Communication
7. Room Cleanliness Concern
8. Pain Reassessment Documentation
9. Handover Information Gap
10. Visitor Policy Confusion
11. Equipment Availability
12. Dietary Request Mismatch
13. Specimen Collection Delay
14. Patient Identity Check
15. Interpreter Support Request
16. Noise Complaint Overnight
17. Follow-up Appointment Confusion
18. Ward Transfer Coordination
19. Patient Privacy Concern
20. Supply Stock-out

## Excel Workbook Structure

### 1. Executive Dashboard

Provides a visual summary of hospital operations.

Includes:
- Total Patient Records
- Negative Cases
- Neutral / Operational Cases
- Average Target SLA
- Average Priority Score
- Weekend Percentage
- Department-wise Analysis
- Patient Experience Charts

### 2. Patient ML Data

Contains all 100 patient interaction records with 29 columns.

### 3. Scenario & SLA Matrix

Provides scenario-wise operational information, including:
- Responsible Department
- Patient Experience Signal
- Priority Level
- Target SLA
- Patient Count
- Negative Case Count

## Machine Learning Classification

The dataset contains a binary target variable:

| Category | Target_Is_Negative |
|---|---|
| Negative | 1 |
| Neutral / Operational | 0 |

This target can be used for classification and machine learning exercises.

## Data Quality Summary

| Metric | Result |
|---|---:|
| Total Records | 100 |
| Total Columns | 29 |
| Unique Patient IDs | 100 |
| Unique Record IDs | 100 |
| Total Scenarios | 20 |
| Duplicate Records | 0 |
| Negative Cases | 55 |
| Neutral Cases | 45 |
| Missing Values | 90 |
| Target Label Mismatches | 0 |

## Tools and Technologies

- Microsoft Excel
- Excel Charts
- Excel Formulas
- Data Visualization
- Machine Learning Concepts
- Prompt Engineering
- Healthcare Analytics

## Project Objectives

1. Analyze patient experience and hospital operations.
2. Identify negative patient interactions.
3. Compare hospital departments.
4. Understand operational priorities and SLA targets.
5. Develop an interactive Excel dashboard.
6. Prepare structured data for machine learning classification.

## Important Notes

- The dataset is intended for educational and analytical purposes.
- Patient records are synthetic and do not represent actual patients.
- SLA values are operational targets, not universal clinical standards.
- The workbook contains 90 missing values in Sub_Category_2.
- Record_Origin contains inconsistent provenance labels that should be reviewed before external use.

## Conclusion

This project demonstrates how structured healthcare data, machine learning concepts, and dashboard visualization can support hospital operational analysis and patient experience monitoring.

---
**Project Domain:** Healthcare Analytics | Machine Learning | Patient Experience | Hospital Operations
