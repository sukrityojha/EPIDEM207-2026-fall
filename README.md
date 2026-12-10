
# EPIDEM207: Reproducibility in Epidemiologic Research
**Fall 2026 | UCLA Fielding School of Public Health**

## Assignment 4: Revision of Assignment 2

### Project Description
This assignment revises Assignment 2 based on peer feedback
and replication efforts to improve the clarity, transparency,
and reproducibility of our original analysis.

### Summary of Revisions
Based on feedback received from Group 1, we made the following
revisions:

- Clarified the rationale for using 200% of the federal
  poverty level (FPL) as the exposure cutoff.
- Provided justification for adjusting for survey year in
  the regression model.
- Expanded descriptions of variable recoding for race/ethnicity,
  educational attainment, adverse childhood experiences (ACEs),
  and occupation.
- Clarified the rationale for collapsing variable categories
  to address small cell sizes and improve estimate stability.
- Updated the codebook to include the derived primary outcome
  and other recoded variables used in the analysis.

All suggestions received from Group 1 were incorporated
into the revised assignment.

### Final SAS Code
The final SAS code is available in the Assignment 4 folder,
along with a README describing the revisions and analytical
approach.

---
---
## Assignment 3: Project Description
This individual replication attempts to reproduce Tables 1 and 2 from
another group's Assignment 2 report on the association between doctor
visits and emergency room (ER) use among California adults.

## Research Question
Among California adults, was having a doctor's visit in the past 12 months
associated with having an ER visit in the same period? The original report
also examined reasons for ER use by doctor visit status.

## Data
CHIS 2025 Adult Public Use File.

## Methods
SAS 9.4. Survey-weighted analyses using the final adult weight (RAKEDW0)
and 80 jackknife replicate weights (RAKEDW1-RAKEDW80). Adjusted models
include age, insurance, general health, poverty level, and chronic risk factors.

## What was reproduced
- Table 1 (overall and stratified by doctor visit): reproduced
- Table 2 crude and adjusted ORs for any ER visit: reproduced

## How to run
1. Put the CHIS files in one folder (adult25.sas7bdat, ADULT_PROC_FORMAT.SAS,
   ADULT_LABEL.SAS, ADULT_FORMAT.SAS).
2. Edit the `%LET path = ...;` line at the top of the script.
3. Run the script in order.

---

## Assignment 2: Low Income and Non-Cigarette Tobacco/Nicotine Product Use Among California Young Adults

### Project Description
This project examines the association between low household income and current use of non-cigarette tobacco or nicotine products, including e-cigarettes, among California adults aged 18–29 using pooled 2021–2025 California Health Interview Survey (CHIS) adult public use files.

### Research Question
Among California adults aged 18–29, is low household income (below 200% of the federal poverty level) associated with current use of any non-cigarette tobacco or nicotine product, including e-cigarettes?

### Data Source
California Health Interview Survey (CHIS), 2021–2025 Adult Public Use Files.

### Methods
We pooled five years of CHIS data and restricted the analytic sample to adults aged 18–29 (N = 10,374). Survey-weighted descriptive analyses and logistic regression models were conducted in SAS to estimate crude and adjusted odds ratios, accounting for the complex survey design using jackknife replicate weights.

### Project Outputs
- **Table 1:** Characteristics of California adults aged 18–29 by household income relative to the federal poverty level, CHIS 2021–2025.
- **Table 2:** Crude and adjusted odds ratios for the association between low household income and current non-cigarette tobacco/nicotine product use.
- **DAG:** Directed acyclic graph used to identify potential confounders and inform the adjustment set.
- **Codebook:** Variable descriptions, coding definitions, and descriptive frequency distributions.

### SAS Code
The Assignment 2 SAS program includes:
- Data pooling and survey weight construction
- Population restriction and variable recoding
- Descriptive statistics for the codebook
- Survey-weighted analyses for Table 1
- Crude and adjusted logistic regression models for Table 2

---

## Assignment 1: Reproducing Published CHIS Findings

### Project Description
This project aimed to reproduce findings from the paper "Soda Consumption and Hospital Admissions among Californian Adults with Asthma" (Cisneros et al., 2017), using CHIS data from 2011 and 2012.

### Project Outputs
- **Table 1:** Selected characteristics of California adults with asthma in the 2011–2012 California Health Interview Survey (CHIS).
- **Table 2:** Associations between soda consumption and asthma-related overnight hospital admission among California adults with asthma.

### Paper Reproduced
Cisneros R, Gonzalez M, Brown P, Schweizer D. Soda consumption and hospital admissions among Californian adults with asthma. *Journal of Asthma.* 2017;54(4):371–375.

---

## Acknowledgments
The SAS code for both assignments was developed collaboratively with my EPIDEM207 group: Rebekah Jung, Sofia Valenzuela, and Sathvika Musuvathy.

## Created By
**Sukrity Ojha**

