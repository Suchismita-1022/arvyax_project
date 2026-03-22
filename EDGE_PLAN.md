## 📱 Edge Deployment Plan

### 🎯 Goal
Deploy the system on-device (mobile / offline) to provide real-time emotional guidance.

---

## 🧠 Model Choice

- Current: RandomForestClassifier
- Reason:
  - Lightweight
  - Fast inference
  - Works well with structured + TF-IDF features

---

## 🚀 Deployment Approach

1. Convert model using:
   - ONNX (Open Neural Network Exchange)
   - OR joblib/pickle for lightweight apps

2. Integrate into:
   - Android app (via Kotlin + backend)
   - Flask/FastAPI local server

3. Input pipeline:
   - User enters journal text
   - Sensor inputs (sleep, stress, etc.)

---

## ⚡ Optimizations

### 1. Model Size Reduction
- Limit TF-IDF features (e.g., 300 → 150)
- Reduce number of trees in RandomForest

---

### 2. Latency Optimization
- Preload model in memory
- Use batch prediction when possible

---

### 3. Memory Efficiency
- Use sparse matrix representation
- Avoid storing full dataset on device

---

## ⚖️ Trade-offs

| Factor | Trade-off |
|------|----------|
| Smaller model | Lower accuracy |
| Faster inference | Less complex reasoning |
| Offline mode | No real-time updates |

---

## 🧠 Robustness Strategy

### Short Text
- Detect input length
- Use metadata fallback

---

### Missing Values
- Fill with default or mean values

---

### Conflicting Signals
- Lower confidence score
- Trigger uncertain_flag

---

### Low Confidence Cases
- Provide safe suggestions (e.g., breathing, rest)

---

## 📲 On-Device Workflow

User Input → Preprocessing → Model → Decision Engine → Output

---

## 🌱 Future Improvements

- Replace TF-IDF with embeddings
- Use TinyML models
- Add personalization layer
- Continuous learning from user feedback