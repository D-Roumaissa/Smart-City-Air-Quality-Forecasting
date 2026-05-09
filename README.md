# Smart City Air Quality Forecasting: Predicting PM2.5 Levels 🏙️🌬️

### [Live on Google Colab](https://colab.research.google.com/) | [Dataset: UCI Beijing PM2.5]

## 📌 Project Overview

Urbanization has led to increased air pollution, posing significant health risks. This project implements a **Predictive AI Model** designed to forecast PM2.5 concentrations based on meteorological variables. By predicting pollution spikes before they happen, this tool supports **Smart City initiatives** in issuing early health warnings and managing traffic flow.

## ✨ Key Features

* **Time-Series Analysis:** Processing hourly historical pollution data to identify temporal patterns.
* **Seasonal Trend Decomposition:** Breaking down air quality into Trend, Seasonal (daily/monthly), and Residual components using `statsmodels`.
* **Feature Correlation:** Heatmap analysis to visualize the relationship between Temperature, Humidity, Wind Speed, and Particulate Matter.
* **Advanced Regression:** Utilizing a Random Forest Regressor to capture non-linear relationships in weather data.

## 🛠️ Tech Stack

* **Language:** Python 3.x
* **Environment:** Google Colab
* **Libraries:**
* `Scikit-learn`: Model training and evaluation.
* `Pandas & Numpy`: Data manipulation and lag feature engineering.
* `Seaborn & Matplotlib`: Data visualization and Heatmaps.
* `Statsmodels`: Statistical decomposition of time-series data.



## 📊 Data Insights

The model analyzes several key meteorological factors:

* **Dew Point & Temperature:** Impacting the suspension of particles in the air.
* **Pressure:** Identifying stagnant air conditions that trap pollutants.
* **Wind Speed:** Analyzing the "clearing effect" of urban ventilation.

## 📈 Outcome & Results

The model achieved a **Mean Absolute Error (MAE) of 13.6**, demonstrating high reliability in predicting pollution levels.

> **Impact:** This level of accuracy allows for a "Virtual Sensor" network that can trigger public health alerts 1–6 hours in advance of a predicted pollution spike.

## 🚀 How to Run

1. Open the `Smart_City_Air_Quality.ipynb` file in Google Colab.
2. Ensure you have the required libraries installed: `pip install pandas scikit-learn seaborn statsmodels`.
3. Run the cells sequentially to fetch the UCI dataset, train the model, and view the forecasting plots.
4. <img width="887" height="495" alt="20260509_233317" src="https://github.com/user-attachments/assets/74b9127c-373c-4d2b-bad5-7e00ce8ba07f" />
