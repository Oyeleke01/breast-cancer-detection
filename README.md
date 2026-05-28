# 🎗️ Breast Cancer Detection

## Overview
End-to-end machine learning project to classify breast tumours 
as **Benign or Malignant** using the Wisconsin Diagnostic Breast 
Cancer (WDBC) dataset.

## Results
| Model | Accuracy | Recall |
|---|---|---|
| Dummy Classifier (baseline) | 63.0% | — |
| Logistic Regression | 95.6% | 0.93 |
| KNN | 93.9% | 0.91 |
| Random Forest | 96.5% | 0.93 |
| SVM | 94.7% | 0.93 |
| **XGBoost (tuned)** | **97.4%** | **0.95** |

## Why Recall Matters
In medical ML projects **Recall is more important than Accuracy** — 
missing a malignant case is far more dangerous than a false alarm.

## Project Structure
