# Daily-Provincial-Hotspot-Forecasting
Deep learning models for daily provincial hotspot count forecasting in Indonesia using NASA MODIS Active Fire data.
Daily Provincial Hotspot Count Forecasting in Indonesia
This repository contains the source code for the research "Comparative Evaluation of Deep Learning Architectures for Daily Provincial Hotspot Count Forecasting in Indonesia."
Dataset

Source: NASA FIRMS – MODIS Active Fire
Satellites: Terra and Aqua
Period: 2016–2025
Coverage: 34 provinces in Indonesia

Models
-Dense Baseline
-CNN-LSTM
-CNN-GRU
-LSTM-GRU
-Persistence
-Seasonal Naive

Evaluation Metrics
MAE, RMSE, and R².

Best Model
CNN-LSTM achieved the best overall performance:
-MAE: 1.249488
-RMSE: 9.232348
-R²: 0.099128

Notebooks
-Data Preprocessing
-Deep Learning Model Training
-Model Evaluation and Comparison
