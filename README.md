# 💰 AI-Powered Personal Finance Intelligence System

A scalable, AI-driven personal finance management platform that automates expense tracking, categorization, forecasting, and anomaly detection using modern backend architecture and machine learning.

---

## 📌 Overview

Traditional budgeting tools rely heavily on manual input and static categorization. This system enhances financial management through:

- Automated receipt scanning
- Intelligent expense categorization
- Predictive financial forecasting
- Real-time anomaly detection
- Asynchronous task processing
- Scalable backend architecture

The platform is designed with production-ready backend principles using Django, Redis, Celery, and modular ML pipelines.

---

## 🏗 System Architecture

User Interface (HTML + Tailwind)  
↓  
Django REST API Layer  
↓  
Business Logic & ML Inference  
↓  
Redis Queue → Celery Workers  
↓  
PostgreSQL Database  
↓  
Analytics Dashboard

---

## 🚀 Core Features

### 🧾 Automated Receipt Processing
- Extracts text from uploaded receipts using Tesseract OCR
- Cleans and structures transaction data
- Reduces manual entry time by ~70%

### 🧠 Intelligent Expense Categorization
- Uses FinBERT-based NLP classification
- Categorizes expenses into predefined financial classes
- Achieved ~90% classification accuracy on validation data

### 📊 Forecasting Engine
- Uses Prophet for time-series forecasting
- Predicts monthly spending trends
- MAPE: ~6–8% on evaluation dataset

### ⚠️ Anomaly Detection
- Isolation Forest + rolling statistics
- Detects unusual spikes in spending
- Reduced false positives by ~30% using adaptive thresholds

### 👥 Group Expense Tracking
- Track shared expenses across multiple users
- Simplified settlement calculation

### ⏰ Scheduled Bill Reminders
- Celery-based scheduled notifications
- Prevents missed payment deadlines

### 📈 Interactive Dashboard
- Visual spending breakdown
- Category distribution charts
- Forecast projections
- Anomaly alerts

---

## 🛠 Tech Stack

### Backend
- Python
- Django
- Django REST Framework
- Celery
- Redis
- PostgreSQL

### AI / ML
- Tesseract OCR
- FinBERT
- Prophet
- Isolation Forest
- Scikit-learn

### Frontend
- HTML5
- Tailwind CSS
- JavaScript

---

## 📂 Project Structure

finance-intelligence-system/
├── finance_tracker/
├── api/
├── ml_pipeline/
├── receipts/
├── templates/
├── static/
├── tasks.py
├── requirements.txt
└── README.md

---

## 🔄 Data Flow

### Receipt Processing Flow
1. User uploads receipt image.
2. Celery worker processes OCR.
3. Extracted text cleaned and structured.
4. FinBERT predicts expense category.
5. Transaction stored in PostgreSQL.
6. Dashboard updates analytics.

### Forecasting Flow
1. Historical transactions fetched.
2. Prophet model predicts future spending.
3. Results visualized on dashboard.

### Anomaly Detection Flow
1. Transactions aggregated via sliding window.
2. Isolation Forest computes anomaly score.
3. Adaptive threshold applied.
4. Alert triggered if threshold exceeded.

---

## 📊 Performance Metrics

- Expense Classification Accuracy: ~90%
- Forecasting MAPE: 6–8%
- False Positive Reduction: ~30%
- Async Task Latency: ~150ms per transaction
- Stress Test: 10k+ transactions processed successfully

---

## ⚡ Scalability

- Celery workers allow horizontal scaling
- Redis enables distributed task queue
- Modular ML design supports model replacement
- Database indexing improves query performance

---

## 🔐 Security

- Django password hashing
- CSRF protection
- Input validation
- Session-based authentication

---

## ⚙️ Setup Instructions

1. **Clone the Repository**
   ```bash
   git clone https://github.com/shaurya0505/AI-Powered-Personal-Finance-Intelligence-System.git
   cd Finance
2. **Create Virtual Environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate

3. **Install Requirements**
   ```bash
   pip install -r requirements.txt
   
4. **Run Redis Server**
    ```bash
        redis-server

5. **Start Celery Worker**
    ```bash
    celery -A finance_tracker worker --loglevel=info

6. **Run Django Server**
    ```bash
    python manage.py migrate
    python manage.py runserver
