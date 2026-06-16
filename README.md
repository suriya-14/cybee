        # AI-Enhanced Cybersecurity Starter App

This is a lightweight full-stack starter project for the AI-Enhanced Cybersecurity system we discussed.
        It includes:
        - FastAPI backend with endpoints for ingest, graph build, signature matching, and LLM enrichment stub.
        - Simple in-memory signature store.
        - NetworkX-based graph builder.
        - Minimal static frontend using Cytoscape.js to visualize the network graph and a dark-themed UI.
        - Dockerfile and requirements for the backend.

## How to run (backend)
        1. Navigate to `backend/`
        2. (Optional) create a Python virtualenv: `python3 -m venv venv && source venv/bin/activate`
        3. Install requirements: `pip install -r requirements.txt`
        4. Run: `uvicorn main:app --reload --port 8000`

Frontend:
        - Open `frontend/index.html` in a browser (it will talk to backend at http://localhost:8000).

Notes:
        - This is a starter scaffold. Replace LLM/stub code with real API calls and secure keys server-side.
        - The project intentionally uses simple in-memory stores for clarity; use Redis/DB for production.
