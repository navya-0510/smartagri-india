# SmartAgri India 🌱
### Agricultural Data Analytics for Climate-Aware Crop Yield Insights

SmartAgri India is a data analytics and machine learning project that integrates crop yield, soil moisture, and rainfall datasets to explore agricultural patterns across Indian districts.

The project investigates relationships between agricultural productivity and climatic conditions, identifies district-level agro-climatic zones, evaluates crop yield prediction models, and analyzes rainfall deficit exposure.

---

## 🎯 Project Objectives

- Integrate agricultural datasets from multiple sources at district level.
- Analyze soil moisture variations across years.
- Explore relationships between rainfall, soil moisture, and crop yield.
- Identify agro-climatic zones using clustering.
- Predict crop yield using machine learning.
- Analyze district-level rainfall deficit and agricultural exposure.

---

## 📊 Dataset Overview

The project combines four datasets:

| Dataset | Description |
|---|---|
| Crop Yield Data | Crop production and yield information across districts |
| 2022 Soil Moisture | District-level soil moisture observations for 2022 |
| 2023 Soil Moisture | District-level soil moisture observations for 2023 |
| Rainfall Data | District-level rainfall actuals and normal values |

The integrated dataset contains:

- **1,926 district-crop records** used in the final analysis
- **422 districts**
- **30 crops**
- **22 states**

Data integration includes district-name standardization, alias mapping, fuzzy matching, and matching audits.

---

## 🔍 Project Workflow

### 1. Data Integration & Cleaning
- Load and inspect multiple agricultural datasets.
- Standardize state and district names.
- Match district records across datasets.
- Handle missing values and unmatched district records.
- Create a unified analytical dataset.

### 2. Exploratory Data Analysis (EDA)
- Analyze crop yield distributions.
- Study soil moisture patterns.
- Compare soil moisture between 2022 and 2023.
- Explore rainfall patterns and departures from normal.
- Visualize agricultural and climatic trends.

### 3. Statistical Analysis
- Use Spearman correlation to investigate relationships between climate variables and crop yield.
- Analyze differences in crop yield across climatic zones.
- Apply the Kruskal-Wallis test for statistical comparison.

### 4. Agro-Climatic Clustering
K-Means clustering is applied to district-level climatic features.

Features include:

- Mean soil moisture
- Soil moisture variability
- Dry-period share
- Seasonal soil moisture
- Normal monsoon rainfall
- Normal post-monsoon rainfall
- Wet-day share

The analysis identifies four broad climatic clusters:

- Wet / Humid
- Dry / Arid
- Seasonal (High-Swing)
- Moderate

### 5. Crop Yield Prediction
A Random Forest Regression model is used to predict crop yield.

The project evaluates different feature combinations:

- Crop only
- Crop + soil and rainfall variables
- Crop + area + soil and rainfall variables
- Crop + State

Evaluation uses grouped cross-validation to test generalization across unseen districts and states.

### 6. Rainfall Deficit Analysis
The rainfall analysis examines:

- Monsoon rainfall departure from normal
- Post-monsoon rainfall departure from normal
- Districts experiencing significant rainfall deficits
- Crop area exposed to rainfall deficit

---

## 🤖 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Scikit-learn
- Jupyter Notebook

### Machine Learning & Statistical Techniques

- Exploratory Data Analysis
- Spearman Correlation
- K-Means Clustering
- Random Forest Regression
- GroupKFold Cross-Validation
- Permutation Feature Importance
- Kruskal-Wallis Test
- Feature Engineering
- Data Integration and Matching

---

## 📈 Key Findings

### Soil Moisture Analysis

Average soil moisture decreased from approximately **18.16 in 2022 to 17.32 in 2023**.

The analysis identified lower average soil moisture in a majority of the states included in the comparison.

### Rainfall Deficit Exposure

The rainfall analysis identified:

- **312 districts** with monsoon rainfall at least 20% below normal.
- Approximately **52.5% of cropped area** exposed to rainfall deficit.

### Agro-Climatic Zones

K-Means clustering identified four distinct climatic groups based on soil moisture and rainfall characteristics.

### Crop Yield Prediction

The Random Forest model achieved an **R² of approximately 0.87** in the unseen-district evaluation, demonstrating predictive performance across districts not represented in training folds.

---

## 📂 Project Structure

```text
smartagri-india/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── notebooks/
│   └── SmartAgri_India.ipynb
│
├── data/
│   └── README.md
│
├── report/
│   └── SmartAgri_India_Report.docx
│
└── screenshots/
    └── project_visualizations.png