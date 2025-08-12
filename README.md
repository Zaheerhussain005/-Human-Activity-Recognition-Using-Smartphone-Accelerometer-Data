# 📱 Smartphone Human Activity Recognition (HAR) — Machine Learning & PCA

## 📌 Overview
This project is part of my internship under **Professor Mikhail Yu Kataev**, focusing on **Human Activity Recognition** using smartphone sensor data.  
We use the **UCI HAR Dataset**, which contains accelerometer and gyroscope readings from smartphones while subjects performed activities like walking, sitting, and lying down.

**Key Features:**
- 📊 Complete **ML Pipeline** — Data Preprocessing → Model Training → Evaluation
- 🤖 Models: Logistic Regression, SVM (RBF), Random Forest, XGBoost
- 🎯 PCA Dimensionality Reduction to retain 95% variance
- 📈 Achieved **95%+ accuracy** without PCA and comparable results with PCA

---

## 📂 Dataset
**Source:** [UCI HAR Dataset](https://archive.ics.uci.edu/dataset/240/human+activity+recognition+using+smartphones)  

Contains:
- **561 features** from smartphone accelerometer & gyroscope signals  
- **6 activity classes:**  
  - LAYING
  - SITTING
  - STANDING
  - WALKING
  - WALKING_UPSTAIRS
  - WALKING_DOWNSTAIRS  

📌 **Figure: Activity Distribution**
![Activity Distribution](figures/figure_4_1_activity_distribution.png)

---

## 🔬 Methodology
Our pipeline follows these steps:

📌 **Figure: ML Pipeline**
![Pipeline](figures/figure_4_1_vertical_pipeline_diagram.png)

1. **Data Loading** (UCI HAR Dataset)
2. **Data Preprocessing**
   - Train/Test Split
   - Standardization
   - Label Encoding
3. **Model Training**
   - Logistic Regression
   - SVM (RBF)
   - Random Forest
   - XGBoost
4. **Dimensionality Reduction** with PCA (95% variance & fixed component sizes)
5. **Evaluation**
   - Accuracy, Macro-F1
   - Confusion Matrix
   - PCA Variance Curve

---

## 📊 Results

📌 **Table: Model Comparison (No PCA)**
![Table 6.1](figures/table_6_1_model_comparison.png)

📌 **Figure: PCA Variance Curve**
![PCA Variance](figures/figure_5_3_pca_variance_curve.png)

📌 **Figure: Top 20 Feature Importances**
![Feature Importance](figures/figure_6_2_top20_features.png)

📌 **Figure: Side-by-Side PCA vs No PCA**
![Comparison](figures/figure_6_5_no_pca_vs_pca.png)

---

## 📈 Performance Summary
- **Best No-PCA Model:** Logistic Regression — Acc: `0.954869`, Macro-F1: `0.954803`
- **Best PCA Model:** SVM (250 comps) — Acc: `0.952494`, Macro-F1: `0.951626`
- **PCA 95% Variance Components:** 102

---

## 🛠 Installation & Usage

### 1️⃣ Clone Repository
```bash
git clone https://github.com/<your-username>/smartphone-HAR-ML-PCA.git
cd smartphone-HAR-ML-PCA
