# hospital-patient-experience-ml-dataset
Synthetic 100-patient, 29-column machine learning dataset and executive dashboard workbook for hospital operations, SLA tracking, and patient experience classification.
# 🏥 Hospital Patient Experience & Operations ML Dataset

A structured, synthetic healthcare operations and patient experience dataset designed for machine learning classification, SLA monitoring, and executive dashboarding[cite: 205]. All patient records are synthetically generated (`PAT-001` to `PAT-100`, `SIM-001` to `SIM-100`) for analytics, modeling, and visualization workflows[cite: 205].

## 📌 Overview

This repository covers **100 synthetic patient interaction records** across **20 hospital operational scenarios** (with **5 distinct variants** per scenario) and **29 standardized attributes** spanning temporal context, department routing, priority and SLA targets, communication styles, operational text summaries, and binary experience labels (`Target_Is_Negative`)[cite: 205].

## 📊 Dataset & Dashboard Highlights

- **Scale:** 100 records (`PAT-001`–`PAT-100` / `SIM-001`–`SIM-100`) × 29 columns[cite: 205]
- **Scenarios:** 20 hospital operational scenarios × 5 variants each (including call-bell response, delayed medication administration, discharge clarification, fall-risk precautions, handover gaps, room cleanliness, and more)[cite: 205]
- **Target Distribution:** 55 Negative cases (`Target_Is_Negative = 1`) and 45 Neutral / Operational cases (`Target_Is_Negative = 0`)
- **SLA & Priority:** `Priority_Level` (`High` = 2, `Medium` = 1) and `Target_SLA_Minutes` (`5`, `10`, `15`, `20`, `30`, and `60` minutes; average `20.3` minutes)[cite: 205]
- **Workbook Structure:**
  - `Executive Dashboard` — KPI cards, department performance breakdown, and experience charts
  - `Patient ML Data` — 100-row × 29-column dataset ready for filtering, BI tools, and ML pipelines[cite: 205]
  - `Scenario & SLA Matrix` — Scenario-level reference and SLA mapping

## 🗂️ Schema (29 Columns)

1. `Patient_ID` — Synthetic patient identifier (`PAT-001` to `PAT-100`)[cite: 205]
2. `Record_ID` — Synthetic simulation record identifier (`SIM-001` to `SIM-100`)[cite: 205]
3. `Record_Origin` — Source marker indicating synthetic simulation data[cite: 205]
4. `Interaction_Date` — Date of the hospital interaction[cite: 205]
5. `Month_Num` — Numeric month (`1`–`12`) derived from `Interaction_Date`[cite: 205]
6. `Quarter` — Fiscal/calendar quarter derived from `Interaction_Date`[cite: 205]
7. `Day_of_Week` — Day name derived from `Interaction_Date`[cite: 205]
8. `Is_Weekend` — Weekend indicator (`1` for weekend, `0` for weekday)[cite: 205]
9. `Interaction_Hour` — Hour of interaction (`0`–`23`)[cite: 205]
10. `Shift` — Hospital shift (`Morning`, `Afternoon`, `Evening`)[cite: 205]
11. `Scenario` — One of 20 standardized hospital operational scenarios[cite: 205]
12. `Variant` — Scenario variant identifier (`1`–`5`)[cite: 205]
13. `Main_Domain` — High-level operational or patient experience domain[cite: 205]
14. `Sub_Category_1` — Primary issue classification[cite: 205]
15. `Sub_Category_2` — Secondary operational or clinical classification[cite: 205]
16. `Responsible_Department` — Assigned hospital department (e.g., *Nursing Operations*, *Pharmacy & Nursing*, *Diagnostics & Lab*, *Care Coordination*, *Clinical Governance & HIM*, *Environmental Services*, *Patient Relations & Admin*, *Biomedical & Supply Chain*, *Food & Nutrition Services*)[cite: 205]
17. `Priority_Level` — `High` or `Medium`[cite: 205]
18. `Priority_Score` — Numeric priority (`2` = High, `1` = Medium)[cite: 205]
19. `Target_SLA_Minutes` — Operational target response window (`5`, `10`, `15`, `20`, `30`, or `60` minutes)[cite: 205]
20. `Nurse_Opening_Style` — `Direct Issue Report`, `Next-Steps Clarification`, or `Workflow Update`[cite: 205]
21. `Doctor_Opening_Style` — `Immediate Triage Check`, `Situation Briefing Request`, or `Status Inquiry`[cite: 205]
22. `Dialogue_Word_Count` — Simulated interaction dialogue word count[cite: 205]
23. `Issue_Word_Count` — Word count of `Issue_Summary_Text`[cite: 205]
24. `Patient_Informed_Flag` — `1` if patient was informed, else `0`[cite: 205]
25. `Structured_Handover_Flag` — `1` if a structured handover occurred, else `0`[cite: 205]
26. `Issue_Summary_Text` — Concise summary of the operational/experience event[cite: 205]
27. `Suggested_Follow_Up_Text` — Recommended operational or management follow-up action[cite: 205]
28. `Patient_Experience_Signal` — `Negative` or `Neutral / operational`[cite: 205]
29. `Target_Is_Negative` — Binary ML target (`1` = Negative, `0` = Neutral / operational)[cite: 205]

## ⚠️ Synthetic Data Disclaimer

All records in this dataset are **100% synthetic** and created for educational, analytical, and dashboarding purposes[cite: 205]. No real patient data, clinical records, or actual hospital transcripts are included[cite: 205].
