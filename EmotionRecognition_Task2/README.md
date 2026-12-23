<div align="center">

# 🎙️ Emotion Recognition from Speech

### *Teaching a machine to hear how you feel*

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-Keras-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![Librosa](https://img.shields.io/badge/Librosa-Audio-8A2BE2?style=for-the-badge)
![Colab](https://img.shields.io/badge/Google-Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)

**CodeAlpha Machine Learning Internship · Task 2**

</div>

---

## 📌 Overview
A deep learning model that listens to a speech clip and predicts the speaker's emotion, using **MFCC features** and a **CNN + Bidirectional LSTM** network.

| 😐 Neutral | 😌 Calm | 😄 Happy | 😢 Sad | 😠 Angry | 😨 Fearful | 🤢 Disgust | 😲 Surprised |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|

## 🔄 Pipeline
```mermaid
flowchart LR
    A[🎧 Audio] --> B[✂️ Trim silence] --> C[📊 MFCC + Delta] --> D[🧠 CNN] --> E[🔁 BiLSTM] --> F[🎯 Emotion]
```

## 📂 Dataset
| Detail | Value |
|---|---|
| Name | [RAVDESS](https://zenodo.org/records/1188976) (speech audio) |
| Clips | 1440 |
| Actors | 24 |
| License | CC BY-NC-SA 4.0 |

**Speaker-independent split:** actors 1–18 train · 19–20 validation · 21–24 test.
The model is tested on voices it has **never heard**.

## ✨ Highlights
- 🎚️ 40 MFCCs with their deltas
- 🔀 Data augmentation: noise, time shift, pitch shift
- ⏱️ Early stopping and learning rate scheduling
- 💾 Saved model and scaler for reuse

## 📊 Results
📄 Test accuracy and per-class metrics: [classification_report.txt](classification_report.txt)

### 🎵 Sample Audio
![Sample Audio](01_sample_audio.png)

### 📈 Training Curves
![Training Curves](02_training_curves.png)

### 🧩 Confusion Matrix
![Confusion Matrix](03_confusion_matrix.png)

### 🔍 Predictions
![Predictions](04_predictions.png)

## ▶️ How to Run
1. Open `CodeAlpha_EmotionRecognition.ipynb` in **Google Colab**
2. Select `Runtime > Change runtime type > T4 GPU`
3. Click `Runtime > Run all`

## 🗂️ Project Files
| File | Description |
|---|---|
| `CodeAlpha_EmotionRecognition.ipynb` | Full source code |
| `emotion_cnn_lstm_model.keras` | Trained model |
| `scaler.npz` | Feature scaling values |
| `classification_report.txt` | Evaluation metrics |

## 🚀 Future Improvements
- Train on TESS and EMO-DB as well
- Try pretrained speech models such as wav2vec 2.0
- Add a live microphone demo

---

<div align="center">

**Made by [Roshini](https://github.com/rosiee19)** · [LinkedIn](https://linkedin.com/in/roshini-pawar-j-33227a454)

⭐ *Star this repo if you found it useful*

</div>
