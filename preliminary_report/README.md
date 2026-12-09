# Preliminary Report

This folder contains the draft of our preliminary analysis and the code we used to fit our models. Another group reviewed this draft, and we used their feedback to revise the final report.

## Draft Report

**Title:** *Evaluating Potential Bias in MLB Prospect Rankings*
**Authors:** Miller Young, Jack Sadowski, and Dash Edwards

The draft asks whether FanGraphs' prospect evaluations (*The Board*) systematically misjudge certain kinds of players. We compare each prospect's **Future Value (FV)** rating with his actual MLB performance (**Average WAR**) and test which player characteristics are associated with outperforming or underperforming that rating.

The report includes:
- **Introduction:** motivation and background literature (Sims & Addona, 2016; Gentile, 2022)
- **Research questions and expectations:**
  1. *Systemic background biases:* age, developmental background (high school, college, international), signing bonus, and Risk
  2. *Biometric archetypes:* height and weight relative to position
  3. *"Stuff" vs. "feel":* raw measurable tools vs. functional baseball skills
- **Data and data preparation:** FanGraphs rankings (2020–2023) merged with MLB WAR (2020–2026), cleaned from 4,896 rows to 2,450 unique prospects with 45 variables
- **Methods, results, discussion, limitations, and conclusion**

## Model-Fitting Code

The notebook fits ordinary least squares (OLS) regression models:

| Model | What it does |
|-------|--------------|
| **Baseline** | Regresses Average WAR on FV, then computes each player's **WAR residual** (observed − predicted). A positive residual means the player outperformed his FV, and a negative residual means he underperformed. The residual is the outcome for the models below |
| **RQ1: Background** | Predicts log(bonus + 1) from background, age, and position group. Predicts WAR residuals from background and age, then adds log(bonus) and a background × log(bonus) interaction. Tests whether background, age, and bonus predict Risk, and whether Risk predicts FV and WAR residuals |
| **RQ2: Physical archetypes** | Predicts WAR residuals and FV from Height Build and Weight Build, then repeats with continuous height and weight, then adds a Height × Weight Build interaction. Controls for age and position group |
| **RQ3: Tools vs. skills** | **Hitters:** scouting grades (Raw Power, Game Power, Hit, Speed, Fielding, Pitch Selection, Bat Control), then max exit velocity and hard-hit % alongside the skill grades. **Pitchers:** pitch grades (Fastball, Slider, Curveball, Changeup, Command), then top fastball velocity and breaking-ball spin alongside Command. Outcomes are WAR residuals and FV |

Age is included as a control in every model.

### Main findings in the draft
- FV significantly predicts Average WAR (β = 0.0571, p < 0.001).
- **Age** is the only variable that consistently predicts WAR residuals: older prospects outperform their FV.
- Among **international** prospects, lower signing bonuses are associated with outperformance.
- **Risk** strongly shapes FV but is not associated with WAR residuals.
- **Height and weight builds** shape FV but mostly do not predict residuals. Corner infielders underperform their projections.
- For hitters, **Hit** and **Speed** grades predict outperformance. For pitchers, **Fastball** grade predicts outperformance and breaking-ball grades predict underperformance. Measurable metrics (velocity, exit velocity) do not predict residuals.

## Direction for the Final Paper

At the end of the draft we listed what still needed to be done for the final report:
- Polish the writing: expand the discussion, conclusion, and limitations, and condense the earlier sections
- Connect the analysis more directly to the research questions
- Add figures
- Try to address some of the limitations (this may require going back to the source data, which could be a large undertaking)
- Clean up the GitHub repository

The revised version is in [`../final_report/`](../final_report/).
