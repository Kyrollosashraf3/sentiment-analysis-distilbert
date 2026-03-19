# 🧠 Sentiment Analysis using Transformers (Hugging Face)

## 📌 Overview
This project implements a **Deep Learning NLP pipeline** for sentiment analysis on Google Play Store reviews using **Transformer-based models (DistilBERT / DeBERTa)**.

The system classifies user reviews into:
- 🔴 Negative (0)
- ⚪ Neutral (1)
- 🟢 Positive (2)

Built with modern tools used in industry:
- 🤗 Hugging Face Transformers
- PyTorch
- Scikit-learn
- Datasets API

---

## 🚀 Features
- End-to-end NLP pipeline (Data → Tokenization → Training → Evaluation)
- Transformer-based fine-tuning
- Custom evaluation metrics (Accuracy, F1, Precision, Recall)
- Early stopping for better generalization
- Confusion Matrix visualization
- Ready for deployment (via Hugging Face pipeline )

---

## 📂 Dataset
- Source: Google Play Store Reviews  
- Columns used:
  - `content`: Review text
  - `score`: Rating (1–5)

### 🎯 Label Mapping:
| Score | Sentiment |
|------|----------|
| 1–2  | Negative (0) |
| 3    | Neutral (1) |
| 4–5  | Positive (2) |

---

## ⚙️ Tech Stack

- Python 🐍
- PyTorch 🔥
- Hugging Face Transformers 🤗
- Scikit-learn 📊
- Matplotlib / Seaborn 📈

---

## 🧪 Model

### Base Model:
- `distilbert-base-uncased` (lightweight)
- Option to upgrade → `microsoft/deberta-v3-base` (recommended)

### Training Configuration:
- Epochs: 5  
- Batch size: 16  
- Learning rate: 2e-5  
- Weight decay: 0.01  
- Early stopping enabled  

---

## 🔄 Pipeline

Text → Tokenizer → Input IDs → Transformer Model → Predictions



---

## 📊 Evaluation Metrics

- Accuracy  
- F1 Score (weighted)  
- Precision  
- Recall  

### Example Results:
- Accuracy ≈ 0.76 – 0.78  
- F1 Score ≈ 0.73  

---

## 📉 Confusion Matrix

Used to analyze:
- Class imbalance  
- Misclassification patterns  

---

## Author
Kyrollos Ashraf
