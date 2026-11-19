# EPIDEM207: Reproducibility in Epidemiologic Research
**Fall 2026 | UCLA Fielding School of Public Health**

---

## Assignment 3: Doctor Visits and Emergency Room Use

### Project Description

This individual replication aimed to reproduce Tables 1 and 2 from another group's Assignment 2 report on the association between doctor visits and emergency room (ER) use among California adults.

### Research Question

Among California adults, was having a doctor's visit in the past 12 months associated with having an ER visit during the same period? The original report also examined reasons for ER use by doctor visit status.

### Data Source

California Health Interview Survey (CHIS), 2025 Adult Public Use File. The dataset contained 22,036 observations and 886 variables.

### Methods

Analyses were conducted in SAS 9.4 using the final adult weight (`RAKEDW0`) and 80 jackknife replicate weights (`RAKEDW1`–`RAKEDW80`). T

### Replication Results

- **Table 1:** Reproduced participant characteristics overall and by doctor visit status.
- **Table 2, overall ER use:** Reproduced the crude and adjusted odds ratios for any ER visit.
- **Table 2, reasons for ER use:** The reason-stratified models could not estimate the odds of an ER visit because only ER visitors were asked why they went. To explore how the original estimates may have been obtained, I fit one crude model among ER visitors with reporting a medical or mental health emergency as the outcome.
