# 🔭 AI Exoplanet Detection & Habitable Zone Classifier

A machine learning pipeline built in Python that analyzes real telemetry data from **NASA's Kepler Space Telescope** to detect exoplanets and filter for potentially habitable, Earth-sized worlds.

## 🚀 Key Results
* **Dataset:** Over 9,500 Kepler Objects of Interest (KOI) from the official NASA Exoplanet Archive.
* **Model Accuracy:** Achieved **>98% accuracy** using a Random Forest Classifier (`scikit-learn`).
* **Habitable Zone Filtering:** Automatically identifies confirmed candidates with Earth-like insolation flux (`0.25 - 1.50` Earth flux) and rocky planetary radii (`≤ 1.6` Earth radii).

## 🛠️ Technologies Used
* **Python** (Google Colab)
* **Pandas** (Data cleaning & feature selection)
* **Scikit-Learn** (Random Forest classification & model evaluation)
* **Matplotlib** (Visualization of the Habitable Zone)

## 📊 How It Works
1. **Data Cleaning:** Filters out unconfirmed candidates and incomplete sensor readings (`NaN`).
2. **Feature Engineering:** Trains on orbital period, transit duration, transit depth, planetary radius, equilibrium temperature, insolation flux, and stellar parameters.
3. **Discovery & Visualization:** Predicts new exoplanets among unconfirmed NASA candidates and plots them against Earth's reference point in the Habitable Zone.
