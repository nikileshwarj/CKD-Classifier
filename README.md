CKD Prediction System (Machine Learning + FastAPI)

A web-based Chronic Kidney Disease (CKD) prediction system built using:

Machine Learning (Random Forest)

FastAPI (Backend + REST APIs)

Jinja Templates for UI

JSON-based database for user accounts & prediction storage

This project allows patients and doctors to register, login, make CKD prediction requests, and view historical results.

Features
Machine Learning

Random Forest classifier for CKD prediction

Model trained on clinical dataset

Uses the following clinical features:

Age

Serum Creatinine (sc)

Albumin (al)

Hemoglobin (hemo)

Blood Pressure (bp)

Reports confidence scores & CKD probability

User System

Patient & Doctor roles

Registration & Login

Credential hashing

JSON-based storage for users & predictions

Prediction Output

CKD / No CKD Risk

Risk Level (Low, Moderate, High)

Confidence Score

Probability Breakdown

Timestamp Tracking

Full Prediction History

Project Structure
📦 CKD-Prediction-System
├── main.py                     # FastAPI Application
├── traintest.py                # Model training script
├── accuracy.py                 # Test accuracy evaluation
├── confusionmatrix.py          # CM and classification report
├── ckd_classifier.pkl          # Trained ML Model
├── ckd_vectorizer.pkl          # Scaler / Feature Transformer
├── merged_patient_clinical_data.csv  # Dataset
├── predictions_db.json         # Prediction History DB
├── users_db.json               # User DB
├── templates/                  # Jinja Templates
├── static/                     # CSS + JS Assets
└── README.md                   # Project Documentation

Dataset Information

Input CSV: merged_patient_clinical_data.csv
Contains clinical parameters for CKD classification.

Model achieved:

Accuracy > 98%

Stratified train-test split

Confidence-driven outputs

Refer:

accuracy.py for pure accuracy evaluation

confusionmatrix.py for CM + classification report

API Endpoints
POST /api/register

Registers a new patient or doctor

POST /api/login

Authenticates and returns user info

POST /api/predict

Runs CKD prediction for a given patient

Body parameters:

patient_id
age
sc
al
hemo
bp

GET /api/history/{patient_id}

Returns prediction history for a patient

GET /api/all-predictions

Doctor endpoint for all stored predictions

GET /api/search-patients?query=

Basic patient search utility

GET /

Serves UI frontend

JSON Databases

The system uses file-based storage:

File	Purpose
users_db.json	Stores registered users (patients + doctors)
predictions_db.json	Stores prediction logs with timestamps

Example entry from prediction DB:

{
 "id": 1,
 "patient_id": "PAT001",
 "timestamp": "...",
 "prediction": {...}
}

Model Training

ML script: traintest.py

Pipeline:

Load CSV dataset

Label Encoding (CKD/NotCKD)

StandardScaler transform

RandomForestClassifier

Train-test split (stratified)

Export model as .pkl

Model + Scaler:

ckd_classifier.pkl
ckd_vectorizer.pkl

Setup Instructions

Clone the repo:

git clone <repo-link>
cd CKD-Prediction-System


Install dependencies:

pip install -r requirements.txt


Run server:

uvicorn main:app --reload


Server will start at:

http://localhost:8000/

Requirements

Core libraries:

FastAPI

Uvicorn

joblib

scikit-learn

pandas

numpy

jinja2

Possible Enhancements

Migrating from JSON to SQL/PostgreSQL

JWT Authentication

Docker deployment

Role-based UI dashboard

Improved clinical features

Explainability (SHAP/LIME)

License

This project is for academic and research use.
