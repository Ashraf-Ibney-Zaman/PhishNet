# Decision Tree experiment report

## Dataset and labels
- Dataset: UCI Phishing Websites (`Training Dataset.arff`)
- Records: 11,055
- Input features: 30
- Original target: `Result = -1` (phishing), `Result = +1` (legitimate)
- Project target mapping: `1` (phishing), `0` (legitimate)
- Missing values found: 0

## Evaluation protocol
- Test proportion: approximately 20% (2,212 test rows; 8,843 training rows)
- Random state: 42
- Stratification: yes
- Duplicate-pattern protection: identical 30-feature rows are kept in the same fold using `StratifiedGroupKFold`, avoiding the same feature pattern appearing in both train and test.
- Hyperparameter selection: 5-fold group-aware cross-validation on training data only, optimizing phishing recall.

## Selected Decision Tree parameters
- criterion: entropy
- max_depth: None
- min_samples_leaf: 1
- min_samples_split: 10
- class_weight: balanced
- Best training cross-validation recall: 0.9426

## Held-out test results

| Metric | Score |
|---|---:|
| Accuracy | 0.9453 |
| Precision (phishing class) | 0.9299 |
| Recall (phishing class) | 0.9480 |
| F1-score (phishing class) | 0.9389 |

Confusion matrix, with rows = actual and columns = predicted, ordered as [Legitimate, Phishing]:

| | Predicted Legitimate | Predicted Phishing |
|---|---:|---:|
| Actual Legitimate | 1,162 | 70 |
| Actual Phishing | 51 | 929 |

Interpretation:
- 929 phishing websites were correctly detected.
- 51 phishing websites were missed (false negatives).
- 70 legitimate websites were incorrectly flagged as phishing (false positives).
- Phishing recall is 94.8%, meaning the model detected 94.8% of phishing examples in this held-out test set.

## Top 10 feature importances

| Feature | Importance |
|---|---:|
| SSLfinal_State | 0.5233 |
| URL_of_Anchor | 0.1590 |
| web_traffic | 0.0563 |
| Links_in_tags | 0.0394 |
| Prefix_Suffix | 0.0316 |
| having_Sub_Domain | 0.0291 |
| Links_pointing_to_page | 0.0165 |
| SFH | 0.0161 |
| age_of_domain | 0.0132 |
| Domain_registeration_length | 0.0129 |

Feature importance describes how much a feature contributed to the fitted tree's impurity reduction; it does not prove causation.

## Important comparison note
These numbers are specific to the exact split and procedure in this notebook. For the team's final comparison, Logistic Regression and Random Forest should use the same dataset, label mapping, group-aware train/test split, and test rows. Do not compare against results generated from a different split without clearly stating that difference.
