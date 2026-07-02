# Analyzing Fairness and Wage Distribution in the H1B Visa Program
This is a final project that is required by Data Analysis with Python course. This is made by Sevgi Cosan Senbaslar, Shreya Goel and Rebeca Korman. This projects analyzes H1B certification trends, salaries, and job roles to reveal how fair and equitable the program is across industries.

## Motivation:
The H1B visa program is a crucial component of the U.S. labor market, allowing
companies to hire foreign workers with high-level qualifications in fields such as
technology, healthcare, and finance. However, opinions differ on whether the program is
fair to both American and H1B employees, and if it disproportionately benefits certain
industries or occupations.
This project aims to analyze trends in H1B certifications, salaries, and occupations to
explore how equitable the program is across industries and job categories.
Main Research Question
Is the H1B Program fair for workers and across industries?

## Hypotheses
### ● Hypothesis 1: 
H1B holders receive higher average salaries than the national average for
comparable occupations.
### ● Hypothesis 2:
Certain occupations disproportionately benefit from the H1B program
compared to others.
### ● Hypothesis 3:
ertain sectors disproportionately benefit more from the H1B program
compared to others.

## Explaining Data Set:
#### From the Department of Labor (DoL) we are going to get H1B Certification Data for
2024: https://www.dol.gov/agencies/eta/foreign-labor/performance. Here are the 2024
datasets for each quarter:
1. FY2024 Q1:
https://www.dol.gov/sites/dolgov/files/ETA/oflc/pdfs/LCA_Disclosure_Data_FY2024_Q1.
xlsx
2. FY2024 Q2:
https://www.dol.gov/sites/dolgov/files/ETA/oflc/pdfs/LCA_Disclosure_Data_FY2024_Q2.
xlsx
3. FY2024 Q3:
https://www.dol.gov/sites/dolgov/files/ETA/oflc/pdfs/LCA_Disclosure_Data_FY2024_Q3.
xlsx
4. FY2024 Q4:
https://www.dol.gov/sites/dolgov/files/ETA/oflc/pdfs/LCA_Disclosure_Data_FY2024_Q4.
xlsx
The data of FY2024 Q1 -Q4 contains certification of all H1B applications by the
Department of Labor. It contains SOC code for occupations, NAICS code for industries
of the companies sponsoring H1Bs, and wages for the H1B applicants.

#### Form the Bureau of Labor Statistics (BLS) we are going to get Wage Quantiles for
Occupations in 2024: Here is the link to the dataset:
https://data.bls.gov/oes/#/industry/000000 (HTML). We are going to rename the file as
“BLS Wage Quantiles”
5. https://www.bls.gov/oes/special-requests/oesm24nat.zip (XLSX)
The data contains quantiles of wages for occupations and the number of people
employed in occupations (IDed by SOC codes) across the United States.

#### From the Bureau of Labor Statistics (BLS) Employment Statistics in 2024:
6. https://www.bls.gov/oes/oes_research_2024.htm
The data contains employment statistics for all industries (IDed by NAICS code) in all
states in 2024. We are going to rename the file as “BLS Employment Statistics”

## How to use datasets?
● To test H1, we will compare average wages for H1B holders by occupation (DoL
data) against the national wage quantiles for the same occupations (BLS data).
● To determine whether H2 is true or false, we will compare the percentage of H1B
certifications per occupation with the total national employment by occupation
(BLS Wage Quantiles).
● To test H3, we will compare the percentage of H1B receivers per industry with
national employment shares by industry (BLS Employment Statistics)

## Planned Analytical Methods
We will primarily use pandas for data cleaning, merging, and transformation. Seaborn
for visualization. In addition, Python libraries may be explored to enhance our analysis.
The main techniques will include descriptive statistics (mean, median, quantiles),
correlation analysis, standard deviation and data visualization.

## Evaluation & Generalization
Our visualizations will reveal wage trends and distribution patterns across occupations and
industries. These findings will help assess whether the H1B program provides equitable
opportunities and compensation.

## Expected Deliverables
### Clean Dataset: 
Standardized and processed H1B and BLS data ready for analysis
### Data Analysis:
● Generate descriptive statistics (mean, median, quantile) for wages, occupations,
and industries.

● Visualize distributions of H1B salaries compared to national average using
Seaborn.

● Identify top occupations and industries sponsoring H1B workers.

## Summary Report
Document highlighting with key findings and visualizations.

## Jupyter Notebook
Reproducible code documenting the full workflow from data
cleaning to visualization.
