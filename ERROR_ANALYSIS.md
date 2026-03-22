## 🔍 Error Analysis

This section analyzes failure cases where the model predictions were incorrect or uncertain.

---

### Case 1: Very Short Input
Text: "ok"
Prediction: calm  
Actual: stressed  

Reason:
- Extremely short text provides no emotional signal
- Model relies heavily on text features

Fix:
- Use metadata fallback (stress, energy)
- Detect short text and reduce text weight

---

### Case 2: Ambiguous Expression
Text: "I feel strange today"
Prediction: neutral  
Actual: overwhelmed  

Reason:
- Ambiguous wording
- No strong emotional keywords

Fix:
- Use contextual signals (stress_level, sleep_hours)
- Add sentiment lexicons

---

### Case 3: Conflicting Signals (Text vs Metadata)
Text: "I feel good and ready"
Energy: 2 (low)  
Prediction: focused  
Actual: tired  

Reason:
- Text indicates positive emotion
- Metadata indicates low energy

Fix:
- Introduce weighted decision logic
- Prioritize physiological signals when conflicting

---

### Case 4: Noisy Label
Text: "I am calm after meditation"
Prediction: calm  
Actual: restless  

Reason:
- Label inconsistency in dataset
- Model prediction is actually reasonable

Fix:
- Apply label smoothing
- Use robust training techniques

---

### Case 5: Overfitting to Keywords
Text: "The ocean was peaceful"
Prediction: calm  
Actual: neutral  

Reason:
- Model over-associates "ocean" with calm

Fix:
- Reduce TF-IDF bias
- Use n-grams or embeddings

---

### Case 6: Missing Context
Text: "Better than yesterday"
Prediction: neutral  
Actual: happy  

Reason:
- Requires previous context understanding

Fix:
- Include temporal features
- Use sequence-based models

---

### Case 7: Sarcasm / Hidden Emotion
Text: "Yeah, everything is just perfect"
Prediction: happy  
Actual: stressed  

Reason:
- Sarcasm not captured by TF-IDF

Fix:
- Use advanced NLP models (LSTM/BERT)

---

### Case 8: Low Reflection Quality
Text: vague input  
Prediction: incorrect  

Reason:
- Reflection_quality = vague
- Weak signal

Fix:
- Down-weight low-quality inputs

---

### Case 9: High Stress but Positive Text
Stress: 9  
Text: "I am okay"  

Prediction: calm  
Actual: overwhelmed  

Reason:
- Model trusts text more than stress

Fix:
- Increase weight of stress_level

---

### Case 10: Rare Class Imbalance
Text: rare emotional state  
Prediction: common class  

Reason:
- Imbalanced dataset

Fix:
- Use class weighting
- Oversampling techniques

---

## 📌 Key Insights

- Short and vague text reduces accuracy significantly  
- Conflicting signals (text vs metadata) are major failure points  
- Metadata improves robustness but needs better weighting  
- Noisy labels exist in real-world data  
- TF-IDF struggles with sarcasm and deep context  

---

## 🚀 Improvements

- Use hybrid models (text + structured data)
- Try deep learning (LSTM / BERT)
- Improve decision engine with weighted logic
- Add confidence calibration