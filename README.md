# Campus AI Project

A comprehensive student support platform built with a FastAPI backend and a static frontend.

## Full Project Description

This project is designed to streamline campus workflows for students, faculty, and administrators. It provides:

- Attendance tracking with log storage and retrieval.
- AI-enabled chatbot assistance for study help and general campus queries.
- Dashboard views for admins, faculty, and students.
- Lecture notes management and generated notes support.
- Placement guidance, project evaluation, and study buddy features.
- Visual-to-code functionality for educational aids and code exploration.

## Repository Structure

- `backend/`
  - `main.py` - application entrypoint for the FastAPI server.
  - `auth.py` - authentication logic for login/register operations.
  - `database.py` - database connection and ORM setup.
  - `models.py` - database models used by the application.
  - `schemas.py` - request/response schemas for FastAPI routes.
  - `attendance_log.json` - attendance log data store.
  - `face_registry.json` - face recognition registry data.
  - `ai_modules/` - AI-powered helper modules:
    - `face_recognition.py`
    - `nlp_engine.py`
    - `speech_to_text.py`
  - `generated_notes/` - generated content output.
  - `routers/` - route definitions for application features like admin, attendance, chatbot, faculty, notes, placement, project evaluation, study buddy, and visual-to-code.
  - `uploads/audio/` - stored audio uploads.

- `frontend/`
  - HTML pages for login, dashboards, attendance, chatbot, notes, placement, project evaluator, study buddy, visual-to-code, and other UI sections.
  - `app.js` and `charts.js` - frontend logic and data visualization.
  - `styles.css` - shared visual styling.
  - `data.js` - static data helpers.
  - `assets/` - sample files and visual-to-code examples.

- `requirements.txt` - Python dependencies for backend server and AI modules.

## Key Features

- Attendance management and log export
- Role-based admin, faculty, and student interfaces
- AI chatbot for natural language queries
- Lecture notes exploration and automatic note generation
- Placement support and interview preparation resources
- Project evaluation tool for academic assessments
- Visual-to-code conversion and code assistance

## GitHub Collaboration

This repository is tracked on GitHub for version control and collaboration.

Recommended workflow:

1. Clone repository:
   ```bash
   git clone <repository-url>
   ```
2. Create a branch for your work:
   ```bash
   git checkout -b feature/your-feature-name
   ```
3. Stage and commit changes:
   ```bash
   git add .
   git commit -m "Add full project details to README"
   ```
4. Push and open a pull request.

## Getting Started

1. Create a Python environment (recommended):
   ```bash
   python -m venv venv
   .\venv\Scripts\activate
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Run the backend server:
   ```bash
   cd backend
   uvicorn main:app --reload
   ```
4. Open frontend pages in a browser or serve them using a local web server.

