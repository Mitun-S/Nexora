# Nexora

[![CI](https://github.com/Mitun-S/Nexora/actions/workflows/ci.yml/badge.svg)](https://github.com/Mitun-S/Nexora/actions/workflows/ci.yml)
![Python 3.12](https://img.shields.io/badge/Python-3.12-2F6DB5)
![React 18](https://img.shields.io/badge/React-18-2F6DB5)
![FastAPI](https://img.shields.io/badge/FastAPI-backend-2F6DB5)
![Supabase](https://img.shields.io/badge/Supabase-Postgres%20%2B%20pgvector-2F6DB5)

**From syllabus gap to exam ready.** Nexora shows a student which syllabus topic is weak and why, lets them fix it by
doing, then checks that they can solve it alone. It works in English, Tamil and Telugu.

## How it works

1. **Find.** The Gap Map lists every syllabus topic with one reason it is weak: no notes, not practised, getting it
   wrong, fading, or right only with help.
2. **Fix.** In the subnetting lab, *Run My Mistake* runs the student's own wrong answer until it breaks, names the
   mistake and lets them correct it.
3. **Prove.** A topic turns green only after a different question is solved without help at least 2 days later.

Example: a student picks `/26` for 63 computers. The lab hands out addresses one by one. Computer 63 gets
`192.168.10.63`, the broadcast address, and fails. The student moves to `/25` and all 63 connect.

The Gap Map and the subnetting lab use no AI. Tested code works out every result, and the server checks it again.

## Features

| Hub | What it does |
|---|---|
| Syllabus | Subjects, units and topics, from official lists or the student's own syllabus file |
| My files | Upload PDF, Word, PowerPoint and images; see which topics each file covers |
| Gap Map | The reason each topic is weak and one next step |
| Labs | 21 interactive labs in physics, chemistry, maths, computer science, data, AI and engineering |
| Practice | Checked questions at four levels, marked with reasons, with a report button |
| AI Tutor | Answers cited to the exact page or slide |
| Revision | Flashcards timed with FSRS spaced repetition |
| Articles and notes | Topic articles at four levels, and the student's own notes |
| Pathways | What to learn next, with maps of how topics connect |
| Progress | Activity, mastery, and marks alone against marks with help |

## Measured results

| What | Result | Source |
|---|---|---|
| Broken practice questions stopped | 99.5% (99.2% of good ones kept) | [practice_quality](ml/practice_quality) |
| Tamil question finds the right English page in the top 3 | 90 of 100 | [retrieval_tune](ml/retrieval_tune) |
| Telugu question finds the right English page in the top 3 | 91 of 100 | [retrieval_tune](ml/retrieval_tune) |
| Text level model, new passages labelled correctly | 89% | [level_classifier](ml/level_classifier) |
| Subnetting engine against Python's `ipaddress` | all 4,418 cases match | [subnetCases.json](frontend/src/features/labs/engine/subnetCases.json) |

These come from public or prepared test sets, not from a classroom. Every model in use is listed in
[ml/registry.json](ml/registry.json).

## Limits

- We have not proved that students learn more. A classmate test is the next step.
- Run My Mistake works for subnetting only.
- Matching files to topics was tested on one real slide deck, so the student confirms the links.
- "Alone" means no help was used inside Nexora. Help from outside cannot be seen.
- Tamil and Telugu texts have not been checked by a native speaker.

## Tech stack

| Layer | Used |
|---|---|
| Frontend | React 18, TypeScript, Vite, Tailwind CSS, TanStack Query |
| Backend | Python 3.12, FastAPI, Pydantic, a background worker |
| Database | Supabase: Postgres with row level security, pgvector, PGroonga, private file storage |
| Sign-in | Supabase Auth with Google and email |
| Language models in the app | Groq, Gemini and Sarvam, with Ollama as a local fallback |
| Own models | PyTorch, scikit-learn and XGBoost |

## Run it locally

You need Python 3.12, Node.js 24 or later, and a Supabase project.

**1. Get the code**

```powershell
git clone https://github.com/Mitun-S/Nexora.git
cd Nexora
```

**2. Add your keys.** Copy the two example files and fill them in. Never commit the copies.

```powershell
Copy-Item backend/.env.example backend/.env
Copy-Item frontend/.env.example frontend/.env.local
```

[docs/API_INTEGRATIONS.md](docs/API_INTEGRATIONS.md) says where each key comes from.

**3. Set up the database.** Apply the files in `supabase/migrations/` to your Supabase project, oldest first.

**4. Start the backend**

```powershell
cd backend
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -e ".[dev,ml,ocr]"
python -m uvicorn app.main:app --port 8000
```

**5. Start the frontend** in a second terminal

```powershell
cd frontend
npm ci
npm run dev
```

Open `http://localhost:5173`. The API pages are at `http://localhost:8000/docs`.

Trained model weights and datasets are not in this repository. Scripts in `ml/` rebuild them, and `NEXORA_DATA_DIR`
sets where they are kept.

To run the whole app with Docker, see [docs/release/RUNBOOK.md](docs/release/RUNBOOK.md).

## Tests

```powershell
cd backend; python -m ruff check . ../ml; python -m pytest -q
```

```powershell
cd frontend; npm run typecheck; npm run lint; npm test; npm run build
```

The same checks run on GitHub for every push and pull request.

## Project layout

```text
backend/     FastAPI app, background worker and tests
frontend/    React app, labs and tests
ml/          training and evaluation scripts, with saved reports
supabase/    database migrations, official subject lists, isolation test
deploy/      Docker and nginx settings
docs/        architecture, security, release guides and build reports
scripts/     Windows helper scripts
```

Start with [system architecture](docs/SYSTEM_ARCHITECTURE.md), [search and answers](docs/AI_RAG_ARCHITECTURE.md),
[database design](docs/DATABASE_DESIGN.md) and [security](docs/SECURITY_ARCHITECTURE.md).

## Privacy and security

Each student sees only their own data, enforced by row level security in the database. Files are private and opened
with short-lived links. Students can export their data or delete their account. Secret keys stay on the server.

## Contributors

- [Mitun.S](https://github.com/Mitun-S)
- [Arjhun](https://github.com/vkarjhun)
