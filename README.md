Exohub Matrix

Exohub Matrix is a machine learning project that predicts the Earth Similarity Index (ESI) of exoplanets using astrophysical features. The project trains regression models on known exoplanet data and applies them to Kepler and TESS mission datasets to identify the most Earth-like planetary candidates.

Features
Predicts Earth Similarity Index (ESI) using supervised machine learning.
Handles missing values through mean imputation.
Implements multiple regression models for comparison:
Random Forest Regressor
Support Vector Regressor (SVR)
Evaluates model performance using:
R² Score
Mean Squared Error (MSE)
Ranks exoplanets from Kepler and TESS datasets based on predicted ESI.
Identifies the most potentially habitable exoplanets.
Dataset

The project uses three datasets:

HWC Dataset – Training data containing known exoplanets and their Earth Similarity Index.
Kepler Dataset – Confirmed Kepler exoplanets for prediction.
TESS Dataset – Confirmed TESS exoplanets for prediction.
Input Features

The model uses planetary and stellar characteristics including:

Planet Radius
Orbital Period
Semi-Major Axis
Eccentricity
Inclination
Surface Temperature
Equilibrium Temperature
Gravity
Density
Stellar Temperature
Stellar Luminosity
Stellar Radius
Stellar Mass
Habitable Zone Parameters

Target Variable

Earth Similarity Index (ESI)
Tech Stack
Python
Pandas
NumPy
Matplotlib
Scikit-learn
Machine Learning Pipeline
Load and preprocess the datasets.
Select relevant planetary and stellar features.
Replace missing values using mean imputation.
Split the training dataset into train and test sets.
Train regression models:
Random Forest Regressor
Support Vector Regressor (SVR)
Evaluate model performance using R² Score and Mean Squared Error.
Predict ESI values for Kepler and TESS exoplanets.
Rank planets according to predicted Earth Similarity Index.
Model Evaluation

The project compares different regression algorithms based on:

R² Score
Mean Squared Error (MSE)

The trained model with better predictive performance is used to estimate Earth Similarity Index values for unseen exoplanets.

Results

The trained model successfully predicts Earth Similarity Index values for exoplanets from the Kepler and TESS missions.

Among the highest-ranked candidates identified are:

Kepler-296 e
TRAPPIST-1 e

These planets achieve some of the highest predicted ESI scores, making them promising candidates for further habitability studies.

Project Structure
Exohub_Matrix/
│
├── ESI.ipynb              # Complete training and prediction pipeline
├── hwc.csv                # Training dataset
├── kepler.csv             # Kepler mission dataset
├── TESS.csv               # TESS mission dataset
└── README.md
Getting Started
Clone the repository
git clone https://github.com/<your-username>/Exohub_Matrix.git
cd Exohub_Matrix
Install dependencies
pip install pandas numpy matplotlib scikit-learn
Run the notebook

Open:

ESI.ipynb

using Jupyter Notebook or Google Colab and execute the cells sequentially.

Future Improvements
Add additional regression models such as XGBoost and LightGBM.
Perform hyperparameter tuning for improved accuracy.
Integrate NASA Exoplanet Archive APIs for real-time predictions.
Build an interactive dashboard for exploring exoplanet rankings.
Visualize feature importance and model explainability using SHAP.
License

This project is intended for educational and research purposes.# Exohub_Matrix
