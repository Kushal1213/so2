# 🌙 Sleep Oracle: Anticipating Health & Lifestyle through Data

A modern full-stack Machine Learning project that predicts sleep disorders using machine learning. Built with React, Flask, scikit-learn, and deployed as a web application.

---

## 📌 Problem Statement

Sleep disorders affect millions of people and are often undiagnosed. This project uses machine learning to predict the likelihood of sleep disorders based on features such as physical activity, stress levels, age, and other physiological indicators.

---

## ✨ Features

- **AI-Powered Predictions**: Random Forest classifier trained on sleep health data
- **Beautiful UI**: Modern sleep-themed design with animations (React frontend)
- **Real-time Analysis**: Instant predictions with health recommendations
- **Responsive**: Works perfectly on mobile and desktop
- **RESTful API**: Flask backend with prediction endpoints

---

## 🔍 Project Phases

| Phase | Description |
|-------|-------------|
| **Ideation** | Brainstorming, idea prioritization, and empathy mapping |
| **Planning** | Project planning, timeline, and technology stack selection |
| **Design** | Solution architecture, data flow diagrams, user stories |
| **Development** | Data preprocessing, model training, Flask web app + React frontend |
| **Testing & Submission** | Performance testing, final project report |

---

## 🧠 ML Model

- **Dataset:** Sleep Health and Lifestyle Dataset (374 records, 13 features)
- **Algorithm:** Random Forest Classifier
- **Features used:** Age, Gender, Occupation, Sleep Duration, Sleep Quality, Physical Activity Level, Stress Level, BMI Category, Heart Rate, Daily Steps, Blood Pressure
- **Target:** Sleep Disorder (None / Sleep Apnea / Insomnia)

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Language | Python 3.x, JavaScript |
| ML Libraries | scikit-learn, pandas, numpy |
| Backend | Flask |
| Frontend | React, HTML, CSS, Bootstrap |
| Model Serialization | pickle |
| Notebook | Jupyter Notebook |

---

## 📂 Repository Structure

```
Sleep-Oracle/
├── app/                    # Flask backend
│   ├── app.py
│   ├── model.pkl
│   └── encoders.pkl
├── frontend/                # React (Vite) frontend
│   ├── src/
│   ├── package.json
│   └── vite.config.js
├── dataset/                 # Training data
├── retrain_model.py         # Retrains model.pkl / encoders.pkl
├── requirements.txt
└── render.yaml               # Render Blueprint (backend + frontend)
```

---

## 🚀 Quick Start

### Local Development

```bash
# 1. Clone the repository
git clone https://github.com/Kushal1213/Sleep-Oracle.git
cd Sleep-Oracle

# 2. Install dependencies
pip install -r requirements.txt

# Backend
cd app
python app.py

# Frontend (in a new terminal)
cd frontend
npm install
npm run dev

# 3. Open in browser
# Visit: http://127.0.0.1:5000 (Flask)
# Visit: http://127.0.0.1:5173 (React frontend)
```

### Deploy to Render

This repo is a **Render Blueprint** — one file (`render.yaml`) provisions both the
backend and frontend together, already wired to talk to each other.

1. Push this repo to GitHub.
2. On [dashboard.render.com](https://dashboard.render.com), click **New +** → **Blueprint** and select the repo.
3. Click **Apply**. Render provisions `sleep-oracle-backend` (Flask API) and
   `sleep-oracle-frontend` (static site) automatically.
4. Open the `sleep-oracle-frontend` URL — that's your live app. No env vars or
   manual wiring needed.

See [DEPLOYMENT.md](DEPLOYMENT.md) for full details.

---

## 🔌 API Endpoints

- `POST /predict` - Predict sleep disorder
- `GET /health` - Health check

---

---

## 📄 License

This project was developed as part of a guided project program.
