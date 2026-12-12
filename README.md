# Evaluating Potential Bias in MLB Prospect Rankings
Final Report: [Evaluating Potential Bias in MLB Prospect Rankings](<final_report/Evaluating Potential Bias in MLB Prospect Rankings.pdf>)

## Project Overview

This project examines whether FanGraphs' *The Board* prospect evaluations systematically misjudge certain types of players. We combine FanGraphs prospect rankings (2020–2023) with MLB WAR (2020–2026) and compare each prospect's **Future Value (FV)** rating with his actual MLB performance (**Average WAR**). We first fit a baseline regression of Average WAR on FV. Each player's residual from that model measures how much he outperformed or underperformed his rating, and we use OLS regression to test which player characteristics predict those residuals.

### Research Questions
1. **Background biases:** Do evaluations misvalue players based on age and developmental background (high school, college, international)? How do signing bonuses and Risk relate to this?
2. **Physical archetypes:** Do evaluations favor certain heights and weights, and do players outside the typical build outperform their projections?
3. **"Stuff" vs. "feel":** Do evaluations overvalue raw measurable tools (velocity, exit velocity) compared with functional skills (hit tool, command, bat control)?

### Main Findings
Older prospects consistently outperformed their FV. FanGraphs' Risk ratings and its grading of measurable tools appeared accurate. Height and weight shaped FV but mostly did not predict performance. Less flashy skills, such as the Hit and Speed grades for hitters and the Fastball grade for pitchers, were undervalued.

## Repository Structure

| Location | Contents |
|----------|----------|
| `all_code/` | All project code: data cleaning, exploratory analysis, and model fitting |
| `data/` | Raw and cleaned datasets, plus the codebook in `data/README.md` |
| `eda/` | Exploratory data analysis notebook, which also cleans the data |
| `proposal/` | Project proposal |
| `preliminary_report/` | Preliminary analysis draft and the model-fitting notebook |
| `peer_review/` | Our peer review of Group 8's preliminary analysis |
| `presentation/` | Presentation slides |
| `final_report/` | Final written report |

