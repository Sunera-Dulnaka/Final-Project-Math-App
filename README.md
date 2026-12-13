# MathAI

A web application that helps students and teachers generate curriculum-aware maths word problems. Users can select a country, grade, language, topic and optional learning objective, then generate and review questions with an AI model.

## Features

- Generate maths word problems from curriculum selections or a custom prompt.
- Choose between Qwen, Google Gemini and OpenAI model integrations.
- Register and sign in with JWT authentication.
- Save generated questions to a personal history and submit feedback.
- Load curriculum learning objectives from the included spreadsheet.

## Technology

- **Backend:** Python, Flask, Flask RESTful, Flask-JWT-Extended
- **Data:** SQLite and OpenPyXL
- **AI integrations:** Qwen, Google Gemini and OpenAI
- **Frontend:** HTML, CSS, JavaScript, Bootstrap and KaTeX
- **Development server:** Node.js, Express and http-proxy-middleware

## Repository layout

- `backend/` — Flask API, authentication, database helpers and model adapters
- `backend/data/maths LOs.xlsx` — curriculum learning objectives imported at startup
- `frontend/` — static application pages, styles, scripts and assets
- `frontend/frontend-server/` — Express server for the frontend and API proxy

## Run locally

You need Python, Node.js and npm installed. Start the backend and frontend in separate terminals.

### 1. Start the backend

From the repository root:

```bash
python -m venv backend/.venv
source backend/.venv/bin/activate
pip install -r backend/requirements.txt
cd backend
python app.py
```

The API runs at `http://127.0.0.1:8080`. The backend imports the learning objectives spreadsheet and creates its SQLite database when it starts.

### 2. Configure model access

Set the key for the provider you want to use before starting the backend:

```bash
export GEMINI_API_KEY="your-key"
export OPENAI_API_KEY="your-key"
```

Gemini also accepts `GOOGLE_API_KEY`. Qwen runs through the local Transformers integration and may download its model the first time it is selected.

### 3. Start the frontend

In a second terminal, from the repository root:

```bash
cd frontend/frontend-server
npm install
node server.js
```

Open `http://localhost:3000`. The Express server serves the frontend and proxies API requests to the Flask server.

## Project note

This is a university capstone project. Review the development configuration and security settings before using it in a production environment.
