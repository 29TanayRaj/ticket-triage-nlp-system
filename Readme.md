# Ticket Triage NLP System

An intelligent customer support ticket classification system that uses Natural Language Processing (NLP) to automatically categorize tickets, assign priority, and predict SLA breach risks.

## Features

- **Automated Categorization**: Classifies tickets into categories like Billing, Technical, Account, etc.
- **Priority Assignment**: Determines ticket priority (Low, Medium, High) based on urgency and sentiment.
- **SLA Risk Prediction**: Predicts the likelihood of Service Level Agreement (SLA) breaches.
- **REST API**: FastAPI-based backend for serving predictions.
- **Interactive Dashboard**: Streamlit dashboard for real-time visualization and manual testing.
- **Production Ready**: Dockerized application ready for deployment on platforms like Render or Railway.

## Directory Structure

```text
ticket-triage-nlp/
├── api/                # FastAPI application
│   └── app.py
├── dashboard/          # Streamlit dashboard
│   └── app.py
├── data/               # Dataset storage
│   ├── raw/            # Original datasets
│   └── processed/      # Cleaned and feature-engineered data
├── models/             # Trained models and vectorizers
├── notebooks/          # Jupyter notebooks for EDA and experiments
├── src/                # Source code
│   ├── preprocessing.py # Cleaning pipeline
│   ├── features.py      # Feature engineering
│   ├── train.py         # Model training script
│   ├── evaluate.py      # Evaluation metrics
│   └── predict.py       # Inference logic
├── tests/              # Unit and integration tests
├── Dockerfile          # Container configuration
├── requirements.txt    # Python dependencies
└── README.md           # Project documentation
```

## Getting Started

### Prerequisites

- Python 3.11+
- Conda (recommended) or venv

### Installation

1.  **Clone the repository**
    ```bash
    git clone https://github.com/yourusername/ticket-triage-nlp.git
    cd ticket-triage-nlp
    ```

2.  **Set up the environment**
    ```bash
    conda create -n triage python=3.11
    conda activate triage
    pip install -r requirements.txt
    ```

    *Note: If `requirements.txt` is missing, install dependencies manually:*
    ```bash
    pip install pandas numpy scikit-learn nltk spacy xgboost fastapi uvicorn streamlit matplotlib seaborn joblib
    ```

## Usage

### 1. Data Preparation
Place your raw datasets in `data/raw/` and run the preprocessing pipeline:
```bash
python src/preprocessing.py
```

### 2. Training
Train the baseline and final models:
```bash
python src/train.py
```

### 3. API Serving
Start the FastAPI backend:
```bash
uvicorn api.app:app --reload
```
Test the endpoint at `http://localhost:8000/docs`.

### 4. Dashboard
Run the analytics dashboard:
```bash
streamlit run dashboard/app.py
```

##  Current Roadmap

### Phase 1: Data Collection & Engineering
- [ ] Aggregate datasets (Customer Support on Twitter, IT Helpdesk, etc.)
- [ ] Define unified label schema (Billing, Technical, Account, etc.)
- [ ] Implement text cleaning pipeline (Spacy, NLTK)
- [ ] Perform Exploratory Data Analysis (EDA)

### Phase 2: Modeling & Development
- [ ] Feature Engineering (TF-IDF, Custom Numeric Features)
- [ ] Baseline Models (Naive Bayes, Logistic Regression)
- [ ] Production Models (Linear SVM, XGBoost) and Hyperparameter Tuning
- [ ] Model Evaluation & Selection

### Phase 3: Production & Deployment
- [ ] Build Inference Pipeline
- [ ] Develop REST API with FastAPI
- [ ] Create Streamlit Dashboard
- [ ] Dockerize Application
- [ ] Deploy to Cloud Provider (optional)

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
