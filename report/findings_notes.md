# Findings Notes

Notes on the results, kept alongside the paper. The numbers match Tables 3 to 5 of the paper. The full results are in `report/results_v2_repeated.csv`.

## Agenda

Analyse the performance of the models with and without MMSE, and use SHAP to see which features the best-performing models rely on.

## Baseline

A model that always predicts the most common class sets the benchmark that every other model must beat.

| Metric    | Baseline (always majority) |
| --------- | -------------------------- |
| Accuracy  | 0.55                       |
| Precision | 0.00                       |
| Recall    | 0.00                       |
| F1        | 0.00                       |
| ROC-AUC   | 0.50                       |

## Repeated validation (main results)

Person-level 5-fold cross-validation repeated 10 times with different random groupings of people (50 test rounds). Values are mean ± standard deviation.

| Experiment    | Model               | Accuracy    | Precision   | Recall      | F1          | ROC-AUC     |
| ------------- | ------------------- | ----------- | ----------- | ----------- | ----------- | ----------- |
| B (no MMSE)   | Baseline            | 0.55 ± 0.01 | 0.00 ± 0.00 | 0.00 ± 0.00 | 0.00 ± 0.00 | 0.50 ± 0.00 |
| B (no MMSE)   | Logistic Regression | 0.70 ± 0.07 | 0.69 ± 0.09 | 0.64 ± 0.12 | 0.65 ± 0.09 | 0.76 ± 0.09 |
| B (no MMSE)   | Random Forest       | 0.63 ± 0.08 | 0.61 ± 0.11 | 0.56 ± 0.11 | 0.57 ± 0.09 | 0.69 ± 0.09 |
| B (no MMSE)   | XGBoost             | 0.64 ± 0.08 | 0.61 ± 0.10 | 0.59 ± 0.13 | 0.59 ± 0.10 | 0.69 ± 0.08 |
| A (with MMSE) | Baseline            | 0.55 ± 0.01 | 0.00 ± 0.00 | 0.00 ± 0.00 | 0.00 ± 0.00 | 0.50 ± 0.00 |
| A (with MMSE) | Logistic Regression | 0.81 ± 0.05 | 0.84 ± 0.08 | 0.73 ± 0.09 | 0.77 ± 0.07 | 0.91 ± 0.04 |
| A (with MMSE) | Random Forest       | 0.80 ± 0.05 | 0.85 ± 0.07 | 0.68 ± 0.09 | 0.75 ± 0.06 | 0.87 ± 0.04 |
| A (with MMSE) | XGBoost             | 0.78 ± 0.05 | 0.81 ± 0.08 | 0.69 ± 0.10 | 0.74 ± 0.07 | 0.86 ± 0.04 |

## Findings

1. **MMSE effect (RQ2).** For Logistic Regression, removing MMSE reduced ROC-AUC from 0.91 to 0.76 and recall from 0.73 to 0.64. Random Forest and XGBoost showed the same pattern, and the differences were larger than the standard deviations. MMSE measures cognition directly, so it carries a large share of the signal. It is not part of how the CDR label was assigned (Marcus et al., 2010).

2. **Model comparison (RQ1).** Logistic Regression had the highest ROC-AUC in both experiments (0.91 with MMSE, 0.76 without), but the differences between the three models were within the spread between test rounds, so no model can be called clearly better. A simple model performed at least as well as the more complex ones.

3. **Missed cases.** With Logistic Regression (one run of 5-fold person-level validation), 61 of 167 visits with dementia signs were missed without MMSE and 46 with MMSE. False alarms were 50 without MMSE and 24 with MMSE. These counts are visits, not people.

4. **Where the misses are.** Almost all misses were at CDR 0.5 (very mild impairment): 50 of 61 without MMSE (41% of the 123 visits at that level) and 45 of 46 with MMSE (37%). MMSE helped most at CDR 1: 9 of 41 visits were missed without MMSE and 1 of 41 with it. CDR 2 has only 3 visits, so it says nothing. A possible reason is that very mild impairment looks similar to healthy ageing on these features. This was not tested.

5. **Without MMSE (SHAP).** Both models ranked nWBV, Sex and EDUC as the top three features and SES last (Logistic Regression: 0.84, 0.70, 0.63; Random Forest: 0.097, 0.077, 0.071). Lower nWBV, fewer years of education and male sex pushed predictions toward dementia signs. Over 20 random groupings, nWBV ranked above Sex in both models every time.

6. **With MMSE (SHAP).** MMSE dominated in both models, about three times larger than the next feature (Logistic Regression 2.13 vs 0.75; Random Forest 0.188 vs 0.061). The importance of nWBV fell when MMSE was added (Logistic Regression 0.84 to 0.70; Random Forest 0.097 to 0.061), which suggests that MMSE carries part of the signal that brain volume carries on its own. Sex and nWBV were close, and their order differed between the models: over 20 random groupings, Sex ranked above nWBV in Logistic Regression and below it in Random Forest every time (mean importance difference −0.045 and +0.008). The difference is consistent but small.

7. **Results that need caution.**
   - **Sex:** 60% of the 160 visits of men and 33% of the 213 visits of women have dementia signs, so the models use Sex because of this pattern in the data. It may reflect how the cohort was assembled and is not interpreted as a finding about sex and dementia.
   - **Age:** age alone had almost no association with the label (dementia signs in 42% of visits at ages 60 to 70, 47% at 71 to 80, 45% at 81 to 90, and 31% at 91 to 100, the last group having only 16 visits). Age and nWBV are related (correlation −0.52). In a Logistic Regression, the age coefficient was −0.04 with age alone and −0.57 once nWBV was added, which suggests that age acts as an adjustment for brain volume. It does not mean that older age protects against dementia.
   - **SES:** the two models disagreed on its direction. SES is strongly related to education (correlation −0.72), so it should not be interpreted on its own.

8. **Limits of the explanations.** SHAP shows what the models rely on, not what causes dementia. Both models see the same 150 people, so quirks of the dataset appear in both. Summary plots come from one random grouping of people, and the importance values are averaged over five.

9. **Limitations.** 150 people from a single research centre, no external validation, and a label that includes very mild impairment. The results show associations in this dataset and are not a clinical tool.

## Comparison with published findings

See the Discussion (Section 7) of the paper.

## Future work

Model severity levels (CDR 0, 0.5, and 1 or above) instead of a yes/no label, add regional brain measures such as hippocampal volume, and test the models on a larger dataset and an independent cohort.