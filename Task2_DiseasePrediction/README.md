<div align="center">

# 🩺 Disease Prediction from Medical Data 🧠

### Machine Learning classification model to predict breast cancer (malignant vs benign)

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge)
![Google Colab](https://img.shields.io/badge/Google_Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)

**🏢 CodeAlpha Machine Learning Internship | Task 2**

</div>

---

## 🚀 Project Overview

Early detection of disease can save lives. This project uses **classification algorithms** to predict whether a tumour is **malignant or benign** from 30 diagnostic measurements. It covers the complete ML workflow: exploration, preprocessing, model comparison, tuning, evaluation and model saving. 📊

## 🎯 Objective

Build and compare machine learning models that predict the likelihood of disease from structured medical data, with a focus on **recall**, because missing a malignant case is costlier than a false alarm. 🏥

## ✨ Key Features

- 🔍 **Exploratory Data Analysis** with class balance, correlation heatmap and box plots
- 🧹 **Leak-free preprocessing** using a stratified split and scaling inside a pipeline
- 🤖 **4 classifiers compared:** Logistic Regression, SVM (RBF), Random Forest, Gradient Boosting
- 🔁 **Stratified 5-fold cross-validation** for reliable model selection
- 🎛️ **Hyperparameter tuning** with GridSearchCV
- 📈 **Detailed evaluation:** accuracy, precision, recall, F1, ROC-AUC, confusion matrix, ROC curves
- 🧠 **Feature importance** to understand what drives predictions
- 💾 **Model saving** with joblib, plus prediction on a new sample

## 🛠️ Technologies Used

| Category | Tools |
|---|---|
| 💻 Language | Python |
| 📊 Data | Pandas, NumPy |
| 🤖 ML | scikit-learn |
| 📈 Visualization | Matplotlib, Seaborn |
| 💾 Persistence | Joblib |
| ☁️ Environment | Google Colab |

**📂 Dataset:** Breast Cancer Wisconsin (Diagnostic), 569 samples and 30 features, built into scikit-learn.

## ⚙️ Installation & Setup

```bash
# Clone the repository
git clone https://github.com/rosiee19/CodeAlpha_Tasks.git
cd CodeAlpha_Tasks/Task2_DiseasePrediction

# Install dependencies
pip install pandas numpy scikit-learn matplotlib seaborn joblib jupyter
```

> 💡 Using Google Colab? All libraries are preinstalled, so no setup is needed.

## ▶️ How to Run

**Option 1: Google Colab ☁️**
1. Upload `CodeAlpha_DiseasePrediction.ipynb` to [Google Colab](https://colab.research.google.com)
2. Click **Runtime → Run all**

**Option 2: Locally 💻**
```bash
jupyter notebook CodeAlpha_DiseasePrediction.ipynb
```

## 📊 Model Performance

Evaluated on a held-out test set of 114 samples:

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|---|---|---|---|---|---|
| Logistic Regression | 96.5% | 97.5% | 92.9% | 95.1% | 0.996 |
| SVM (RBF) | 97.4% | 100% | 92.9% | 96.3% | 0.996 |
| Random Forest | 97.4% | 100% | 92.9% | 96.3% | 0.994 |
| Gradient Boosting | 96.5% | 100% | 90.5% | 95.0% | 0.995 |

**🔑 Key Insights**
- ✅ All models reach roughly 96–97% accuracy with ROC-AUC above 0.99
- 🎯 Differences between models are small on this test size, so simpler models hold up well
- 📏 Tumour size and shape-irregularity features (e.g. *worst perimeter*, *worst concave points*) were the strongest predictors

## 📸 Screenshots & Output

<!-- Add your own screenshots from Colab after running the notebook -->

| Confusion Matrix | ROC Curves |
|---|---|
| ![Confusion Matrix](images/confusion_matrix.png) | ![ROC Curve](images/roc_curve.png) |

| Feature Importance | Correlation Heatmap |
|---|---|
| ![Feature Importance](images/feature_importance.png) | ![Heatmap](images/heatmap.png) |

## 🔮 Future Enhancements

- 🩸 Apply the same pipeline to Diabetes and Heart Disease datasets
- 🔎 Add SHAP explanations for model interpretability
- 🌐 Build a simple web app for interactive predictions
- ✅ Validate on external datasets

> ⚠️ **Disclaimer:** This is an educational project and not a medical diagnostic tool.

## 👩‍💻 Author

**Roshini J**
🎓 B.Tech Artificial Intelligence & Data Science, Vel Tech

[![GitHub](https://img.shields.io/badge/GitHub-rosiee19-181717?style=for-the-badge&logo=github)](https://github.com/rosiee19)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Roshini_J-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/roshini-pawar-j-33227a454)
[![Email](https://img.shields.io/badge/Email-jroshini801@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:jroshini801@gmail.com)

<div align="center">

⭐ If you found this project useful, please give it a star! ⭐

</div>
