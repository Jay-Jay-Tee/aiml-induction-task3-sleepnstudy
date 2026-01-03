# Sleep & Study: Impact of Sleep Habits on Academic Performance  
**GDSC AI/ML Inductions - Beginner Task 3**

![task](https://img.shields.io/badge/Task-Beginner%203-blue)
![type](https://img.shields.io/badge/Type-Regression-brightgreen)
![model](https://img.shields.io/badge/Model-Linear%20Regression-orange)
![metric1](https://img.shields.io/badge/R²-0.33-success)
![metric2](https://img.shields.io/badge/MAE-0.53-success)

---

## 📌 Problem Statement

The goal of this project is to analyze how sleep habits and related lifestyle factors influence a student’s academic performance, and to build a regression model that predicts academic performance based on sleep, stress, and daily functioning indicators.  
The task also aims to explore whether all-nighters are beneficial or detrimental to academic outcomes.

---

## 📂 Dataset

The dataset was collected via a survey and contains responses related to:

- Sleep duration and sleep quality  
- Difficulty falling asleep and night awakenings  
- Daytime fatigue and concentration issues  
- Stress levels and lifestyle habits (device usage, caffeine intake, exercise)  
- Self-reported academic performance  

All responses are categorical and were encoded into **ordinal numeric scales** for analysis.

---

## 🔍 Exploratory Data Analysis (EDA)

EDA was performed to understand trends, variability, and relationships between sleep-related factors and academic performance.

### Key Observations
- The dataset exhibits substantial variability and noise, typical of self-reported survey data.
- Academic performance shows **moderate negative correlations** with indicators of poor sleep hygiene such as fatigue, missed classes, stress, caffeine consumption, and late-night device usage.
- Sleep duration and subjective sleep quality do not show a strong monotonic relationship with academic performance.
- Boxplots reveal significant overlap and variability in sleep hours across performance levels, indicating that sleep duration alone is not a reliable predictor.
- Heatmap analysis suggests that the **functional impact of poor sleep** (fatigue, stress, missed classes) matters more than total sleep hours.

---

## 🧠 Modeling Approach

Since academic performance is an ordered numeric variable, this task was treated as a **regression problem**.

### Model Used
- **Linear Regression**

Linear Regression was chosen as a baseline model due to:
- The ordinal nature of the target variable
- Mostly additive and approximately linear relationships observed in EDA
- High noise and multicollinearity in survey responses

---

## ⚙️ Training & Evaluation

- Data was split into **80% training** and **20% testing** sets.
- The model was trained on encoded sleep and lifestyle features.

### Evaluation Metrics
- R² score  
- Mean Absolute Error (MAE)

---

## 🎯 Results

- **R² score:** 0.33  
- **MAE score:** 0.53  

The model achieved modest R² values (≈ 0.334) and MAE (≈ 0.529), corresponding to roughly half a grade level.  
This is expected given the subjective and noisy nature of the survey data.

A predicted vs actual plot shows **regression toward the mean**, indicating that the model captures general trends but struggles to predict extreme academic outcomes.

---

## 📊 Interpretation of Results

- Linear Regression captures broad performance trends influenced by sleep-related factors.
- The model performs better at identifying **lower academic performance** than distinguishing high performers.
- The results indicate that sleep habits influence academic performance **indirectly**, primarily through fatigue, stress, and missed academic activities, rather than through sleep duration alone.

---

## 🧾 Conclusion

This analysis suggests that while sleep habits are associated with academic performance, **daytime consequences of poor sleep**—such as fatigue, stress, and reduced class attendance—are more predictive than sleep duration or subjective sleep quality alone.

The modest predictive performance highlights the limitations of survey data and reinforces that academic success depends on multiple factors beyond sleep.

---

## 🛠️ Technologies Used

- Python  
- Pandas, NumPy  
- Matplotlib, Seaborn  
- Scikit-learn  
