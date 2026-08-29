# Projekt Data Analytics – Struktur der deutschen Gastronomiebranche

This repository contains the code for the project **“Struktur der deutschen Gastronomiebranche”**. The analysis is based on platform data collected from **speisekarte.de** in November 2025.

The project combines **web scraping, data preparation, manual labeling, transformer-based text classification with SetFit, model evaluation, large-scale inference, and market analysis**.

The initial crawl contained approximately **141,763 restaurant entries**. After cleaning and filtering to German independent cities (*kreisfreie Städte*), the final analysis population consists of **62,346 restaurants**.

Since important structural characteristics are not consistently available as structured variables on the platform, several categories were derived from restaurant descriptions and other text fields using **SetFit and multilingual Sentence Transformers**:

- Küchenregion
- Restaurantkonzept
- Serviceklasse
- Öffnungsklasse
- Kette vs. unabhängig

A reproducible, stratified sample of **500 restaurants** was manually labeled and used for model development. The modeling workflow included a majority-class baseline, learning curves, hyperparameter search, cross-validated evaluation, and final inference on the complete analysis population.

The final models achieved strong macro-F1 scores for four of the five classification tasks:

| Aufgabe | Dummy Macro-F1 | Final Macro-F1 | Accuracy |
|---|---:|---:|---:|
| Küchenregion | 0.0539 | **0.9010** | 0.9060 |
| Restaurantkonzept | 0.2093 | **0.9238** | 0.9520 |
| Öffnungsklasse | 0.0940 | **0.8334** | 0.8640 |
| Serviceklasse | 0.2100 | **0.9602** | 0.9680 |
| Kette vs. unabhängig | 0.4872 | **0.6706** | 0.9600 |

The results show that the platform data is dominated by the `RESTAURANT` concept (**75.7%**), followed by `CAFE_BAKERY` (**11.7%**), `BAR_BISTRO` (**8.6%**) and `IMBISS_QSR` (**4.0%**).

For missing favourite-dish prices, a hierarchical median-imputation approach was evaluated using 5-fold cross-validation and achieved an **MAE of approximately €6.55** and an **RMSE of approximately €19.16**.

## Inhalte

**Notebooks**
- `Sampling_500_Final.ipynb` – reproduzierbare, stratifizierte Stichprobe (n=500) für manuelles Labeling
- `PDA_Dummy_Model_Base.ipynb` – Dummy-Baseline zur Bestimmung des No-Skill-Niveaus
- `LearningCurve_SetFit.ipynb` – Learning Curves zur Untersuchung des benötigten Label-Umfangs
- `SetFIT_GridSearch.ipynb` – Hyperparameter-Grid-Search und Stabilitätsprüfung der SetFit-Modelle
- `Inference.ipynb` – finale Cross-Validation, Fehleranalyse, Modelltraining und Inferenz auf 62.346 Restaurants
- `Predicting_Prices.ipynb` – hierarchische Median-Imputation und Kategorisierung fehlender Preise
- `PDA_Viz.ipynb` – Marktstruktur, Stadtvergleiche, Küchen-Diversität, Segmentierung und Visualisierungen

**Scrapy Crawler**
- `speisekarte.py` – Spider für speisekarte.de
- `items.py` – Item-Schema / Datenmodell
- `parsers.py` – Parser und Helper für Extraktion und Textaufbereitung
- `pipelines.py` – Cleaning- und Export-Pipelines
- `settings.py` – Scrapy Settings, einschließlich AutoThrottle, Retry-Logik und Request-Limits

## Reihenfolge

Scraping → Cleaning & Filtering → Sampling → Manual Labeling → Baseline → Learning Curves → Grid Search → Cross-Validation → Inferenz → Preisimputation → Marktanalyse
