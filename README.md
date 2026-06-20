# 🩺 AI-Powered Hybrid Framework for Health Risk Prediction

> A machine learning system that predicts disease risk from user-reported symptoms and lifestyle factors, with confidence scores and personalized health guidance.

**Mini Project (BIS586)** · Dept. of Information Science & Engineering, JSS Academy of Technical Education, Bengaluru · VTU, 2025–2026

## 👥 Team
- Advika Chaithra
- Anusha B
- Bhavana S
- **Dhriti RR**

*Under the guidance of Mrs. Punitha M, Assistant Professor*

## 📖 Abstract
Most symptom checkers give vague, unranked results with no confidence scores and no actionable next steps. This project builds an AI-powered hybrid framework that combines a **Random Forest classifier** with feature engineering and domain health indicators to predict disease risk — and pairs every prediction with a confidence score and personalized recommendations.

## ❗ Problem It Solves
1. **Vague predictions** — generic checkers list many possible diseases without ranking them
2. **No confidence** — users can't tell how reliable a result is
3. **No actionable advice** — predictions aren't paired with next steps (diet, precautions, when to see a doctor)

## 🎯 Objectives
- Multi-disease risk prediction combining ML with medical guidelines
- Explainable AI (XAI) — surfacing which symptoms drove a prediction, with fairness across age/gender
- Personalized, actionable lifestyle recommendations (not just a diagnosis label)

## 🛠️ Tech Stack
**Frontend:** React.js + Vite
**Backend:** Node.js + Express.js (MVC architecture)
**ML Service:** Python + Flask API, scikit-learn, Pandas, NumPy
**Database:** MongoDB
**Model:** Random Forest Classifier (`n_estimators=600`, `max_depth=18`, balanced class weights)
**Tools:** VS Code, Postman, joblib (model serialization)

## 🏗️ System Architecture
```
React Frontend (Vite)
        ↓  API request (symptoms as JSON)
Node.js Backend (Express + MVC)
        ↓  forwards request
Flask API (Python ML server)
        — loads model.pkl
        — runs preprocessing pipeline
        — predicts via Random Forest
        — generates feature-importance explanation
        ↓  response (prediction + explanation)
Node.js Backend → React Frontend
        ↓
User sees: predicted disease, confidence score, contributing symptoms, health guidance
```

## 📊 Dataset
- ~10,000–15,000 patient cases compiled from public health datasets, medical literature, and synthetic augmentation for underrepresented conditions
- Features: demographics (age, gender, weight), symptoms, medical history
- Preprocessing: missing-value imputation, normalization, one-hot/label encoding, SMOTE for class balance
- Split: 70% train / 15% validation / 15% test

## ✨ Key Features
- Disease prediction with confidence score (e.g., *Anemia — 76% confidence*)
- Feature-importance explanation (which symptoms drove the prediction)
- Personalized health guidance: things to avoid, recommended actions, prevention tips, nutrition guide
- Prediction history tied to user accounts
- Secure auth (registration/login), HTTPS, input validation, data anonymization

## 🧪 Testing
- **Unit tests:** model training/prediction, Flask `/predict` endpoint, Node.js route handlers, React form validation
- **Integration tests:** backend ↔ Flask ML service, frontend ↔ backend, backend ↔ MongoDB, full end-to-end flow
- **System tests:** functional requirements, performance under repeated requests, model accuracy/precision/recall/F1, usability, security, error handling

## 🚧 Challenges & Solutions
| Challenge | Approach |
|---|---|
| Limited real clinical data | Combined public datasets (UCI, Kaggle, WHO) + synthetic augmentation |
| Imbalanced disease classes | SMOTE oversampling + class-weight adjustment |
| Missing/noisy data | Median/mode imputation, outlier detection |
| Model interpretability | SHAP-based feature importance |
| Node.js ↔ Flask latency | Optimized JSON payloads, persistent in-memory model |
| Sensitive health data | Auth, HTTPS, anonymization, access control |

## 🔮 Future Scope
- Expand disease/symptom coverage
- Explore deep learning (Neural Nets, Gradient Boosting) for improved accuracy
- Wearable device integration (real-time heart rate, temperature, SpO2)
- Native mobile app (Android/iOS)
- Multilingual support
- Real-time chatbot assistant
- Doctor/hospital recommendation based on predicted condition

## ⚠️ Disclaimer
This system is for educational and informational purposes only and is not a substitute for professional medical advice.

---
*This was a collaborative mini-project completed by a 4-member team. My contributions focused on [add your specific contribution here, e.g. backend API / model integration / frontend UI].*
