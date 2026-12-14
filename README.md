# PropValue-AI

Residential property price prediction across England and Wales using a hybrid Graph Convolutional Network (GCN) and Long Short-Term Memory (LSTM) model.

## Project Overview

The project combines geographical relationships, historical property prices and property characteristics to predict residential transaction prices.

## Dataset

- HM Land Registry Price Paid Data (2019–2025).
- ONS Postcode Directory (November 2025).
- Over 5.8 million property transactions.
- 2,291 postcode districts across England and Wales.

## Methodology

1. Data preprocessing and integration.
2. Exploratory data analysis.
3. Historical sequence preparation.
4. Geographical graph construction.
5. Hybrid GCN-LSTM model implementation.
6. Model training and validation.
7. Model evaluation.

## Results

| Metric | Result |
|---|---:|
| R² | 0.5093 |
| MAE | £112,643 |
| RMSE | £260,747 |
| MAPE | 28.43% |

## Technologies

Python, PyTorch, Pandas, NumPy, Scikit-learn, NetworkX, Matplotlib and Google Colab.

## Repository

The repository contains the individual development notebooks and a complete integrated notebook covering the modelling pipeline, from data preparation to model evaluation.
