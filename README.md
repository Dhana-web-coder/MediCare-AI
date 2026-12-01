🏥 MediCare AI — Disease Prediction & Healthcare Recommendation System

An experimental machine learning-based healthcare application that analyzes patient information and symptoms to generate disease predictions using a trained Machine Learning model.

🌐 Live Demo

🚀 Live Application: "Open MediCare AI" (https://YOUR-STREAMLIT-DEPLOYMENT-URL)

«Replace the link above with your actual deployed application URL after deployment.»

---

📌 Project Overview

MediCare AI is a healthcare prediction application developed using Python, Streamlit, Flask, and Machine Learning. It analyzes selected patient information and symptoms to generate an experimental disease prediction.

The application integrates a Machine Learning model with a Flask API and a Streamlit user interface to provide an interactive experience.

This project is developed for educational and demonstration purposes.

✨ Features

- 🩺 Disease Prediction — Predicts a possible disease based on entered patient details and symptoms.
- 📊 Prediction Confidence — Displays the model's prediction confidence score.
- 📝 Patient Registration — Stores patient information.
- 📋 Prediction History — Records and displays previous prediction results.
- 📈 Health Analytics — Provides healthcare data analysis and visualization.
- 👨‍⚕️ Doctor Recommendation — Includes doctor recommendation functionality.
- 📅 Appointment Management — Supports appointment-related records.
- 💊 Medicine Information — Includes a medicine-related information section.
- 🔌 Flask API — Connects the ML model with the application.
- 🗄️ SQLite Database — Stores application records.
- 🖥️ Interactive Dashboard — Built using Streamlit.

🧠 Machine Learning

The project uses a trained Random Forest Classification model for experimental disease prediction.

Input Features

- Fever
- Cough
- Fatigue
- Difficulty Breathing
- Age
- Gender
- Blood Pressure
- Cholesterol Level

Model

- Random Forest Classifier
- Scikit-learn
- Pandas
- Joblib

«Model confidence is not equivalent to clinical accuracy. The model has not been established as a medically validated diagnostic system.»

🛠️ Tech Stack

Technology| Purpose
Python| Programming Language
Streamlit| User Interface
Flask| REST API
Scikit-learn| Machine Learning
Pandas| Data Processing
Joblib| Model Loading
SQLite| Database
Git & GitHub| Version Control

📂 Project Structure

Healthcare_Recommendation_System/
│
├── MediCare_AI/
│   ├── app.py
│   ├── api.py
│   ├── medicare.db
│   └── pages/
│
├── data/
│   └── Cleaned_Dataset.csv
│
├── healthcare_model.pkl
├── train_model.py
├── test_app_model.py
├── requirements.txt
└── README.md

⚙️ Installation & Setup

1. Clone the Repository

git clone YOUR-GITHUB-REPOSITORY-URL

2. Navigate to Project Folder

cd Healthcare_Recommendation_System

3. Create Virtual Environment

python -m venv venv

4. Activate Virtual Environment (Windows)

.\venv\Scripts\activate

5. Install Dependencies

pip install -r requirements.txt

6. Run Flask API

Open a terminal:

cd MediCare_AI
python api.py

The API runs at:

"http://127.0.0.1:5000"

7. Run Streamlit Application

Open another terminal from the project root and run:

streamlit run MediCare_AI/app.py --server.port 8505

Open the application:

"http://localhost:8505"

🔗 API Endpoint

Home Endpoint

GET /

Returns API status.

Prediction Endpoint

POST /predict

Accepts patient information and returns the experimental predicted disease, confidence score and warning.

🔐 Disclaimer

MediCare AI is an educational machine learning project.

- Predictions are experimental.
- Model confidence does not represent the probability of a medically correct diagnosis.
- The application is not a substitute for a qualified healthcare professional.
- Do not use this application to make medical decisions or determine emergency treatment.

👩‍💻 Developer

Developed as a Machine Learning and Healthcare Data Analytics project.

🔗 Project Links

- Live Demo: "MediCare AI" (https://YOUR-STREAMLIT-DEPLOYMENT-URL)
- GitHub Repository: "View Source Code" (YOUR-GITHUB-REPOSITORY-URL)

---

⭐ If you find this project interesting, feel free to explore the repository.
