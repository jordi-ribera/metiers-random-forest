
---

# Fishing strategy classification using machine learning approaches as a tool for adaptive fishing management

Based on Ribera-Altimir, et al. submitted (2026). Fishing strategy classification using machine learning approaches as a tool for adaptive fishing management

---

## Project Overview

This project provides an automated pipeline using a **Random Forest** multi-class classifier to predict fishing metier assignments from raw catch landing records. Using relative taxa compositions, bathymetric data, and geographical port regions, the model classifies individual fishing trips into specific metier categories (e.g., *Coastal Delta shelf*, *Upper slope*, *Middle slope*) with high transparency and spatial/bathymetric consistency.



1. **Data Preparation (0_dataFiltering.ipynb):**
* Filter and aggregate landings at the **fishing trip level** (`YYYYMMDD_vessel`).
* Retain taxa contributing to **95% of cumulative landed weight** (159 dominant taxa) to filter background noise.
* Transpose data to fit the Random Forest model.

2. **Model Training & Tuning (1_randomForest.ipynb):**
* Address class imbalance by **downsampling all metiers** to match the least represented metier class.
* Supervised **Random Forest Classifier** trained via `Scikit-Learn` using `GridSearchCV`.
* Predictors include **Year (`Any`)**, **Port Area (`ZonaPort`)**, and percentage compositions of **159 species/taxa**.
* **Statistical Metrics:** Accuracy, Precision, Recall, F1 Score, and multi-class One-vs-Rest ROC curves.

3. **Model Interpretability (2_shapValues.ipynb):**
* Uses **SHAP (SHapely Additive exPlanations)** values to quantify the contribution of each taxon to metier classification.

4. **Validation & Metrics (3_validation.ipynb):**
* Model **metiers prediction** with any landings datased
* **Spatial & Bathymetric Coherence:** Comparison against VMS tracks using **Kolmogorov–Smirnov (KS) tests** and **Wasserstein Distance (WD)** over depth distributions.


