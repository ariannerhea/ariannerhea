<p align="center">
  <img src="https://raw.githubusercontent.com/ariannerhea/ariannerhea/main/hesperus_banner_welcome.jpg" alt="Welcome! I'm a healthcare informatics and data analytics professional with special interests in outcomes improvement and public health research. This hub is a personal collection of projects that interest me. (Background: Hesperus Mountain in Colorado's La Plata range)" width="100%">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/arianne-rhea-48742824" target="_blank"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <br><br>
  <img src="https://komarev.com/ghpvc/?username=ariannerhea&color=blue" alt="Visitor count">
</p>

<hr>

## Toolkit

<p>
  <img src="https://img.shields.io/badge/SQL-336791?style=flat-square&logo=postgresql&logoColor=white" alt="SQL">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white" alt="R">
  <img src="https://img.shields.io/badge/SAS-1E5AA8?style=flat-square" alt="SAS">
  <img src="https://img.shields.io/badge/Stata-13457D?style=flat-square" alt="Stata">
  <img src="https://img.shields.io/badge/Snowflake-29B5E8?style=flat-square&logo=snowflake&logoColor=white" alt="Snowflake">
  <img src="https://img.shields.io/badge/Databricks-FF3621?style=flat-square&logo=databricks&logoColor=white" alt="Databricks">
  <img src="https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white" alt="dbt">
  <img src="https://img.shields.io/badge/Azure-0078D4?style=flat-square" alt="Azure">
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git">
  <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square" alt="Power BI">
  <img src="https://img.shields.io/badge/Tableau-E97627?style=flat-square&logo=tableau&logoColor=white" alt="Tableau">
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit">
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React">
  <img src="https://img.shields.io/badge/Quarto-39729E?style=flat-square&logo=quarto&logoColor=white" alt="Quarto">
</p>

**Languages & analysis:** SQL · R · Python · SAS · Stata · Alteryx · Excel

**Data platforms & engineering:** Databricks · Snowflake · dbt · Azure Cloud · SSMS/SSRS · ETL 

**BI & visualization:** Power BI · Tableau · QlikView · Streamlit · React

**Development & documentation:** Git · Azure DevOps · Jira · Confluence · Visual Studio · Windsurf · Quarto · Visio · Lucidchart · SharePoint

**AI:** LLMs · Generative AI

**Statistics & data science:** Statistics · Data Science · Predictive Modeling · Statistical Process Control (SPC) · Time Series Outlier Detection (TSOD) · Time Series Analysis · Target Setting · Causal Inference · Propensity Scoring · Survival Analysis · Classification Analysis · Cluster Analysis · Feature Selection · Dimension Reduction · Tree-Based Methods · Vector Analysis · Non-linear Models · Regression · Forest Plots · Sample Selection · Subset Analysis

**Research & public health:** Public Health · Epidemiology · Research Design · Survey Design · Program Evaluation · IRB · Grant Writing · HIPAA · EMR

**Strategy & improvement:** Quality Improvement · Performance Improvement · Lean Six Sigma · Strategic Planning · Program Management · Project Management

**Domains:** clinical outcomes · patient safety · perioperative operations · value-based care · care management · HEDIS & Star ratings · care gap closure · claims data and payer scorecards · health econometrics · risk scoring · surgical site infections · sepsis & heart failure outcomes · referral leakage · clinical research operations

## Featured projects (contain sample code using synthetic or publicly available data)

### [Factors affecting sleep quality: NHANES 2017–18](https://github.com/ariannerhea/NHANES_Sleep_Quality)
<img src="https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white" alt="R"> <img src="https://img.shields.io/badge/Survey%20statistics-555555?style=flat-square" alt="Survey statistics"> <img src="https://img.shields.io/badge/Public%20health-2E7D32?style=flat-square" alt="Public health">

An example analysis evaluating whether diet quality, BMI, physical activity, blood pressure or alcohol use is associated with daytime sleepiness, using a nationally representative sample of 4,104 U.S. adults from the CDC's National Health and Nutrition Examination Survey.

- Joined USDA dietary data to calculate Healthy Eating Index (HEI-2020) scores.
- Fit survey-weighted ordinal logistic regression that accounts for NHANES strata, sampling units and dietary weights.
- Adjusted for multiple comparisons (Holm, Benjamini-Hochberg) and ran robustness checks, spline tests for nonlinearity, and exploratory effect modification by sex and age.
- Produced publication-style tables and figures, including a forest plot and spline plots.

*Work in progress; not peer-reviewed.*

### [Lifestyle programs and daytime sleepiness: propensity score matching](https://github.com/ariannerhea/Sleep_Quality_Propensity_Score_Matching)
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/Causal%20inference-555555?style=flat-square" alt="Causal inference"> <img src="https://img.shields.io/badge/Synthetic%20data-6A1B9A?style=flat-square" alt="Synthetic data">

A follow-on to the NHANES analysis that estimates whether diet, physical activity, alcohol reduction or weight-loss programs reduce excessive daytime sleepiness, using a simulated cohort of 5,000 sleep-clinic patients.

- Built a synthetic data generator with known treatment effects, confounding by age, sex, BMI and income-poverty ratio, and built-in effect modifiers, so estimates could be validated against the true effects.
- Compared four propensity score models (main-effects logistic, interaction-screened logistic, lasso, gradient boosting) on post-match covariate balance, including squared and interaction terms.
- Estimated each program's effect among participants with 1:1 caliper matching, doubly robust adjustment and ATT-weighting sensitivity analyses. All four programs reduced excessive sleepiness, and the weight-loss program had the largest effect (−21 percentage points).
- Tested effect modification with Holm correction. The analysis recovered two of the four built-in modifiers: larger weight-loss benefit at BMI ≥ 30 and larger diet benefit at low income.

*Work in progress; synthetic data, not peer-reviewed.*

### [Sleep Clinic Patient Cohort Tracker](https://github.com/ariannerhea/Sleep_Quality_Patient_Tracker)

[![Open in Streamlit](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://sleepqualityresearchpatienttrackerexampledb.streamlit.app/)

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit"> <img src="https://img.shields.io/badge/Synthetic%20data-6A1B9A?style=flat-square" alt="Synthetic data">

An interactive Streamlit dashboard that monitors enrollment and follow-up in the simulated sleep-clinic cohort from the propensity score matching project, by lifestyle program.

- Tracks enrollment, follow-up status and loss to follow-up for each program and the no-program control group, using an adjustable data cutoff date and expected follow-up window.
- Heat map of patients still without a follow-up visit by months since enrollment, separating pending visits from patients lost to follow-up.
- Compares median age, sex breakdown and median baseline values (sleepiness, BMI, income-poverty ratio, diet quality, physical activity, alcohol use) across programs.
- Program-filtered histograms of each baseline measure with the median marked, plus a downloadable program summary.

*Synthetic data, not real patients.*

## Selected professional projects (summary, no data)

**Chartis**
- Standardizing data & analytics platform in Snowflake through subject-matter-specific data marts and semantic layers, supporting custom client engagements, quick and repeatable access to foundational metrics, and internal AI agent development.

**Health Catalyst**
- Defined the methodology for standardizing internal tools, integrated with Databricks, Power BI and Tableau, covering statistical process control, time series analysis, target setting, causal inference, survival analysis, double machine learning, and predictive model migration from R to Python.

**Bryan Health**
- Developed a HEDIS reporting program for an ACO network, enabling multi-site process improvement and care management initiatives for care gap closure and Star ratings.
- Predicted the highest areas of opportunity based on risk, cost and sociodemographic features, and developed custom risk score calculations.

**Lifepoint Health**
- Used propensity scoring to establish causality between quality improvement interventions and key outcomes in sepsis and heart failure populations.

**North Kansas City Hospital**
- Conducted feature selection to understand the drivers of out-of-network referrals across 15 service lines.

**St. Luke's Medical Center**
- Refactored 10+ SQL data models and conducted regression analysis on server migration improvements.

**KPMG**
- Set the standard for offshore analytics collaboration between US and India-based teams, producing results on 200+ client engagements across multi-site hospital systems, outpatient and urgent care, chiropractic, dental, veterinary, physical therapy, optometry, medical device and pharmaceutical companies.

**UT Southwestern Medical Center**
- Led Lean Six Sigma scheduling and billing improvements in a multi-site clinical research unit, accounting for **$335,000** in undocumented program income and an **88% reduction** in process time.
- Created an institution-wide participant registry for all research studies, reducing recruitment loss to follow-up from **60% to 30%**.
- Provided statistical support for research publications on econometrics, chronic alcohol abuse, and program evaluation.

## Education

- **Graduate Certificate, Applied Biostatistics** · University of Colorado School of Public Health · Denver, CO · *Expected 2027*
- **MPH, Epidemiology** · University of Texas Health Science Center · Dallas/Houston, TX · 2012
- **BSA, Animal Science & French** · University of Georgia · Athens, GA · 2010

## Certifications

- **Microsoft Certified: Power BI Data Analyst Associate** · Microsoft · 2026
- **[Certified Professional in Healthcare Quality (CPHQ)](https://www.credly.com/badges/1a7212f8-ad7c-4b5d-a3fd-bbf72922831d/public_url)** · National Association for Healthcare Quality (NAHQ) · 2022
- **Certified Six Sigma Green Belt (CSSGB)** · American Society for Quality (ASQ) · 2014

## Publications & presentations

- **Rhea, A.E.**, Xu, W., & Gu, J. (2014). [The Research Launchpad: Measuring the Efficiency and Effectiveness of CTSA Resource and Service Provision](https://pmc.ncbi.nlm.nih.gov/articles/PMC4213206/). *Clinical and Translational Science*, 7(5), 355–357.
- Mills, B.A., Caetano, R., & **Rhea, A.E.** (2013). [Factor Structure of the Clinical Research Appraisal Inventory (CRAI)](https://pmc.ncbi.nlm.nih.gov/articles/PMC4383464/). *Evaluation & the Health Professions*, 37(1), 71–82.
- **Rhea, A.E.** (2013, September 26). *Improving Business Operations in the Clinical and Translational Research Center* [Presentation]. UT System Clinical Safety and Effectiveness Conference, San Antonio, TX.
