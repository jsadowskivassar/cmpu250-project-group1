# Peer Review

This folder contains the peer review our group wrote on Group 8's Preliminary Analysis for CMPU 250.

## About the Reviewed Project

Group 8's project studies whether New York Mets managers' playing-time decisions show bias. It uses plate appearances (PA) as a stand-in for managerial trust and models PA from batting statistics (OPS+, wOBA, walks, runs, RBI, and others) with regression, PCA, and K-means clustering. The data is a publicly available Kaggle dataset of Mets player-seasons.

## Structure of the Review

The review follows the assignment's peer review guidelines and gives feedback on each part of the report and code:

| Section | Main feedback |
|---------|---------------|
| **Introduction** | Back up claims with citations, define baseball terms (PA, OPS+, wOBA), and use one consistent definition of "bias." Remove or carry out the stated goals that never happen in the paper (rankings, case studies) |
| **Research Questions** | As written, none of the four RQs can be answered with the dataset. Narrow them to questions the data can test |
| **Hypotheses** | No testable hypothesis was stated. Suggested example: OBP matters more for next-season PA after 2003 than before |
| **Data** | Cite the Kaggle source, remove mentions of pitching data that isn't used, and explain the limits of PA as a measure of trust (trades, call-ups, injuries, shortened seasons) |
| **Data Cleaning** | Report how many rows are left after each step (2,728 → no pitchers → 1,117). The 50-PA cutoff and the dropped columns (at-bats, stolen bases, intentional walks, switch-hitter) affect results. The wOBA formula doesn't match the paper. Rows are player-seasons, not independent players |
| **Variable Descriptions** | Fix inaccurate descriptions of batting average, OPS+, and PA, and remove the mention of physical traits that aren't in the data |
| **Methods** | The regressions are circular: PA is predicted from counting stats that PA itself drives. Suggested predicting next-season PA from rate stats instead. Clarify the variable groupings, fix the heatmap's data, and add alt-text and clearer figures |
| **PCA and K-means** | K-means doesn't address multicollinearity and isn't run on the PCA output. Clusters mostly sort players by PA. Overlap between HR, runs, and RBI explains the negative HR coefficient |
| **Results** | Report inputs, R², and error for each model. RQ2–RQ4 aren't answered. The nonlinear OPS+ relationship (R² 0.257, rank correlation 0.49) is worth exploring |
| **Discussion** | Several claims are unsupported or overstated. Connect the findings back to the literature |
| **Limitations** | Section is missing. Suggested points: one team, Mets seasons only, PA as a stand-in for trust, the 50-PA cutoff, unknown data source, mixed eras, observational data, and most data predating 2003 |
| **Analysis Code** | Restart & Run All, rewrite comments in the group's own words, simplify repeated code into a function, fix a confusing scaler line, and add axis labels and alt-text |
| **General Feedback** | Tone down overconfident language, fix typos, and meet the 2,000-word minimum |
| **Next Steps** | Six suggestions, including predicting next-season PA, a before/after analytics comparison, group comparisons (handedness, age), and robustness checks on the PA cutoff |
| **Final Considerations** | Open question: what "algorithm" is being studied? Strength: a very thorough data README and codebook |
