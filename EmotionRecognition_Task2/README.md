# 🎙️ Emotion Recognition from Speech

**CodeAlpha Machine Learning Internship - Task 2**

A deep learning model that recognizes human emotions from speech audio using MFCC features and a CNN-LSTM network.

## 📌 Objective
Classify a speech clip into one of 8 emotions: neutral, calm, happy, sad, angry, fearful, disgust, surprised.

## 📂 Dataset
[RAVDESS](https://zenodo.org/records/1188976) speech audio: 1440 clips from 24 actors. The notebook downloads it automatically. The dataset is licensed CC BY-NC-SA 4.0.

## ⚙️ Approach
1. Load audio, trim silence, fix length to 3 seconds
2. Extract 40 MFCCs and their deltas
3. Augment training data (noise, time shift, pitch shift)
4. Train a CNN + Bidirectional LSTM model
5. Evaluate on actors the model has never heard (actors 21-24)

## 🛠️ Tech Stack
Python, TensorFlow / Keras, Librosa, Scikit-learn, Matplotlib, Seaborn

## ▶️ How to Run
1. Open `CodeAlpha_EmotionRecognition.ipynb` in Google Colab
2. Select `Runtime > Change runtime type > T4 GPU`
3. Click `Runtime > Run all`

## 📊 Results
Test accuracy and per-class metrics are in [classification_report.txt](classification_report.txt).

### Sample Audio
![Sample Audio](01_sample_audio.png)

### Training Curves
![Training Curves](02_training_curves.png)

### Confusion Matrix
![Confusion Matrix](03_confusion_matrix.png)

### Predictions
![Predictions](04_predictions.png)

## 🚀 Future Improvements
- Train on TESS and EMO-DB along with RAVDESS
- Use pretrained speech models such as wav2vec 2.0
- Add a live microphone demo
