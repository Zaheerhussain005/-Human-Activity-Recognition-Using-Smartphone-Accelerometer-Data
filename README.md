# 📱 Human Activity Recognition Using Smartphone Accelerometer Data

## 📌 Project Title
**Analysis of Smartphone Accelerometer Data for Human Movement Recognition**

---

## 👨‍🏫 Internship Supervisor
**Professor Kataev**

---

## 🧑‍💻 Intern
**Zaheer Hussain**

---

## 📁 Project Overview
This internship focuses on analyzing smartphone accelerometer and gyroscope data to recognize and interpret different human physical activities, such as walking, standing, and sitting. The objective is to preprocess the dataset, analyze sensor measurements across activities, and visualize meaningful patterns using Python in a Jupyter-based environment.

---

## 📦 Dataset

**Name:** Human Activity Recognition with Smartphones  
**Source:**
- [Kaggle Dataset Link](https://www.kaggle.com/datasets/uciml/human-activity-recognition-with-smartphones)
- [UCI ML Repository Link](https://archive.ics.uci.edu/dataset/240/human+activity+recognition+using+smartphones)

**Details:**
- Accelerometer and gyroscope data from Samsung Galaxy S II smartphones.
- Collected from 30 participants performing 6 activities.
- Measurements include 561 features derived from raw signals.

---

## ⚙️ Tools and Environment

| Tool         | Purpose                         |
|--------------|----------------------------------|
| Google Colab | Cloud-based Jupyter environment |
| Pandas       | Data manipulation               |
| NumPy        | Numerical computations          |
| Matplotlib   | Visualization                   |
| Seaborn      | Statistical plots               |

---

## 📋 Project Steps

### ✅ Step 1: Environment Setup
- Work in **Google Colab** (no local installation needed).
- Import required libraries: Pandas, NumPy, Matplotlib, Seaborn.

### ✅ Step 2: Load and Explore Dataset
- Download dataset from UCI or Kaggle.
- Understand the structure: training/testing sets, labels, feature names.
- Merge datasets and assign readable labels.

### ✅ Step 3: Preprocessing
- Assign column names using `features.txt`.
- Map activity labels (e.g., 1 → WALKING).
- Combine train and test sets into one clean DataFrame.
- Check and handle missing values (if any).

### ✅ Step 4: Statistical Analysis
- Group by activity and subject to compute:
  - Mean
  - Standard Deviation
  - Max, Min
- Derive insights from numerical comparisons.

### ✅ Step 5: Data Visualization
- Line charts: activity trends over time
- Bar charts: average sensor values by activity
- Heatmaps: feature correlations
- Pair plots: activity classification patterns

### ✅ Step 6: Reporting & Documentation
- Write a clear, concise **project report**.
- Include markdown explanations in your notebook.
- Document key insights with labeled graphs.

### ✅ Step 7: Deliverables
- ✅ Jupyter Notebook (well-commented)
- ✅ Final Project Report (PDF format)
- ✅ Internship Presentation Slides (PPT or PDF)

---

## 📊 Activities Recognized

1. WALKING  
2. WALKING_UPSTAIRS  
3. WALKING_DOWNSTAIRS  
4. SITTING  
5. STANDING  
6. LAYING

---

## 💡 Optional Bonus (If Time Permits)

### Machine Learning Model
- Train a simple model to predict activity using:
  - Random Forest
  - SVM
  - k-NN
- Evaluate model performance (accuracy, precision, recall).
- Use `train_test_split` and `confusion_matrix`.

---

## 📌 Final Output Goals

- A cleaned and well-explained Google Colab Notebook.
- A detailed report with:
  - Dataset description
  - Statistical analysis
  - Graphs and interpretation
- A short presentation for internship evaluation.

---

## 📅 Timeline Estimate

| Week | Tasks                                      |
|------|--------------------------------------------|
| 1    | Environment setup, dataset loading         |
| 2    | Preprocessing and labeling                 |
| 3    | Statistical analysis and basic visualization |
| 4    | Finalize notebook, write report, make presentation |

---

## 📧 Contact

For any queries, reach out via:  
**Email:** zaheer.hussain@example.com  
**Supervisor:** Professor Kataev, MISIS

---

## ✅ Status
**🟢 In Progress / 🔴 Pending Approval / ✅ Completed**  
_(Update status accordingly)_

