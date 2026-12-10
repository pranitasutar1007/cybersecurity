# Python backend workspace

This folder is reserved for your teammate's Python backend.
The React frontend remains separate.

Suggested structure (adapt to the backend team's framework):

    backend/
    ├── app/
    │   ├── __init__.py
    │   └── main.py
    ├── tests/
    ├── requirements.txt
    └── .env.example

If the team chooses FastAPI, a typical local development command is:

    python -m uvicorn app.main:app --reload --host 0.0.0.0 --port 8000

Add the actual application code, dependencies, database configuration,
authentication, and API routes here. This scaffold does not implement
backend functionality yet.

Coordinate the real API paths and JSON formats with the frontend developer.
See the frontend's docs/BACKEND-INTEGRATION.md for the proposed API contract.
