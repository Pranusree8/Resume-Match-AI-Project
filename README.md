# ResumeMatch AI

**Smart Resume Analyzer & Job Description Matcher** — a clean, modern full-stack web application that compares a PDF resume against any job description locally using **Python**, **PyMuPDF**, **scikit-learn**, **FastAPI**, **React**, **TypeScript**, and **Tailwind CSS**.

No external AI API key is required. All parsing, skill matching, TF-IDF cosine similarity scoring, keyword analysis, and improvement suggestions run 100% locally.

---

## Features

- **PDF Resume Extraction** — Accurate text, word count, page count, and section detection via PyMuPDF (`fitz`).
- **TF-IDF & Cosine Similarity** — Exact document similarity calculated using `scikit-learn`'s `TfidfVectorizer` (unigrams + bigrams, sublinear TF) and `cosine_similarity`.
- **Skill Gap Analysis** — Boundary-aware detection across 120+ technical, data/AI, cloud, DevOps, tools, and soft skills, grouped into matched skills, missing skills, and additional skills already on your resume.
- **Keyword Intelligence** — Extracts high-importance job description terms ranked by TF-IDF weight and shows which ones are present or missing from your resume.
- **Honest Improvement Suggestions** — Actionable, evidence-based recommendations strictly grounded in detected gaps. Never fabricates experience, qualifications, or skills.
- **Interactive Results Dashboard** — Clean white and navy-blue SaaS interface with a circular match gauge, score breakdown bars, category match bar chart, skill distribution donut chart, and responsive layout.
- **Validation & Error Handling** — Graceful handling for invalid file types, corrupted/password-protected PDFs, scanned/image-only PDFs, oversized files (>10 MB), and empty/short job descriptions.
- **One-Click Sample Data** — Built-in sample job description buttons and a ready-to-upload `sample_resume.pdf` included in the project root.

---

## Scoring Methodology

Every score is computed dynamically from the uploaded resume and pasted job description:

- **Skill Match Score (55% weight):** Percentage of standardized skills found in the job description that are also present in the resume.
- **TF-IDF Cosine Similarity (25% weight):** Exact cosine similarity between the TF-IDF vectors of the resume and the job description.
- **Keyword Coverage Score (20% weight):** Percentage of the top 20 high-importance JD keywords found in the resume.

*(If no catalog skills are detected in the job description, the score blends 55% TF-IDF Cosine Similarity + 45% Keyword Coverage.)*

---

## Project Structure

```text
Urban/
├── backend/
│   ├── main.py              # FastAPI server (GET /health, POST /analyze)
│   ├── analyzer.py          # PyMuPDF + scikit-learn analysis engine
│   ├── requirements.txt     # Python dependencies
│   └── tests/
│       └── test_api.py      # Automated API & sample PDF generator script
├── frontend/
│   ├── src/
│   │   ├── components/      # Navbar, Hero, Workspace, ScoreGauge, Dashboard, Footer
│   │   ├── data/            # Sample job descriptions
│   │   ├── lib/             # Typed API client
│   │   ├── types.ts         # Shared TypeScript interfaces
│   │   ├── App.tsx
│   │   └── index.css
│   ├── package.json
│   └── vite.config.ts
├── sample_resume.pdf        # Generated realistic PDF resume for quick testing
└── README.md
```

---

## Setup & Running Locally

### Prerequisites

- **Python 3.10+** (or `uv`)
- **Node.js 18+** and `npm`

### 1. Start the Backend (FastAPI)

From the `backend` directory:

```bash
cd backend

# Create and activate a virtual environment (Option A: uv)
uv venv .venv --python 3.12
.venv\Scripts\activate      # Windows
# source .venv/bin/activate # macOS / Linux
uv pip install -r requirements.txt

# Or Option B: standard venv + pip
python -m venv .venv
.venv\Scripts\activate      # Windows
# source .venv/bin/activate # macOS / Linux
pip install -r requirements.txt

# Start FastAPI server
uvicorn main:app --reload --host 127.0.0.1 --port 8001
```

- API base URL: `http://127.0.0.1:8001`
- Interactive Swagger docs: `http://127.0.0.1:8001/docs`
- Health check: `GET http://127.0.0.1:8001/health`

*(Optional) Run the automated backend test suite:*

```bash
pip install httpx   # or uv pip install httpx
python tests/test_api.py
```

### 2. Start the Frontend (React + Vite)

In a second terminal, from the `frontend` directory:

```bash
cd frontend
npm install
npm run dev
```

*(On Windows PowerShell with restricted script policy, use `npm.cmd install` and `npm.cmd run dev`.)*

Open `http://localhost:5173` in your browser. Vite proxies `/api` requests automatically to `http://127.0.0.1:8001` (and the client also supports `VITE_API_URL` if hosting the backend on another origin).

### 3. Build for Production

```bash
cd frontend
npm run build
```

---

## API Reference

### `POST /analyze`

Accepts `multipart/form-data`:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `resume` | File (`.pdf`) | Yes | Text-based PDF resume (max 10 MB) |
| `job_description` | string | Yes | Target job description text (min 30 chars) |

Returns structured JSON containing:

- `overall_score`, `fit_label`, `scoring_note`
- `scores`: `tfidf_similarity`, `skill_match_score`, `keyword_match_score`
- `summary`: word counts, page count, skill counts, keyword counts, quantified metrics count
- `matched_skills`, `missing_skills`, `additional_skills`
- `category_breakdown`
- `present_keywords`, `missing_keywords`
- `sections`
- `suggestions`
- `resume_preview`

Example with `curl`:

```bash
curl -X POST http://127.0.0.1:8001/analyze \
  -F "resume=@sample_resume.pdf" \
  -F "job_description=Looking for a Python, FastAPI, React, TypeScript, Docker, and PostgreSQL engineer."
```

---

## Troubleshooting

- **Backend unreachable from frontend:** Confirm FastAPI is running on `http://127.0.0.1:8001` and check `GET /health`.
- **Scanned PDF warning:** PyMuPDF extracts embedded text only. Image-only/scanned PDFs cannot be analyzed without OCR; export your resume as a selectable-text PDF from Word, Google Docs, or LaTeX.
- **Custom API URL:** Set `VITE_API_URL=http://your-host:8001` in `frontend/.env`.
