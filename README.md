# NN-Project1 — IMDB Sentiment Analysis

<p align="left">
  <img src="https://img.shields.io/badge/TensorFlow_%2F_Keras-Deep_Learning-ff6f00?style=for-the-badge&logo=tensorflow&logoColor=white" alt="TensorFlow/Keras" />
  <img src="https://img.shields.io/badge/NLP-Sentiment_Analysis-4f46e5?style=for-the-badge" alt="NLP" />
  <img src="https://img.shields.io/badge/Jupyter-Notebooks-f37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter" />
</p>

Neural network architecture design, preprocessing, training, and evaluation pipeline for binary **IMDB movie review sentiment classification** using TensorFlow/Keras.

## Held-Out Test Results

| Loss | Test Accuracy | Test F1-Score |
| :---: | :---: | :---: |
| `0.3428` | **86.15%** | **0.8593** |

## Training & Evaluation Plots

![Confusion Matrix](results/plots/conf_matrix.png)

![Training History](results/plots/history.png)

## Repository Structure

- `notebooks/eda/data_processing.ipynb` — Text vectorization, dataset splits & preprocessing
- `notebooks/experiment/` — `model_arch.ipynb`, `local_fit.ipynb`, and `colab_fit.ipynb`
- `notebooks/results/results.ipynb` — Evaluation plots and held-out test metrics
- `models/architecture/` — Untrained and best saved `.keras` models
- `results/` — Final `.keras` model, plots, `history.csv`, and `test_score.csv`
