# Structure of the German Restaurant Industry

This repository contains the code for the project **“Structure of the German Restaurant Industry”**. The analysis is based on platform data collected from **speisekarte.de** in November 2025.

The project combines **web scraping, data preparation, manual labeling, transformer-based text classification with SetFit, model evaluation, large-scale inference, and market analysis**.

The initial crawl contained approximately **141,763 restaurant entries**. After cleaning and filtering to German independent cities (*kreisfreie Städte*), the final analysis population consists of **62,346 restaurants**.

Since important structural characteristics are not consistently available as structured variables on the platform, several categories were derived from restaurant descriptions and other text fields using **SetFit and multilingual Sentence Transformers**:

* Cuisine region
* Restaurant concept
* Service class
* Opening-hours class
* Chain vs. independent

A reproducible, stratified sample of **500 restaurants** was manually labeled and used for model development.

SetFit was selected because the project combines a large unlabeled population with a comparatively small manually labeled dataset, making sample-efficient transfer learning particularly suitable for the task. **Model development included the following validation stages:** majority-class baseline → learning curves → hyperparameter search for four classification tasks → cross-validated evaluation for four final model sections → full-population inference. Macro-F1 was used as a primary evaluation measure to account for class imbalance across several classification tasks.

The final models achieved strong macro-F1 scores for four of the five classification tasks:

| Task                  | Dummy Macro-F1 | Final Macro-F1 | Accuracy |
| --------------------- | -------------: | -------------: | -------: |
| Cuisine region        |         0.0539 |     **0.9010** |   0.9060 |
| Restaurant concept    |         0.2093 |     **0.9238** |   0.9520 |
| Opening-hours class   |         0.0940 |     **0.8334** |   0.8640 |
| Service class         |         0.2100 |     **0.9602** |   0.9680 |
| Chain vs. independent |         0.4872 |     **0.6706** |   0.9600 |

The results show that the platform data is dominated by the `RESTAURANT` concept (**75.7%**), followed by `CAFE_BAKERY` (**11.7%**), `BAR_BISTRO` (**8.6%**) and `IMBISS_QSR` (**4.0%**).

For missing favourite-dish prices, a hierarchical median-imputation approach was evaluated using 5-fold cross-validation and achieved an **MAE of approximately €6.55** and an **RMSE of approximately €19.16**.

## Contents

**Notebooks**

* `Sampling_500_Final.ipynb` – reproducible, stratified sample (n=500) for manual labeling
* `PDA_Dummy_Model_Base.ipynb` – dummy baseline for establishing the no-skill performance level
* `LearningCurve_SetFit.ipynb` – learning curves for evaluating the required amount of labeled data
* `SetFIT_GridSearch.ipynb` – hyperparameter grid search and stability testing for four SetFit classification tasks
* `Inference.ipynb` – cross-validation for four classification tasks, error analysis, final model training, and inference on 62,346 restaurants
* `Predicting_Prices.ipynb` – hierarchical median imputation and categorization of missing prices
* `PDA_Viz.ipynb` – market structure, city comparisons, cuisine diversity, segmentation, and visualizations

**Scrapy Crawler**

* `speisekarte.py` – spider for speisekarte.de, including spider-specific AutoThrottle and retry settings
* `parsers.py` – parsers and helper functions for extraction and text preprocessing
* `settings.py` – general Scrapy settings, including robots.txt handling, request delay, per-domain concurrency, and export encoding

## Workflow

Scraping → Cleaning & Filtering → Sampling → Manual Labeling → Baseline → Learning Curves → Grid Search (four tasks) → Cross-Validation (four final model sections) → Inference → Price Imputation → Market Analysis
