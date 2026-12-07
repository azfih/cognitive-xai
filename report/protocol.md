# Study Design

**Project:** Explainable Machine Learning for Identifying Patterns Associated with Dementia Status
**Author:** Hifza Rafiq
**Version:** Final, November 2026

---

## 1. Background and motivation

Machine learning models can predict cognitive impairment from clinical and brain-volume data, but a high score alone is not enough. When digital healthcare products are designed, a model should not only predict well, it should also rely on features that are consistent with established medical research. A model that predicts well for the wrong reasons cannot be trusted.

This project builds on my undergraduate final year project, CereBloom (a cognitive-health platform), where I worked on the backend and AI side. CereBloom was a software project with limited data and was not clinically validated. This project is a smaller and more careful study of one question: what are the models actually relying on?

## 2. Research question

> Which features (such as age, education, and brain volume) do machine learning models rely on most to predict dementia status in older adults, how does performance change when MMSE is removed, and do the important features match established medical findings?

**Sub-questions**

- **RQ1:** How well can different machine learning models predict dementia status from demographic and brain-volume features?
- **RQ2:** How much does performance change when the MMSE score (a cognitive test) is removed from the features?
- **RQ3:** Which features do the models rely on most (measured with SHAP), and do they match established medical findings?

## 3. Dataset

- **Name:** OASIS-2 longitudinal dataset (Open Access Series of Imaging Studies; Marcus et al., 2010). Only the table of demographic, clinical and brain-measurement values is used, not the MRI images.
- **Size:** 373 visits from 150 people (88 women, 62 men), aged 60 to 96 at the first visit (up to 98 at later visits). Each person has 2 to 5 visits, on average about two years apart. All participants are right-handed.
- **Consequence:** the number of independent people is 150, not 373. Rows from the same person are related, so they are never split between training and testing (Section 7.3).
- **Data availability:** the data file is not included in this repository (see the README).

## 4. Label

- The label is dementia status per visit: `0` if CDR = 0 and `1` if CDR > 0.
- CDR (Clinical Dementia Rating) is a clinician's rating assigned from interviews with the participant and a family member, without test scores. It defines the label and is never used as a feature.
- Class counts: 206 visits with label 0 and 167 with label 1. The classes are fairly balanced, so no oversampling is used.
- Most label-1 visits have CDR 0.5 (123 of 167), which means very mild impairment. The label is therefore described as dementia status including very mild impairment, not as a confirmed diagnosis.
- By person: 72 stayed nondemented, 64 had dementia at the first visit, and 14 developed it later.
- The `Group` column (Nondemented / Demented / Converted) is not used, because it is built from the same diagnosis information as the label.

## 5. Features

**Experiment B (without MMSE):**

| Feature | Meaning                                                                        |
| ------- | ------------------------------------------------------------------------------ |
| Age     | Age in years                                                                   |
| Sex     | Male = 1, female = 0                                                           |
| EDUC    | Years of education                                                             |
| SES     | Socioeconomic status, 1 (highest) to 5 (lowest)                                |
| eTIV    | Estimated total intracranial volume (cm³), a measure of head size              |
| nWBV    | Normalized whole-brain volume: the proportion of the brain mask that is tissue |

**Experiment A** adds MMSE (Mini-Mental State Examination, 0 to 30, 30 best).

**Columns not used**

| Column             | Reason                                                                   |
| ------------------ | ------------------------------------------------------------------------ |
| CDR                | Defines the label                                                        |
| Group              | Built from the diagnosis                                                 |
| Visit, MR Delay    | Track time in the study, not the person's condition                      |
| MRI ID, Subject ID | Identifiers (Subject ID is used only to keep a person's visits together) |
| Hand               | Same value for everyone                                                  |
| ASF                | Almost the same information as eTIV                                      |

## 6. Experiments

- **Experiment B:** Age, Sex, EDUC, SES, eTIV, nWBV.
- **Experiment A:** the same features plus MMSE.

MMSE is a direct test of cognition and is closely related to what CDR measures. In OASIS, however, CDR was assigned from clinical interviews without psychometric scores (Marcus et al., 2010), so MMSE is not used to define the label. Comparing A and B shows how much the models rely on MMSE.

## 7. Methods

### 7.1 Preprocessing

- All 373 visits are used and no rows are removed.
- Missing values (SES 19, MMSE 2) are replaced with the median.
- Features are standardised for Logistic Regression only. The tree-based models need no rescaling.
- The medians and scaling values are learned from the training part of each round only, inside a scikit-learn Pipeline, so that no information from the test part leaks in.
- No oversampling and no automatic feature selection are used.

### 7.2 Models

| Model               | Settings                                                           |
| ------------------- | ------------------------------------------------------------------ |
| Baseline            | Always predicts the most frequent class                            |
| Logistic Regression | Maximum 1,000 iterations; standardised features                    |
| Random Forest       | 200 trees; maximum depth 4                                         |
| XGBoost             | 100 trees; maximum depth 2; learning rate 0.1; log-loss evaluation |

Settings are fixed in advance and not tuned, because with 150 people tuning could overfit the validation results. All other settings are library defaults.

### 7.3 Evaluation

- Grouped cross-validation: all visits of one person stay together, either all in training or all in testing (5 folds, grouped by Subject ID, with similar class proportions in each fold).
- The procedure is repeated 10 times with different random groupings of people, giving 50 test rounds per model. Results are reported as mean ± standard deviation.
- A check confirmed that no person appears in both the training and test parts in any round.
- Each model is evaluated in both Experiment A and Experiment B.

### 7.4 Metrics

Accuracy, precision, recall, F1 and ROC-AUC are all reported. Recall receives particular attention, because missing a person with dementia signs is the more costly error in a screening setting.

## 8. Explainability (SHAP)

- SHAP is applied to Logistic Regression (highest ROC-AUC) and to Random Forest (performed at least as well as XGBoost on ROC-AUC).
- SHAP values are computed only for people held out of training in each round.
- The importance of a feature is its mean absolute SHAP value. Summary plots come from one random grouping of people, and importance values are averaged over five groupings. The two models use different units, so ranks are compared and not raw values.
- The order of sex and nWBV is checked over 20 random groupings.
- The relation between age and nWBV is described with a Logistic Regression on age alone and on age plus nWBV (standardised variables, fitted to all visits for description only).
- The results are compared with published medical findings (see the paper, Section 7), and findings that do not match are reported.
- Age, eTIV and nWBV are related to each other, and education and SES are related, so SHAP credit can be shared between them. SHAP describes what the models rely on, not what causes dementia.

## 9. Error analysis

For Logistic Regression, one run of the 5-fold grouped cross-validation is used to count correct decisions, false alarms and missed visits, and to see how the missed visits are spread across CDR levels, with and without MMSE.

## 10. Risks and how they are handled

| Risk                           | How it is handled                                                            |
| ------------------------------ | ---------------------------------------------------------------------------- |
| Label leakage                  | CDR and Group are never features                                             |
| Same person in train and test  | Grouped cross-validation by Subject ID, with an overlap check                |
| Preprocessing leakage          | Imputation and scaling are learned inside each training round only           |
| Very small sample (150 people) | Repeated validation, reporting the spread, no claims about small differences |
| Overfitting through tuning     | Fixed, simple settings                                                       |
| Over-claiming                  | The study is not clinically validated and makes no diagnostic claim          |

## 11. Limitations

- 150 people from a single research centre, mostly volunteers, and no external validation.
- The test rounds reuse the same people, so the spread reflects how people were split and not the uncertainty in a new sample.
- The label includes very mild impairment and is not a confirmed diagnosis.
- Related features can share SHAP credit, and years of education is only a rough proxy for educational attainment.
- Only three models with fixed settings were compared.
- Results show associations in this dataset, not causes, and the models are not a clinical tool.

## 12. Key references

- Marcus et al. (2010). Open Access Series of Imaging Studies: Longitudinal MRI data in nondemented and demented older adults.
- Lundberg & Lee (2017). A unified approach to interpreting model predictions.
- Mikhailova & Mikhailova (2026). Machine learning approaches for early detection of cognitive decline: A comparative study using the OASIS-3 dataset.
- Jahan et al. (2023). Explainable AI-based Alzheimer's prediction and management using multimodal data.
- Medical sources for the comparison: Frisoni et al. (2010); Livingston et al. (2024); Stern (2012); Fotenos et al. (2008); Mielke et al. (2014); Crum et al. (1993).

## 13. Outputs

| Output                                      | Location                         |
| ------------------------------------------- | -------------------------------- |
| First 5-fold results                        | `report/results_v1.csv`          |
| Repeated validation results (main)          | `report/results_v2_repeated.csv` |
| Notebooks, in order                         | `notebooks/01` to `notebooks/05` |
| Figures (ROC-AUC chart, SHAP summary plots) | `figures/`                       |
| Results notes                               | `report/findings_notes.md`       |