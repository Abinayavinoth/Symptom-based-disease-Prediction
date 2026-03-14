# Symptom-Based Disease Prediction

## Overview

This project predicts diseases based on symptoms using Natural Language Processing and Machine Learning techniques.

The model is trained on the **Symptom2Disease dataset** and explores multiple approaches including:

* Decision Tree
* Deep Learning (CNN + LSTM)
* Word embeddings using **GloVe**

The goal is to automatically classify diseases from textual symptom descriptions.

---

## Dataset

Dataset used: **Symptom2Disease**

It contains:

* Symptom descriptions written in natural language
* Corresponding disease labels

Dataset Source:
https://www.kaggle.com/datasets/shashanks0410/symptom2disease

Files:

* `train.csv`
* `test.csv`

---

## Project Structure

```
symptom-disease-prediction/
│
├── notebook/
│   └── symptom-based-disease-prediction.ipynb
│
├── data/
│   ├── train.csv
│   └── test.csv
│
├── models/
│   └── saved_models (optional)
│
├── requirements.txt
├── .gitignore
└── README.md
```

---

## Installation

Clone the repository

```
git clone https://github.com/your-username/symptom-disease-prediction.git
cd symptom-disease-prediction
```

Install dependencies

```
pip install -r requirements.txt
```

---

## Running the Project

Open the notebook:

```
jupyter notebook
```

Run:

```
notebook/symptom-based-disease-prediction.ipynb
```

The notebook includes:

1. Data loading
2. Text preprocessing
3. Tokenization
4. Embedding using GloVe
5. Model training
6. Evaluation

---

## Models Used

### 1. Decision Tree

A classical machine learning approach used as a baseline.

### 2. CNN + LSTM

Deep learning architecture combining:

* Convolution layers for feature extraction
* LSTM for sequence understanding

### 3. Word Embeddings

Pretrained **GloVe embeddings (100D)** are used to represent words.

---

## Libraries Used

* Python
* TensorFlow / Keras
* Scikit-learn
* NumPy
* Pandas
* KaggleHub

---

## Future Improvements

* Use BERT or BioBERT for better contextual embeddings
* Deploy model as a web API
* Add a symptom chatbot interface

---

## Author

Abinaya Vinoth