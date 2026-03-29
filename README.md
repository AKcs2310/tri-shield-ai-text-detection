# 🛡️ Tri-Shield: AI Text Detection System

A multi-stream ensemble system to detect AI-generated text using semantic, syntactic, and retrieval-based approaches.

## 🚀 Features

* DeBERTa-v3 based semantic classifier with Gradient Reversal Layer (bias reduction)
* Syntactic feature-based Random Forest model
* Retrieval-based detection using FAISS + E5 embeddings
* Late fusion using Logistic Regression
* REST API support for real-time inference

## 📊 Results

* ✅ Accuracy: 85%
* ✅ AUC-ROC: 0.948
* ✅ Gemini detection rate: 85.4%

## 🧠 Architecture

Three independent streams:

1. Semantic (Deep Learning)
2. Syntactic (Feature-based ML)
3. Retrieval (Vector Search)

Final prediction via ensemble fusion.

## 🛠️ Tech Stack

* Python, PyTorch, Transformers
* FAISS, Sentence Transformers
* spaCy, Scikit-learn
* Flask (API)

## ⚙️ Installation

```bash
pip install -r requirements.txt
python -m spacy download en_core_web_sm
```

## ▶️ Run

Open and run:

```
inference.ipynb
```

## 📌 Future Work

* Improve detection for newer models (GPT-5, Grok)
* Expand retrieval dataset
* Deploy as scalable microservice

## 👨‍💻 Author

Ankit Kumar Gupta
