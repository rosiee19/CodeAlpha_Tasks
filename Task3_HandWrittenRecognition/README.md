<div align="center">

# ✍️ Handwritten Character Recognition using CNN 🧠

### Deep Learning project built for the **CodeAlpha Machine Learning Internship** 🚀

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-Keras-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-Metrics-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=plotly&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)

</div>

---

## 🚀 Project Overview

This project builds a **Convolutional Neural Network (CNN)** that recognizes handwritten digits (0–9) from images. It uses the classic **MNIST** dataset and covers the complete machine learning workflow: data loading, preprocessing, model building, training, evaluation, visualization and model export. 📊

The whole project runs from a single Jupyter/Colab notebook, so anyone can reproduce it with one click. ⚡

---

## 🎯 Objective

- 🔍 Identify handwritten characters from 28×28 grayscale images
- 🧠 Apply image processing and deep learning with a CNN
- 📈 Evaluate the model with standard classification metrics
- 💾 Save the trained model and result visualizations for reuse

---

## ✨ Key Features

- 📥 **Automatic dataset loading** – MNIST is downloaded through Keras, no manual upload needed
- 🧹 **Preprocessing** – pixel normalization and channel reshaping
- 🏗️ **CNN architecture** – Conv2D + MaxPooling layers, Dropout and Dense layers
- 📉 **Training monitoring** – accuracy and loss curves for train and validation data
- 🧪 **Evaluation** – test accuracy, classification report and confusion matrix
- 🖼️ **Prediction preview** – sample predictions marked green (correct) or red (wrong)
- 📦 **One-click export** – results are zipped and downloaded at the end

---

## 🛠️ Technologies Used

| Category | Tools |
|---|---|
| 💻 Language | Python |
| 🧠 Deep Learning | TensorFlow, Keras |
| 📊 Evaluation | scikit-learn |
| 🔢 Data Handling | NumPy |
| 📈 Visualization | Matplotlib, Seaborn |
| ☁️ Environment | Google Colab / Jupyter Notebook |

---

## 🏗️ Model Architecture

```
Input (28×28×1)
   ↓
Conv2D (32, 3×3, ReLU) → MaxPooling2D (2×2)
   ↓
Conv2D (64, 3×3, ReLU) → MaxPooling2D (2×2)
   ↓
Flatten → Dropout (0.5)
   ↓
Dense (128, ReLU)
   ↓
Dense (10, Softmax)  →  Predicted digit
```

---

## ⚙️ Installation & Setup

**Option 1: Google Colab (recommended) ☁️**
No installation needed. Just upload the notebook to [Google Colab](https://colab.research.google.com).

**Option 2: Run locally 💻**

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/CodeAlpha_HandwrittenCharacterRecognition.git
cd CodeAlpha_HandwrittenCharacterRecognition

# 2. Install dependencies
pip install tensorflow scikit-learn matplotlib seaborn numpy notebook
```

---

## ▶️ How to Run

1. 📂 Open `CodeAlpha_HandwrittenCharacterRecognition.ipynb` in Colab or Jupyter
2. ▶️ Click **Runtime → Run all** (in Jupyter: **Kernel → Restart & Run All**)
3. ⏳ Wait for training to finish
4. 📥 `results.zip` downloads automatically with all outputs

---

## 📊 Model Performance

The model is evaluated on the 10,000-image MNIST test set. The notebook reports:

- ✅ Test accuracy
- 📋 Precision, Recall and F1-score for every digit (`classification_report.txt`)
- 🔥 Confusion matrix (`03_confusion_matrix.png`)

> 📌 Exact figures are generated when you run the notebook. See `classification_report.txt` in the results folder.

---

## 📸 Screenshots & Output

Running the notebook produces these files:

| 🖼️ Output | 📝 Description |
|---|---|
| `01_sample_images.png` | Sample training images with labels |
| `02_training_curves.png` | Accuracy and loss over epochs |
| `03_confusion_matrix.png` | Per-class prediction performance |
| `04_predictions.png` | Sample predictions (green = correct, red = wrong) |
| `classification_report.txt` | Test accuracy and per-class metrics |
| `handwritten_cnn_model.keras` | Trained model for reuse |

### Sample Images
![Sample Images](results/01_sample_images.png)

### Training Curves
![Training Curves](results/02_training_curves.png)

### Confusion Matrix
![Confusion Matrix](results/03_confusion_matrix.png)

### Predictions
![Predictions](results/04_predictions.png)

---

## 📁 Project Structure

```
📦 CodeAlpha_HandwrittenCharacterRecognition
 ┣ 📓 CodeAlpha_HandwrittenCharacterRecognition.ipynb
 ┣ 📂 results
 ┃ ┣ 🖼️ 01_sample_images.png
 ┃ ┣ 🖼️ 02_training_curves.png
 ┃ ┣ 🖼️ 03_confusion_matrix.png
 ┃ ┣ 🖼️ 04_predictions.png
 ┃ ┣ 📄 classification_report.txt
 ┃ ┗ 🧠 handwritten_cnn_model.keras
 ┗ 📄 README.md
```

---

## 🔮 Future Enhancements

- 🔤 Extend to letters using the **EMNIST** dataset
- 📝 Recognize full words and sentences with a **CRNN** (sequence modeling)
- 🎨 Build a drawing interface to test predictions live
- 🔧 Tune hyperparameters and try data augmentation
- 🌐 Deploy the model as a web app

---

## 👩‍💻 Author

**Your Name**

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/your-username)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/your-profile)

🎓 Machine Learning Intern at **CodeAlpha**

---

<div align="center">

⭐ If you found this project helpful, please give it a star! ⭐

</div>
