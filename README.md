# 🍷 Wine Quality Analysis and Prediction  

This project explores the **Wine Quality dataset** (red and white wines) to analyze chemical properties, visualize distributions, and build machine learning models for predicting wine quality.  

The analysis includes **exploratory data analysis (EDA), data visualization, feature correlation, and regression modeling** using various algorithms.  

---

## 📂 Project Structure  

```
.
├── codes.ipynb                         # Jupyter notebook with analysis and modeling
├── winequality-red.csv                 # Red wine dataset
├── winequality-white.csv               # White wine dataset
├── wine_quality_red_cleaned.csv        # Cleaned red wine dataset
├── wine_quality_combined.csv           # Combined dataset (red + white)
├── model_feature_importance_comparison.csv # Exported model feature importance
├── Wine Dashboard.pbix                 # Power BI dashboard (detailed insights)
├── requirements.txt                    # Python dependencies
```

---

## 📊 Dataset  

The dataset comes from the **UCI Machine Learning Repository**.  
- **Red Wine Dataset**: 1,599 samples  
- **White Wine Dataset**: 4,898 samples  
- Each record contains physicochemical features (e.g., acidity, alcohol) and a **quality score (0–10)** given by wine tasters.  

---

## 🔎 Key Steps  

### 1. Data Exploration & Cleaning  
- Checked for missing values  
- Summary statistics and dataset shape  
- Feature histograms  

### 2. Visualization  
- **Quality distribution** for red & white wines  
- **Correlation heatmaps**  
- **Boxplots** (alcohol content vs. wine quality)  
- **Mean feature values grouped by quality**  

### 3. Combined Dataset  
- Added a `type` column (`red` or `white`)  
- Combined datasets for side-by-side analysis  
- Compared **average quality** and **alcohol content** by wine type  

### 4. Feature Correlation  
- Pearson (linear) and Spearman (nonlinear) correlations with target `quality`  

### 5. Machine Learning Models  
Implemented and compared multiple regressors:  
- **Linear Regression**  
- **Decision Tree Regressor**  
- **Random Forest Regressor**  
- **XGBoost Regressor**  

**Evaluation Metrics**:  
- Mean Squared Error (MSE)  
- R² Score  

Exported **feature importances** for further visualization in Power BI.  

---

## 📈 Dashboards (Power BI)  

Two dashboards are included:  
- **Dashboard.pbix** → General dataset insights  
- **Wine Dashboard.pbix** → Deeper analysis with model comparison & feature importance  

---

## 🛠️ Tech Stack  

- **Python** (pandas, numpy, matplotlib, seaborn, scikit-learn, xgboost)  
- **Jupyter Notebook**  
- **Power BI**  

---

## 🚀 How to Run  

1. Clone the repository  
   ```bash
   git clone https://github.com/yourusername/wine-quality-analysis.git
   cd wine-quality-analysis
   ```
2. Install dependencies  
   ```bash
   pip install -r requirements.txt
   ```
3. Open the notebook  
   ```bash
   jupyter notebook codes.ipynb
   ```
4. Explore the dashboards using Power BI Desktop.  

---

## 📌 Results  

- **Alcohol** and **volatile acidity** were found to be strong predictors of wine quality.  
- Random Forest and XGBoost outperformed Linear Regression in prediction accuracy.  
- Exported results support interactive visual exploration in Power BI.  

---

## 📚 References  

- [Wine Quality Dataset – UCI ML Repository](https://archive.ics.uci.edu/ml/datasets/wine+quality)  
- Scikit-learn documentation  
- XGBoost documentation  

---

## ✨ Author  

👤 **Krishnamoorthy Juttoo Chandrasekaran**  
- Master’s in Artificial Intelligence (Germany)  
- Interested in Data Science, Analytics, and AI applications  
