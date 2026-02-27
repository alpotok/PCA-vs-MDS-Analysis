# Dimensionality Reduction of Socioeconomic Indicators (PCA & MDS)

**Date:** 2025-11-27

This repository contains a dimensionality reduction and clustering analysis to evaluate and group 167 countries based on their socioeconomic profiles. The project uses Python to perform Principal Component Analysis (PCA) and Multidimensional Scaling (MDS), alongside K-Means clustering, to clean, process, and visualize multidimensional data spanning child mortality, exports, imports, net income, GDP per capita, life expectancy, fertility, inflation, and healthcare expenditures.

## Data Source
The dataset used in this analysis is sourced from Kaggle (`Country-data.csv`). It contains key socioeconomic and health indicators that describe the overall development level of various countries.

## Technologies
* **Language:** Python / Jupyter Notebook
* **Libraries:** pandas, numpy, scikit-learn, scipy, geopandas, matplotlib, seaborn, plotly, factor_analyzer, pca

## Key Analyses
The analysis is structured into several core sections:

* **Data Preprocessing & EDA:** Inspecting the data for missing values and calculating descriptive statistics (including skewness, kurtosis, and coefficient of variation). Variables such as `income` and `gdpp` were scaled to ensure comparability with other indicators.
* **Multidimensional Scaling (MDS):** Applying both metric and non-metric MDS to map the countries into a lower-dimensional space while preserving the distances and visual similarities between them as accurately as possible.
* **Principal Component Analysis (PCA):** Reducing the dimensionality of the dataset to identify the main directions of data variance, allowing for the interpretation of the dataset in a reduced feature space.
* **Clustering Analysis:** Grouping the countries using the K-Means algorithm based on the transformed data. The quality and separation of the resulting clusters were evaluated using the silhouette score.
* **Visualization & Comparison:** Creating advanced interactive 3D plots using Plotly to compare the results of the three methods. The analysis highlights that while the overall results are similar, non-metric MDS tends to group points more tightly within K-Means clusters compared to PCA.

## Project Structure
* `DimensionalityReduction.ipynb` - The main Jupyter Notebook containing data preprocessing, assumptions testing, dimensionality reduction models, clustering, and interactive visualizations.
* `reports/DimensionalityReduction.html` - The compiled HTML report displaying the final plots and conclusions.
* `data/Country-data.csv` - The raw dataset containing the socioeconomic indicators for the 167 analyzed countries.
