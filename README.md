# JobPilot — AI Job Description & Resume Match Assistant

JobPilot is a full-stack personal AI job search assistant that evaluates a pasted job description against a PDF resume using **Google Gemini** and returns a structured compatibility report, matching skills, skill gaps, experience alignment, and interview preparation suggestions.

**Live Backend:** [jobpilot-backend-eta.vercel.app](https://jobpilot-backend-eta.vercel.app)

---

## Key Features

- **Structured Resume-to-JD Analysis (`POST /api/analyze`):** Parses the local PDF resume (`pypdf`) and evaluates it against a pasted job description using Gemini structured JSON output (`AnalysisResponse`).
- **Match Scoring & Gap Detection:** Returns a `0–100` match score, `match_summary`, `matching_skills`, `skill_gaps`, `experience_match`, `preparation_suggestions`, and `confidence`.
- **Health & Readiness Check (`GET /api/health`):** Verifies that the resume PDF exists and is readable before accepting analysis requests.
- **Input & Schema Validation:** Enforces request bounds (`min_length=20`, `max_length=30000`) and validates LLM outputs via Pydantic v2.

---

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React, Vite, JavaScript, CSS |
| **Backend** | Python, FastAPI, Uvicorn, Pydantic v2, `pypdf` |
| **AI Model** | Google Gemini (`google-genai`) |
| **Deployment** | Vercel (`api/index.py` serverless entrypoint) |

---

## Architecture Overview

```text
React Frontend (localhost:5173)
        │  POST /api/analyze { job_description }
        ▼
FastAPI Backend (backend/app.py)
   ├── Reads & extracts text from backend/resume/Rahul_Kumar_Resume.pdf
   ├── Calls Google Gemini with structured JSON schema (AnalysisResponse)
   └── Returns validated match score, skill gaps & prep suggestions
```

---

## Installation & Running Locally

### 1. Backend Setup

```bash
cd backend
python -m venv .venv
# Windows: .venv\Scripts\activate | macOS/Linux: source .venv/bin/activate
pip install -r ../requirements.txt
```

Create a `.env` file in the project root from `.env.example`:

```env
GEMINI_API_KEY=your_gemini_api_key
```

Place your PDF resume at `backend/resume/Rahul_Kumar_Resume.pdf`, then start the API:

```bash
uvicorn backend.app:app --reload --port 8000
```

### 2. Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

The frontend runs on `http://localhost:5173` and communicates with the FastAPI backend.

---

## API Documentation

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/health` | Checks API status and verifies whether `Rahul_Kumar_Resume.pdf` is loaded and readable. |
| `POST` | `/api/analyze` | Accepts `{ "job_description": "..." }` (20–30,000 chars) and returns a structured `AnalysisResponse`. |

---

## Project Structure

```text
JobPilot/
├── api/
│   └── index.py              # Vercel serverless entrypoint
├── backend/
│   ├── app.py                # FastAPI application & Gemini integration
│   ├── requirements.txt      # Backend dependencies
│   └── resume/               # Resume PDF directory
├── frontend/
│   ├── index.html
│   ├── package.json
│   └── src/                  # React UI components
├── BUILD_LOG.md              # Development build log
├── EVAL_RESULTS.md           # Evaluation notes and test results
├── .env.example              # Environment variable template
└── requirements.txt          # Root Python dependencies
```

---

## Author

**Rahul Kumar** — B.Tech CSE, IIIT Ranchi  
GitHub: [@RahulKumarsb-45](https://github.com/RahulKumarsb-45)
