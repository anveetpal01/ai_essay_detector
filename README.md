# 🤖 AI Essay Detector for Educators

A machine learning-powered tool designed to help teachers identify whether a student essay is **human-written or AI-generated**. This project combines **classical stylometric analysis** with **state-of-the-art transformer models (DistilBERT)** and provides a deployable interface for real-world usage.

---

## 📌 Problem Statement

With the rapid rise of AI writing tools like ChatGPT, educators face challenges in distinguishing between human-written and AI-generated essays. This project aims to provide a **probabilistic detection tool** to assist teachers in maintaining academic integrity.

---

## 🎯 Key Features

* 🔍 Detects AI-generated vs Human-written essays
* ⚙️ Combines **Classical ML + Deep Learning**
* 📊 Stylometric feature analysis (writing style patterns)
* 🤖 Fine-tuned **DistilBERT model** for contextual understanding
* 🌐 Deployable UI using **Gradio**
* ⚡ Fast inference + interpretable insights

---

## 🧠 Approach

### 1. Classical Machine Learning (Stylometric Analysis)

Extracted features:

* Average sentence length
* Sentence length variance (burstiness)
* Average word length
* Type-token ratio (vocabulary diversity)
* Punctuation density

Models used:

* Logistic Regression
* Random Forest

---

### 2. Deep Learning (Transformer Model)

* Model: `distilbert-base-uncased`
* Fine-tuned on labeled dataset (AI vs Human text)
* Handles contextual and semantic patterns

---

## 📊 Dataset

* Kaggle: **LLM Detect AI Generated Text**
* DAIGT-v2 dataset (augmented)

### Data Processing:

* Combined datasets
* Cleaned & standardized schema
* Stratified train/validation/test split (70/15/15)

---

## 🏗️ Project Structure

```bash
ai-essay-detector/
│
├── data/              # Raw & processed datasets
├── notebooks/         # Colab notebooks
├── src/               # Core logic (features, models)
├── models/            # Saved trained models
├── app/               # Gradio UI
├── README.md
```

---

## ⚙️ Tech Stack

* Python
* HuggingFace Transformers
* PyTorch
* Scikit-learn
* Datasets
* Gradio

---

## 🚀 Training Details

* Epochs: 3
* Learning Rate: 2e-5
* Batch Size: 16
* Optimizer: AdamW
* Evaluation Metric: F1 Score

---

## 📈 Model Performance (Example)

| Model               | Accuracy | F1 Score |
| ------------------- | -------- | -------- |
| Logistic Regression | ~0.75    | ~0.74    |
| Random Forest       | ~0.78    | ~0.77    |
| DistilBERT ⭐        | ~0.90+   | ~0.90+   |

---

## ⚠️ Limitations

* May flag non-native English writing as AI-generated
* Performance depends on dataset diversity
* Cannot guarantee 100% accuracy (probabilistic model)
* AI writing models evolve rapidly (concept drift)

---

## 🌐 Deployment

The model can be deployed using **Gradio** and hosted on **HuggingFace Spaces**.

---

## 🧪 Example Usage

```python
predict("This essay discusses the importance of education...")
```

Output:

```
Human (Confidence: 0.87)
```

---

## 📢 Disclaimer

> This tool is a probabilistic indicator and should **not be used as definitive proof** of AI usage. It is intended to assist educators, not replace human judgment.

---

## 🔮 Future Improvements

* Chunk-based long text handling (>512 tokens)
* Ensemble of classical + transformer models
* Explainability (SHAP/LIME)
* Multilingual support
* Real-time classroom integration

---

## 👨‍💻 Author

* Built as part of ML/AI portfolio project
* Focus: Real-world applicability + deployable ML systems

---

## ⭐ If you like this project

Give it a ⭐ on GitHub and feel free to contribute!

---
