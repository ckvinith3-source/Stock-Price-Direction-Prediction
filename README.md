# Stock-Price-Direction-Prediction
Stock Price Direction Prediction using Logistic Regression

# Stock Price Direction Prediction Using Logistic Regression

This project predicts whether the stock price of HDFC will go **UP or DOWN** on the next trading day using historical stock data. It applies **Logistic Regression** with advanced **feature engineering**, including **lag features** and a **threshold-based target**, to improve prediction accuracy.

---

## Table of Contents

1. [Project Overview](#project-overview)  
2. [Dataset](#dataset)  
3. [Features](#features)  
4. [Target Variable](#target-variable)  
5. [Modeling](#modeling)  
6. [Evaluation](#evaluation)  
7. [Usage](#usage)  
8. [Requirements](#requirements)  
9. [Results](#results)  
10. [Author](#author)

---

## Project Overview

Stock market prediction is inherently noisy. This project focuses on **predicting the direction of the stock price** (UP or DOWN) instead of exact values.  
To improve accuracy, it uses:

- Lag features to incorporate previous day trends  
- Threshold-based target to filter small/noisy price changes  

---

## Dataset

- Source: Historical HDFC stock data CSV  
- Date range: 01-08-2018 to 30-07-2020  
- Columns include: `DATE`, `OPEN`, `HIGH`, `LOW`, `CLOSE`, `PREV. CLOSE`, `VOLUME`  

---

## Features

The model uses the following features:

| Feature | Description |
|---------|-------------|
| OPEN    | Opening price of the day |
| HIGH    | Highest price of the day |
| LOW     | Lowest price of the day |
| CLOSE   | Closing price of the day |
| VOLUME  | Number of shares traded |
| PRICE_CHANGE | CLOSE - OPEN |
| VOLATILITY | HIGH - LOW |
| MA_5    | 5-day moving average |
| MA_10   | 10-day moving average |
| CLOSE_LAG1 | Previous day closing price |
| VOLUME_LAG1 | Previous day traded volume |

---

## Target Variable

The target variable is `TARGET`:

- **1** → Next day price goes **UP** significantly  
- **0** → Next day price goes **DOWN** or insignificant change  

Threshold for “significant movement”: **0.5% of closing price**.

---

## Modeling

- **Algorithm:** Logistic Regression  
- **Preprocessing:**
  - StandardScaler for feature scaling
  - Train-test split (80%-20%)
- **Improvements for accuracy:**
  - Lag features
  - Threshold-based target
  - Balanced class weight  

---

## Evaluation

The model is evaluated using:

- Accuracy  
- Classification report  
- Confusion matrix (visualized with Matplotlib)  

**Confusion matrix** shows correct vs incorrect predictions.

---

## Usage

1. Clone the repository:
```bash
git clone <repository-url>
