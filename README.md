# adidas-nike-brand-preference
# Predicting Consumer Brand Preference: Adidas vs Nike

## Project Overview

In the highly competitive sportswear market, understanding what drives consumer brand preference between industry giants Adidas and Nike has significant commercial value. Accurate classification of consumer preference enables brands to refine targeting, product positioning, and marketing strategy.

This project applies machine learning classification techniques to predict consumer brand preference between Adidas and Nike, using sales and consumer data processed with PySpark and visualised with Tableau.

---

## Problem Statement

Can we predict which brand — Adidas or Nike — a consumer is likely to prefer, based on purchasing behaviour and market data?

---

## Dataset

- **Source:** Publicly available sales and consumer dataset (Kaggle)
- **Features include:** Sales figures, product categories, regional data, pricing, consumer demographics, and purchase history
- **Target variable:** Brand preference (binary: Adidas / Nike)

---

## Methodology

1. **Exploratory Data Analysis (EDA)** — sales trend analysis, regional breakdowns, brand performance comparison
2. **Data Preprocessing** — handled using PySpark for distributed data processing, feature engineering, train/test split
3. **Classification Modelling** — machine learning classifiers applied to predict brand preference
4. **Visualisation** — Tableau dashboards built to communicate market share trends and consumer preference insights
5. **Evaluation Metrics** — Accuracy, Precision, Recall, F1-Score

---

## Technologies Used

- **Language:** Python 3
- **Big Data Processing:** PySpark (Apache Spark)
- **Libraries:** pandas, NumPy, Scikit-Learn, Matplotlib
- **Visualisation:** Tableau
- **Environment:** Jupyter Notebook

---

## Key Findings

- Clear regional variation in brand preference — geographic location was a strong predictor
- Price sensitivity differed significantly between Adidas and Nike consumer segments
- PySpark enabled efficient processing of large-scale sales data that would be slower to handle with pandas alone
- Tableau dashboards revealed actionable market share trends across product categories and regions

---

## About

This project was completed as part of an MSc in Data Science (Distinction) at Coventry University, 2023–2024.

**Author:** Niranjana Thirunavukkarasu
**LinkedIn:** www.linkedin.com/in/niranjanathirunavukkarasu
