# Active Drivers Supply Modelling

### Agaba Steven- |RegNo: S26M19/002 

### Sanyu Sharon |RegNo: S26M19/022  

### Contribution Table

Github link:https://github.com/StevenAgaba/Active_Drivers_Modelling/tree/main

| Team Member | Specific Roles and Tasks Completed |
|---|---|
| **Member 1: Sanyu Sharon/ RegNo: S26M19/022** | - Prepared, cleaned, and organised the hourly and zone-level dataset for analysis.<br>- Defined the research question, objectives, variables, and hypotheses.<br>- Conducted exploratory data analysis (EDA), including descriptive statistics and visualisations.<br>- Developed and assessed initial count regression models, including Poisson and Negative Binomial models.<br>- Interpreted initial model estimates and diagnostic findings. |
| **Member 2: Agaba Steven/ RegNo: S26M19/002** | - Explored alternative rainfall specifications and predictor functional forms.<br>- Developed and assessed interaction models, including rainfall × charger-distance effects.<br>- Conducted additional model checks using clustered robust standard errors and Generalised Estimating Equations (GEE).<br>- Performed sensitivity and ablation analyses to assess model robustness.<br>- Conducted rolling-origin cross-validation and interpreted predictive performance. |
| **Both Members** | - Reviewed and discussed the modelling results and their implications.<br>- Contributed to the interpretation of findings and critical reflection on study limitations.<br>- Developed operational recommendations based on the findings.<br>- Reviewed and finalised the Jupyter Notebook and presentation. |

## 1. Project Overview

This project investigates the relationship between weather conditions, demand characteristics, charging-station accessibility, and the number of active drivers across different operational zones.

The analysis focuses on how rainfall and other zone-level characteristics are associated with the availability of active drivers. It uses statistical modelling techniques to understand these relationships and assess the predictive performance of alternative model specifications.

## 2. Research Objectives

The main objectives of the analysis are to:

1. Explore the distribution and patterns of active drivers across different zones and hours.
2. Examine the relationship between rainfall and the number of active drivers.
3. Assess how demand levels and distance to the nearest charging station relate to driver availability.
4. Investigate whether the relationship between rainfall and active drivers varies with charging-station distance.
5. Develop and evaluate an appropriate statistical model for predicting active driver supply.
6. Identify operational implications and limitations of the findings.

## 3. Dataset Description

The analysis uses hourly observations covering eight operational zones over a six-month period, from January to June 2025.

| Dataset characteristic | Description |
|---|---|
| Number of zones | 8 |
| Observation period | January–June 2025 |
| Total observations | 26,064 |
| Unit of analysis | Zone-hour |
| Outcome variable | `active_drivers` |

### Key Variables

| Variable | Description |
|---|---|
| `active_drivers` | Number of active drivers recorded in a particular zone and hour. |
| `rain_mm` | Hourly rainfall measured in millimetres. |
| `demand_weight` | Relative demand weighting assigned to each zone. |
| `dist_to_nearest_charger_km` | Distance to the nearest charging station in kilometres. |
| `peak_hour` | Indicator identifying peak operating hours. |
| `weekend` | Indicator identifying weekend observations. |

## 4. Methodology

The analysis follows a structured statistical modelling workflow:

1. **Data preparation:** Inspection, cleaning, organisation, and preparation of the dataset for analysis.
2. **Exploratory Data Analysis (EDA):** Examination of descriptive statistics, distributions, trends, and relationships among variables.
3. **Initial model development:** Estimation and assessment of count regression models, including Poisson and Negative Binomial specifications.
4. **Model refinement:** Exploration of alternative rainfall specifications, predictor functional forms, and interaction effects.
5. **Model diagnostics and sensitivity analysis:** Assessment of model robustness using alternative specifications, clustered standard errors, and Generalised Estimating Equations (GEE).
6. **Model validation:** Evaluation of predictive performance using rolling-origin cross-validation.

## 5. Final Model

The preferred model is a **Negative Binomial Generalised Linear Model (GLM)** incorporating:

- A quadratic rainfall specification.
- Log-transformed demand weight.
- Centred distance to the nearest charging station.
- A rainfall-by-charger-distance interaction.
- Peak-hour and weekend indicators.

The Negative Binomial approach accounts for the overdispersion observed in the active-driver count outcome.

## 6. Key Findings

The analysis produced several important findings:

- Active-driver counts exhibit substantial variation and overdispersion.
- Rainfall is negatively associated with the number of active drivers, although the relationship is not adequately represented by a simple linear specification.
- A quadratic rainfall specification provides a better representation of the observed rainfall relationship.
- Demand weight is positively associated with active-driver availability.
- The relationship between rainfall and active drivers varies with charging-station distance, although the estimated interaction is modest.
- Severe rainfall observations are relatively limited, requiring caution when interpreting model predictions under extreme weather conditions.

### Model Performance

The preferred model achieved the following rolling-origin cross-validation results:

| Evaluation metric | Result |
|---|---:|
| RMSE | 5.79 |
| MAE | 4.52 |
| MAPE | 16.2% |

The validation used progressively expanding training periods, with April, May, and June 2025 serving as successive test periods.

## 7. Operational Implications and Limitations

The findings may help inform operational planning around driver availability during different weather conditions.

However, the results should be interpreted with caution:

- The analysis identifies statistical associations and does not establish causal relationships.
- Demand weight and charger distance vary across only eight zones.
- Unobserved factors, including driver schedules, incentives, traffic conditions, and local events, may influence driver availability.
- The model's predictions under extreme rainfall conditions are subject to uncertainty because relatively few severe-rainfall observations are available.
- The validation evaluates performance over later months within the same eight zones; it does not establish generalisability to new zones or seasons.

Any proposed charging-station relocation or introduction of rain-related incentives should therefore be tested through controlled operational pilots before wider implementation.

## 8. Project Structure

The project contains the following main deliverable:

| File | Description |
|---|---|
| `Active_Drivers(1).ipynb` | Jupyter Notebook containing the data analysis, exploratory visualisations, statistical models, diagnostics, validation, and interpretation. |
| `README.md` | Project overview, dataset description, methodology, findings, and usage guidance. |

## 9. Requirements and Execution

The analysis is implemented in Python using a Jupyter Notebook environment.

To reproduce the analysis:

1. Ensure Python and Jupyter Notebook are installed.
2. Open the project notebook.
3. Ensure the required dataset and Python libraries are available.
4. Execute the notebook cells sequentially, starting from the first cell.
5. Review the generated tables, visualisations, model estimates, and validation results.

## 10. Conclusion

This project demonstrates how statistical count-modelling techniques can be applied to investigate active-driver supply under varying weather and operational conditions.

The preferred Negative Binomial model captures important relationships between rainfall, demand, charging-station distance, and driver availability. Its findings provide useful evidence for operational planning while highlighting the need for caution when making causal claims or decisions involving interventions.

---

## Project Contributors

| Member | Name |
|---|---|
| Member 1 | Agaba Steven |
| Member 2 | Sanyu Sharon |
