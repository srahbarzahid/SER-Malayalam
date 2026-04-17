# 🎙️ Speech Emotion Recognition for Malayalam using Deep Learning

## 📌 Overview
This project focuses on building a **Speech Emotion Recognition (SER) system for the Malayalam language** using **Deep Learning (CNN)** techniques. The system analyzes speech signals and classifies them into different emotional states such as *happy, sad, angry, fear, neutral, surprise,* and *disgust*.

Unlike many existing systems that focus on English or other major languages, this project addresses the **low-resource language problem** by developing a custom Malayalam dataset and training a high-performance model.

---

## 🚀 Key Features
- 🎧 Emotion detection from Malayalam speech
- 🧠 Deep Learning based CNN model
- 📊 Feature extraction using Librosa
- 🔁 Data augmentation for better accuracy
- 📈 Achieved **~99.9% accuracy**
- 🔍 Real-time emotion prediction support
- 📉 Performance evaluation using confusion matrix, precision, recall, F1-score

---

## 🧠 System Architecture


---

## 📂 Dataset

- Custom dataset created due to lack of Malayalam SER datasets  
- 📁 **443 original audio files (.wav)**  
- 🔁 Augmented dataset: **4422 audio samples**

### 🎭 Emotions Covered
- Angry  
- Happy  
- Sad  
- Fear  
- Disgust  
- Surprise  
- Neutral  

### 📌 Dataset Details
- Collected from Malayalam movies  
- Recorded using **Audacity**  
- Sampling rate: **44.1 kHz**  
- Background noise removed using external tools  

---

## 🛠️ Technologies Used

### 💻 Programming & Tools
- Python  
- Jupyter Notebook  
- Audacity  

### 📚 Libraries
- NumPy  
- Pandas  
- Librosa  
- Scikit-learn  
- TensorFlow / Keras  

---

## 🔍 Feature Extraction Techniques

- Zero Crossing Rate (ZCR)  
- Chroma STFT  
- Root Mean Square (RMS)  
- MFCC (Mel Frequency Cepstral Coefficients)  
- Mel Spectrogram  

---

## 🔄 Data Augmentation Techniques

- Time Stretching  
- Pitch Shifting  
- Noise Injection  
- Speed Perturbation  
- Amplitude Scaling  
- Random Cropping  

---

## 🧠 Model Architecture

- 1D Convolutional Neural Network (CNN)
- 4 Convolutional Layers
- Max Pooling Layers
- Dense Layers
  - ReLU Activation
  - Softmax Output

---

## 📊 Results & Performance

- ✅ Accuracy: **~99.9%**
- 📉 Confusion Matrix used for evaluation

### 📊 Metrics
- Precision  
- Recall  
- F1 Score  
- Support  

### 📌 Observations
- High accuracy for:
  - Surprise  
  - Anger  
  - Neutral  
  - Sad  
- Performance improved with data augmentation  

---

## ⚡ Live Prediction

```python
pred = LivePredictions(model_path, file_path)
pred.load_model()
pred.make_predictions()
