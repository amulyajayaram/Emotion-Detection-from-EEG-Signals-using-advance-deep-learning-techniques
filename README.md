# Emotion-Detection-from-EEG-Signals-using-advance-deep-learning-techniques
A complete end to end EEG emotion recognition system built using Python and TensorFlow. This project includes DNN, LSTM, GRU, BiLSTM, Hybrid DNN LSTM, Hybrid DNN GRU, and a Transformer model for classifying emotions from EEG FFT features. The code covers preprocessing, model training, evaluation, confusion matrix visualization, and prediction.


This repository contains a complete implementation of EEG based emotion classification using advanced deep learning models. The project includes preprocessing, training, evaluation, visualization, and prediction. It supports the research work titled:

**“Emotion Detection from EEG Signals using Advanced Deep Learning Techniques,” ICRAIS 2025.**


## Introduction

Emotion recognition from EEG signals is an important task in affective computing. This project uses FFT features extracted from EEG recordings and compares different neural network architectures to classify emotional states into three classes:

* Negative
* Neutral
* Positive

The goal is to study how different deep learning models perform on the same EEG dataset.

---

##  Models Implemented

The following architectures are developed, trained, and evaluated:

1. Deep Neural Network
2. LSTM
3. GRU
4. BiLSTM
5. Hybrid DNN plus LSTM
6. Hybrid DNN plus GRU


Each model uses:

* Early stopping
* Learning rate scheduling
* Model checkpointing
* Accuracy and loss tracking

---

##  Dataset

The dataset used in this project is `emotion.csv`, containing FFT based EEG features and an emotion label for each sample.

Preprocessing steps include:

* Checking missing values
* Label encoding
* Scaling (for DNN models)
* Train, validation, and test splits
* Reshaping for RNN or hybrid models

---

##  Project Structure

```
EEG-Emotion-Recognition/
│
├── models/                     Saved best model files (.h5)
├── plots/                      Training curves and confusion matrices
├── emotion.csv                 Dataset (not included)
├── main.ipynb or main.py       Full implementation code
└── README.md
```

---

##  Installation

Install dependencies:

```
pip install numpy pandas matplotlib seaborn tensorflow scikeras scikit-learn
```

---

##  How to Run

1. Place `emotion.csv` inside the project folder
2. Open the notebook or script
3. Run all code cells to load data and train models
4. Best performing models are saved automatically in the `models` folder

---



##  Evaluation Metrics

Each model outputs:

* Training and validation accuracy
* Training and validation loss
* Test accuracy
* Classification report (precision, recall, f1 score)
* Normalized confusion matrix

These metrics help compare the effectiveness of each architecture.

---

##  Research Reference

This repository supports the work submitted to ICRAIS 2025:

```
Amulya J
Emotion Detection from EEG Signals using Advanced Deep Learning Techniques
ICRAIS 2025
```

Please cite the above work if this implementation is used in academic studies or publications.

---

## 1 License

This project is released under the MIT License.
Users are free to use, modify, and distribute the code with proper attribution.

---


