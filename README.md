# AI Legislation and Public Attitudes Across Europe (2021–2024)

A Difference-in-Differences (DiD) study and data-journalism piece (*"The Day the Code Crossed the Line"*) examining how national AI legislation, economic context, and institutional trust shape public attitudes toward AI across 27 European countries.

*Course project for Applied Quantitative Research and Journalistic Practice (MA in Journalism, Media and Globalisation, University of Amsterdam / Aarhus University, 2025). Co-authored with Jiexi Tan and Isabel Cruz Sansegundo.*

## Methodology & Data

- **Data:** Eurobarometer 2021 & 2024 survey data combined with national AI legislation tracking (`data_assignment_5.csv`, `AI countries map.xlsx`).
- **Modeling (`assignment 2.R`):** Estimates a Difference-in-Differences OLS model (`positive.attitude ~ treated * pre_post`) controlling for GDP per capita (`log(gdp.pc)`), elderly population share (`age.elderly`), trust in government (`trust.in.gov`), and government efficiency (`gov.efficiency`).
- **Storytelling (`Assignment 5.Rmd`):** Integrates statistical findings, DiD prediction plots, and interactive visualizations into a long-form data-journalism feature.

## Repository Contents

- `assignment 2.R` — DiD regression modeling, predicted attitude trajectories, and `ggplot2` visualizations.
- `Assignment 5.Rmd` — R Markdown source for the data-journalism article.
- `data_assignment_5.csv` & `AI countries map.xlsx` — Country-level panel dataset and AI legislation mapping.
- `style.css` — Custom HTML styling for the rendered article.
