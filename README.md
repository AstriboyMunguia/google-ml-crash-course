# Google ML Crash Course

Ejercicios de programación del [Machine Learning Crash Course](https://developers.google.com/machine-learning/crash-course) de Google, resueltos en Colab.

## Ejercicios

### 1. Regresión lineal — Tarifas de taxi en Chicago
- **Carpeta:** `linear-regression/`
- **Dataset:** 31,694 viajes de taxi (Chicago, mayo 2022)
- **Modelo:** regresión lineal con Keras
- **Características:** `TRIP_MILES` y `TRIP_MINUTES`
- **Resultado:** RMSE ≈ $3.48 con dos características (vs. ≈ $3.75 con una sola)
- **Aprendizajes:** carga y exploración de datos con pandas, matriz de correlación, entrenamiento con Keras, ajuste de hiperparámetros (learning rate, batch size), evaluación con RMSE.

## Cómo correrlo
Abrir cada `.ipynb` en [Google Colab](https://colab.research.google.com/) y ejecutar las celdas en orden.

