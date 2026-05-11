# Predictive Maintenance Analytics – Engine RUL Estimation

This repository contains an end-to-end predictive maintenance pipeline designed to estimate the **Remaining Useful Life (RUL)** of turbofan engines using the NASA CMAPSS FD001 dataset.

Accurately predicting RUL allows for proactive maintenance, reducing unexpected downtime and optimizing the supply chain for replacement parts. This directly contributes to Equipment Health Monitoring and MRO (Maintenance, Repair, and Operations) efficiency.

## 🚀 Project Highlights

- **Data Exploration**: Explored NASA CMAPSS turbofan sensor data to model equipment degradation and predict Remaining Useful Life (RUL).
- **Feature Engineering**: Engineered time-based rolling features (window sizes of 5 cycles) to capture the complex, time-dependent degradation patterns of engines.
- **Machine Learning**: Trained a Random Forest Regressor achieving strong predictive accuracy (evaluated via RMSE and R²), demonstrating robust predictive analytics capabilities.
- **Actionable Insights**: Visualized sensor trends, correlation heatmaps, and feature importance to provide actionable insights for maintenance engineers.
- **Agile Deployment**: Packaged the full pipeline in a well-documented Jupyter notebook, reflecting the ability to develop and deploy analytical solutions in an agile environment.

## 📚 Dataset
This project uses the publicly available [NASA CMAPSS (Commercial Modular Aero-Propulsion System Simulation) Dataset](https://archive.ics.uci.edu/ml/datasets/CMAPSS+Jet+Engine+Simulated+Data). 
Specifically, it uses the **FD001** subset which records simulated engine degradation under single operating conditions and one fault mode (HPC Degradation). The notebook is configured to download this dataset automatically.

## 🧩 Notebook Structure

1. **Data Loading and RUL Computation**: Computes the true Remaining Useful Life for training sets based on the maximum cycles of each engine.
2. **Exploratory Data Analysis (EDA)**: Plots degradation trends across sensors and visualizes feature correlations.
3. **Feature Engineering**: Generates rolling mean features for sensor readings and drops invariant columns to enhance model training.
4. **Model Training**: Uses `GroupShuffleSplit` to avoid data leakage between engines and trains a `RandomForestRegressor`.
5. **Feature Importance**: Extracts and visualizes the top 10 most influential predictors.
6. **Test Set Prediction**: Evaluates on unseen test engines and visualizes Actual vs. Predicted RUL over time.

## ⚙️ How to Run

### Option 1: Google Colab (Recommended)
1. Navigate to [Google Colab](https://colab.research.google.com/).
2. Click **Upload** and select the `predictive_maintenance.ipynb` file from this repository.
3. Select **Runtime -> Run all**. The notebook will automatically download the dataset and execute the entire pipeline.

### Option 2: Local Environment
Ensure you have Python 3.8+ installed along with `pip`.

1. Clone this repository and navigate to the folder.
2. Install the required dependencies:
   ```bash
   pip install jupyter pandas numpy matplotlib seaborn scikit-learn
   ```
3. Launch Jupyter Notebook:
   ```bash
   jupyter notebook predictive_maintenance.ipynb
   ```
4. Run all cells to see the results and visualizations.

## 🛠 Technology Stack
- **Language**: Python 3
- **Data Manipulation**: `pandas`, `numpy`
- **Machine Learning**: `scikit-learn`
- **Data Visualization**: `matplotlib`, `seaborn`
- **Environment**: Jupyter Notebook / Google Colab
