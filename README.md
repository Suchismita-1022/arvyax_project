# 🌿 ArvyaX ML Assignment – Human-Aware AI System

## 🧠 Overview

This project builds an AI system that goes beyond prediction. It understands human emotional states and recommends meaningful actions to guide users toward better mental well-being.

---

## ⚙️ Approach

### 1. Emotional Understanding

- Used TF-IDF for text processing
- Combined with metadata (sleep, stress, energy, etc.)
- Model: `RandomForestClassifier`

### 2. Intensity Prediction

- Treated as classification (1–5 categories)
- Used `RandomForestClassifier`

---

## 🧠 Decision Engine (Core)

A rule-based system designed using:

- Emotional state
- Intensity
- Stress level
- Energy level
- Time of day

**Examples:**

- High stress → breathing exercise *(now)*
- Low energy → rest
- Focused + high energy → deep work

---

## ⚠️ Uncertainty Handling

- Confidence calculated using model probabilities
- If confidence `< 0.6` → marked as uncertain

---

## 📊 Feature Engineering

- Text features (TF-IDF)
- Metadata features (numeric + encoded categorical)
- Combined using sparse matrix

---

## 🧪 Ablation Study

- Text-only model vs Text + metadata
- Observed improvement when metadata included

---

## 📁 Output

Generated `predictions.csv` with:

| Column | Description |
|---|---|
| `predicted_state` | Predicted emotional state |
| `predicted_intensity` | Intensity level (1–5) |
| `confidence` | Model confidence score |
| `uncertain_flag` | Flagged if confidence < 0.6 |
| `what_to_do` | Recommended action |
| `when_to_do` | Timing of the action |

---

## 🚀 How to Run

Install dependencies:

```bash
pip install -r requirements.txt
```

Run notebook or script to generate predictions.