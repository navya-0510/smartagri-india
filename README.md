# 🌱 SmartAgri India: Agricultural Data Analysis & Machine Learning

An exploratory data analysis and machine learning project studying agricultural patterns across Indian districts by integrating crop yield, soil moisture, and rainfall data.

## 📌 Project Overview

Agriculture in India is highly dependent on climatic and environmental conditions. Variations in rainfall and soil moisture can significantly affect agricultural productivity.

**SmartAgri India** analyzes district-level agricultural and environmental data to identify patterns, understand climate-related agricultural risks, segment districts into environmental zones, and build machine learning models for crop yield prediction.

The project combines data analysis, statistical techniques, clustering, and predictive modelling to explore the relationship between agricultural productivity and environmental factors.

---

## 🎯 Objectives

- Analyze crop yield patterns across Indian districts.
- Study changes in soil moisture between 2022 and 2023.
- Analyze rainfall patterns and rainfall deficits.
- Identify districts potentially exposed to rainfall-related agricultural risks.
- Perform clustering to identify distinct environmental/agricultural zones.
- Build machine learning models for crop yield prediction.
- Evaluate the contribution of environmental features to predictive performance.

---

## 📊 Datasets

The analysis uses multiple datasets:

| Dataset | Description |
|---|---|
| Crop Yield Data | District-level crop production and agricultural information |
| Soil Moisture 2022 | Soil moisture measurements for 2022 |
| Soil Moisture 2023 | Soil moisture measurements for 2023 |
| Rainfall Data | District-level rainfall information |

The datasets were integrated using state and district information, with matching procedures used to handle naming inconsistencies.

> Due to dataset size, raw CSV files are not included in this repository.

---

## ⚙️ Project Workflow

### 1. Data Cleaning & Integration
- Data preprocessing and cleaning
- Handling missing values
- Standardizing state and district names
- Matching records across datasets
- Integrating crop yield, soil moisture, and rainfall information

### 2. Exploratory Data Analysis (EDA)
- Crop yield distribution analysis
- Soil moisture comparison across years
- Rainfall pattern analysis
- District-level agricultural analysis
- Correlation and statistical exploration

### 3. Statistical Analysis
- Spearman correlation analysis
- Kruskal-Wallis testing
- Comparative analysis of soil moisture and rainfall patterns

### 4. Clustering
K-Means clustering was used to segment districts into environmental/agricultural zones based on selected features.

The resulting clusters represent broad patterns such as:

- Wet and humid zones
- Dry and arid zones
- Seasonal high-variation zones
- Moderate environmental zones

### 5. Machine Learning

Random Forest Regression was used to predict crop yield.

Different feature combinations were evaluated to understand the impact of environmental variables.

Model evaluation included grouped cross-validation to assess generalization across districts and states.

### 6. Rainfall Risk Analysis

Rainfall deficits were analyzed to identify districts experiencing below-normal rainfall and assess their potential agricultural exposure.

---

## 📈 Key Findings

- Soil moisture showed a decline between 2022 and 2023 across a substantial number of states.
- Rainfall analysis identified regions experiencing below-normal rainfall.
- Districts were segmented into four descriptive environmental clusters using K-Means.
- Environmental features improved crop yield prediction performance compared with crop-only models.
- Crop-related features remained important predictors, while rainfall and soil moisture provided additional predictive information.

---

## 🤖 Machine Learning Models

### Random Forest Regression

Random Forest Regression was used to model crop yield using different combinations of features.

Feature groups explored included:

- Crop-related features
- Soil moisture features
- Rainfall features
- Agricultural area features
- State-related information

### Model Evaluation

Models were evaluated using:

- R² Score
- Grouped Cross-Validation
- Permutation Feature Importance

The project also evaluated generalization across unseen districts and states.

---

## 🛠️ Technologies Used

- **Python**
- **Pandas**
- **NumPy**
- **Matplotlib**
- **Seaborn**
- **Scikit-learn**
- **Jupyter Notebook**

---

## 📂 Repository Structure

```text
SmartAgri-India/
│
├── data/
│   └── README.md
│
├── notebooks/
│   └── SmartAgri_India_241032041_final.ipynb
│
├── report/
│   └── SmartAgri_India_Report_241032041_refined.docx
│
├── screenshots/
│
├── .gitignore
├── requirements.txt
└── README.md
```

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/navya-0510/smartagri-india.git
cd smartagri-india
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Download and place the datasets

Place the required datasets inside the `data/` directory.

Refer to [`data/README.md`](data/README.md) for dataset information and file requirements.

### 4. Run the notebook

Open the Jupyter Notebook located in:

```text
notebooks/SmartAgri_India_241032041_final.ipynb
```

Run the notebook cells to reproduce the analysis.

---

## ⚠️ Limitations

- The analysis is observational and does not establish causal relationships between environmental factors and crop yield.
- Dataset periods differ, limiting direct temporal comparisons across all datasets.
- District-level data integration may introduce matching inconsistencies.
- Machine learning performance may vary across unseen geographical regions.
- Environmental conditions and agricultural practices are complex and cannot be fully captured by the available features.

---

## 👩🏻‍💻 Author

**Navya**


---

⭐ If you find this project interesting, feel free to explore the notebook and report.
