# Insurance Premium Category Prediction

An end-to-end Machine Learning project that predicts an individual's insurance premium category based on personal, lifestyle, income, and location-related information.

The project uses a trained Machine Learning model integrated with a **FastAPI backend** and a **Streamlit frontend** to provide an interactive prediction experience.

## Project Overview

The application collects user information, performs feature engineering and input validation, and sends the processed features to a trained ML model to predict the insurance premium category.

## Features

- Predicts insurance premium categories using a trained ML model.
- Interactive user interface built with Streamlit.
- FastAPI backend for handling prediction requests.
- Input validation using Pydantic.
- Automatic BMI calculation.
- Age group classification.
- Lifestyle risk classification based on BMI and smoking status.
- City tier classification based on location.
- API health-check endpoint.
- Modular project structure.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- FastAPI
- Streamlit
- Pydantic
- Uvicorn
- Requests
- Pickle

## Project Architecture

```text
Insurance_premium_prediction/
│
├── config/
│   └── city_tier.py
│
├── model/
│   ├── model_1.pkl
│   └── predict.py
│
├── schema/
│   └── user_input.py
│
├── app.py
├── frontend.py
├── requirements.txt
├── .gitignore
├── README.md
└── Dockerfile
```

## Input Features

The model uses the following information:

| Feature | Description |
|---|---|
| Age | Age of the individual |
| Weight | Weight in kilograms |
| Height | Height in meters |
| Income LPA | Annual income in lakhs |
| Smoker | Smoking status |
| City | City of residence |
| Occupation | Current occupation |

### Feature Engineering

The application automatically derives additional features:

- **BMI:** Calculated using weight and height.
- **Age Group:** Classifies users into young, adult, middle-age, and senior groups.
- **Lifestyle Risk:** Determines risk category using BMI and smoking status.
- **City Tier:** Classifies cities into Tier 1, Tier 2, and Tier 3.

## Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the Project Directory

```bash
cd Insurance_premium_prediction
```

### 3. Create a Virtual Environment

```bash
python -m venv myenv
```

### 4. Activate the Virtual Environment

For Windows PowerShell:

```powershell
myenv\Scripts\activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

## Running the Application

The project consists of two applications that must run simultaneously.

### Step 1: Start the FastAPI Backend

Open the first terminal and execute:

```bash
uvicorn app:app --reload --port 8000
```

Backend URL:

```text
http://127.0.0.1:8000
```

API Documentation:

```text
http://127.0.0.1:8000/docs
```

### Step 2: Start the Streamlit Frontend

Open a second terminal, activate the virtual environment, and execute:

```bash
streamlit run frontend.py
```

Frontend URL:

```text
http://localhost:8501
```

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | API welcome message |
| GET | `/health` | Checks API and model status |
| POST | `/predict` | Predicts insurance premium category |

## Model Prediction

The trained model is stored in:

```text
model/model_1.pkl
```

The prediction logic is implemented in:

```text
model/predict.py
```

The API receives validated user information, creates the required input features, and returns the predicted insurance premium category.

## Future Improvements

- Improve the user interface and dashboard design.
- Deploy the application online.
- Add more interactive visualizations.
- Improve model evaluation and performance.
- Add prediction explanations.

## Learning Outcomes

Through this project, I gained practical experience in:

- Integrating Machine Learning models into web applications.
- Building REST APIs using FastAPI.
- Validating user inputs using Pydantic.
- Developing interactive interfaces using Streamlit.
- Connecting frontend applications with backend APIs.
- Organizing ML projects using modular architecture.

## Author

**Rishav Dhiman**

B.Tech – Computer Science Engineering

GitHub: https://github.com/R-dhiman-7

---

⭐ If you find this project interesting, consider giving the repository a star!