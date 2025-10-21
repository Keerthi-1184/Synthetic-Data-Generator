# Synthetic Data Generator
A Python-based application with a Streamlit chatbot to generate synthetic datasets (e.g., Framingham, Customer, custom) and store them in SQLite. Features a FastAPI backend and supports natural language understanding (via xAI’s Grok API) and voice interaction.
Features

Generate data for predefined (Framingham, Credit Card Fraud, Diabetes, Customer) and custom datasets.
Define custom schemas with fields like name, email (strings), and numerical fields with ranges.
Export to SQLite or download as JSON, CSV, or Excel.
Chatbot with planned NLU (Grok 3) and voice input/output.
Data preview and basic analytics support.

# Prerequisites

Python 3.8+
Git (optional)

# Installation

Clone the Repository:
bashgit clone https://github.com/your-username/synthetic-data-gen.git
cd synthetic-data-gen

# Set Up Virtual Environment:
bashpython -m venv venv
.\venv\Scripts\activate  # Windows

# Install Dependencies:
bashpip install -r requirements.txt

If no requirements.txt, install manually:
bashpip install fastapi uvicorn langgraph faker pandas streamlit speech_recognition gtts requests



# API Key (Optional):

Get a Grok API key from https://x.ai/api and add to app.py.



# Usage

Run FastAPI Backend:
bashpython backend\main.py > backend\fastapi.log 2>&1

Run Streamlit Frontend:
bashstreamlit run frontend\app.py --server.fileWatcherType none

Access at http://localhost:8501.


# Chatbot Interaction:

Enter user-key-456 or admin-key-123 as API key.
Select dataset or type custom to define fields.
Specify records and export (e.g., "yes" for database).
Use "Speak" for voice input.


# Test Endpoint:

curl http://localhost:8080/health (expect {"status": "healthy"}).



# Project Structure

backend/: main.py (API), graph.py (data logic).
frontend/: app.py (chatbot).
data.db: Dataset storage.
usage.db: Usage logs.
venv/: Virtual environment.

# Contributing

Fork the repo.
Create a branch: git checkout -b feature-name.
Commit: git commit -m "Add feature".
Push: git push origin feature-name.
Submit a pull request.

# License
MIT License (or specify your preference).
Troubleshooting

Connection Error: Ensure backend runs and port 8080 is free (netstat -aon | findstr :8080).
Dependencies: Re-run pip install.
Logs: Check backend\fastapi.log.

# Future Enhancements

Full Grok 3 NLU integration.
Dynamic schema suggestions and data previews.
Enhanced error handling.