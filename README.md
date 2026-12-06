# 4SF25CI033_ASSESSMENT
# Flight Price Prediction — EDA & Feature Engineering

## Overview
This project performs data cleaning, Exploratory Data Analysis (EDA), and Feature Engineering on the **Indian Domestic Flight Fare dataset** (`10,683` records, `11` features) to uncover key ticket pricing drivers and prepare clean, model-ready features.

## Files in Repository
- `flight_price.csv` — Original raw dataset
- `flight_price_processed.csv` — Cleaned and feature-engineered dataset (`10,461` rows)
- `flight_price_eda_fe.ipynb` — Complete Python notebook with code and visualizations
- `README.md` — Project documentation

## Data Cleaning Summary
- Removed **1** record with missing `Route` and `Total_Stops`.
- Removed **220** exact duplicate rows.
- Removed **1** invalid record (`5m` duration for a 2-stop flight).
- Standardized inconsistent text (`'No Info'` → `'No info'`).
- Verified high-fare outliers (up to ₹79,512) as legitimate Business Class fares and retained them.

## Key EDA Insights
- **Price Distribution:** Right-skewed with a mean of **₹9,026** and median of **₹8,266** (range: ₹1,759 – ₹79,512).
- **Stops Drive Fares ($r = 0.60$):** Median fares rise from **₹4,667** (`non-stop`) to **₹10,262** (`1 stop`) and **₹12,723** (`2 stops`).
- **Carrier Tiers:** Full-Service Carriers average **₹10,734**, more than double Low-Cost Carriers (**₹5,350**).
- **Seasonality:** Fares peak in **March** (mean ₹10,693), drop in **April** (mean ₹5,767), and rebound in **May–June**.
- **Route Distance:** Long routes (`Delhi → Cochin`, mean ₹10,462) cost more than twice as much as short regional routes (`Chennai → Kolkata`, mean ₹4,790).

## Engineered Features
- **Date & Time:** `Date`, `Month`, `Year`, `Journey_Weekday`, `Is_Weekend`, `Departure_hour`, `Departure_min`, `Arrival_hour`, `Arrival_min`, `Dep_Time_Bucket`, `Is_Overnight_Arrival`
- **Duration & Stops:** `Duration_Mins`, `Duration_Category`, `Total_Stops` (numeric `0–4`), `Avg_Leg_Duration_Mins`
- **Domain & Encoding:** `Airline_Tier`, `Route_Corridor`, `Corridor_Flight_Count`, and One-Hot Encoded features for `Airline`, `Source`, and `Destination`
