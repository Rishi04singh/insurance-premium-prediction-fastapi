# 🚀 Insurance Premium Prediction System

An end-to-end Machine Learning project that predicts insurance premium categories based on user demographics, lifestyle, and financial information.

## 📌 Project Overview

This project demonstrates the complete ML deployment lifecycle:

- Data preprocessing
- Machine learning model training
- REST API development using FastAPI
- Interactive frontend using Streamlit
- Docker containerization
- Cloud deployment

---

## 🛠️ Tech Stack

- Python
- Scikit-learn
- FastAPI
- Streamlit
- Docker
- Uvicorn
- Pandas
- NumPy

---

## 📂 Project Structure

```bash
insurance-premium-prediction-fastapi/
│
├── app.py
├── frontend.py
├── model.pkl
├── requirements.txt
├── Dockerfile
└── README.md
```

---

## 🚀 API Endpoint

### Predict Insurance Premium

```http
POST /predict
```

Example Request:

```json
{
  "age": 30,
  "weight": 70,
  "height": 1.75,
  "income_lpa": 12,
  "smoker": false,
  "city": "Mumbai",
  "occupation": "retired"
}
```

Example Response:

```json
{
  "premium_category": "Medium"
}
```

---

## ⚙️ Run Locally

Clone the repository:

```bash
git clone https://github.com/Rishi04singh/insurance-premium-prediction-fastapi.git
cd insurance-premium-prediction-fastapi
```

Create virtual environment:

```bash
python -m venv venv
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run FastAPI:

```bash
uvicorn app:app --reload
```

Open:

```
http://localhost:8000/docs
```

---

## 🐳 Docker

Build image:

```bash
docker build -t insurance-premium-api .
```

Run container:

```bash
docker run -p 8000:8000 insurance-premium-api
```

---

## ✨ Features

- Machine Learning prediction model
- FastAPI backend
- Interactive Streamlit frontend
- Dockerized deployment
- Swagger API documentation
- Cloud deployment ready

---

## 📈 Future Improvements

- User authentication
- Database integration
- CI/CD pipeline
- Kubernetes deployment
- Monitoring and logging

---

## 👨‍💻 Author

**Rishi Singh**

GitHub: https://github.com/Rishi04singh
