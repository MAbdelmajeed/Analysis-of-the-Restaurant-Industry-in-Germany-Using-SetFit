# Projekt Data Analytics – Struktur der deutschen Gastronomiebranche

This repository contains the code for the project “Struktur der deutschen Gastronomiebranche”. The analysis is based on platform data from speisekarte.de (crawl: November 2025), focusing on structural categories such as Küchenregion, Restaurantkonzept, Serviceklasse, Öffnungsklasse, and Kette vs. unabhängig.
## Inhalte

**Notebooks**
- `Sampling_500_Final.ipynb` – Stichprobe (n=500) für manuelles Labeling
- `PDA_Dummy_Model_Base.ipynb` – Dummy-Baseline (Mehrheitsklasse)
- `LearningCurve_SetFit.ipynb` – Learning Curves (SetFit)
- `SetFIT_GridSearch.ipynb` – Hyperparameter-Grid-Search (SetFit)
- `Inference.ipynb` – finale Evaluation & Inferenz
- `Predicting_Prices.ipynb` – Vorhersage/Kategorisierung der Preise (Lieblingsgericht)
- `PDA_Viz.ipynb` – Visualisierungen & Ergebnisplots

**Scrapy Crawler**
- `speisekarte.py` – Spider für speisekarte.de
- `items.py` – Item-Schema/Datamodel
- `parsers.py` – Parser/Helper für Extraktion und Textaufbereitung
- `pipelines.py` – Cleaning/Export-Pipelines
- `settings.py` – Scrapy Settings

## Reihenfolge 
Scraping → Sampling → Baseline → Learning Curves → Grid Search → Inferenz  

