# RADAR TSETMC

A new stock market analysis platform based on TSETMC data.

## Technology
- Python
- FastAPI
- PostgreSQL
- SQLAlchemy
- HTML / CSS / JavaScript

## Setup

1. Create a virtual environment:

   python -m venv .venv

2. Activate it in PowerShell:

   .\.venv\Scripts\Activate.ps1

3. Install dependencies:

   pip install -r requirements.txt

4. Copy `.env.example` to `.env` and configure PostgreSQL.

5. Start the application:

   uvicorn app.main:app --reload

6. Open:

   http://127.0.0.1:8000

API documentation:

   http://127.0.0.1:8000/docs

## Important
Market data ingestion and analysis are implemented in separate stages.
No simulated market data is presented as real TSETMC data.
All market updates will be user-triggered.
