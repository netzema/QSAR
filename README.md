# QSAR: Predicting Bioactivity from SMILES

This project develops a multi-task pipeline for predicting molecular bioactivity across 11 classification tasks based on SMILES strings. The solution emphasizes chemically informed preprocessing, scaffold-aware validation, per-task hyperparameter tuning, and model ensembling.

## Project Goal

* Predict biological activity for 11 targets from molecular structure.
* Address limited and heterogeneous training data.
* Ensure generalizability through chemically robust validation.

## Molecular Preprocessing

* SMILES converted to RDKit molecule objects.
* Standardization applied:

  * Largest fragment selection
  * Uncharging and metal disconnection
  * Removal of salts and carbon-deficient structures

## Feature Engineering

Each molecule transformed into a 1361-dimensional feature vector consisting of:

* 1024-bit Morgan fingerprint (radius 2)
* 166-bit MACCS keys
* 15 physicochemical descriptors (MolWt, TPSA, QED, RO5 violations, etc.)
* 10 drug-likeness and ADME descriptors (Lipinski, Ghose, etc.)

## Exploratory Data Analysis

* Most molecules satisfy Lipinski’s Rule of Five and show high QED.
* MW, TPSA, and LogP distributions are favorable for bioavailability.
* Correlations as expected (e.g., MW ↔ TPSA/LogP) without strong multicollinearity.
* t-SNE on Morgan fingerprints confirms structural diversity and motivates scaffold-based splitting.

## Model Training and Validation

* **Cross-validation**: Stratified Group K-Fold using Murcko scaffolds to prevent information leakage.
* **Task setup**: Unknown labels excluded; very small/imbalanced groups merged.
* **Models**: Random Forest, ExtraTrees, XGBoost.
* **Tuning**: Separate Optuna studies per task and model type with ROC-AUC as objective.

## Ensembling

* For each task, tuned models are combined into a soft-voting ensemble.
* Ensembles are trained on full task data, validated scaffold-aware, and stored for test use.

## Results

Public leaderboard AUC scores:

* Mean AUC: **0.763**
* Best Task: **Task 3 – 0.935**
* Difficult Tasks: Task 2 (0.597), Task 7 (0.594), Task 11 (0.597)

  * Task 7 and 11 highly imbalanced
  * Task 2 balanced but challenging

**Takeaways**

* Feature engineering and scaffold-aware validation substantially improved robustness.
* Ensembling reduced variance and captured complementary model strengths.
* Performance varies strongly by task, highlighting data imbalance and heterogeneity.