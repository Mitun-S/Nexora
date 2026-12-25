<h1 align="center">Nexora</h1>

<p align="center"><b>Which topic is weak, and why?</b><br>
Nexora goes through a student's syllabus topic by topic, says why each weak one is weak, and helps fix it. A topic counts as fixed only when the student solves it alone, days later. In English, Tamil and Telugu.</p>

<p align="center"><a href="#open-nexora"><b>Open Nexora</b></a> · <a href="#does-it-work">Does it work?</a> · <a href="ml/registry.json">Models in use</a> · <a href="docs/SYSTEM_ARCHITECTURE.md">Architecture</a> · <a href="docs/SECURITY_ARCHITECTURE.md">Security</a></p>

<p align="center"><a href="https://github.com/Mitun-S/Nexora/actions/workflows/ci.yml"><img src="https://github.com/Mitun-S/Nexora/actions/workflows/ci.yml/badge.svg" alt="Test status"></a></p>

![The Gap Map: every topic with its reason, and the one to fix first](docs/img/gap-map.png)

## The problem, in four lines

- A student gets 6 out of 10 and knows the mark, but **not the reason**.
- Reading the answer feels like learning. The same mistake **comes back in the exam**.
- With help on the screen, everybody gets it right. Nobody checks what is left **without help**.
- Many students think in Tamil or Telugu, but their books are in **English**.

Nexora gives one reason for each weak topic and one next step.

```mermaid
flowchart LR
    F["<b>Find</b><br>which topic is weak<br>and the reason"] --> X["<b>Fix</b><br>run your own mistake<br>until it breaks"]
    X --> P["<b>Prove</b><br>solve a new question alone<br>at least 2 days later"]
    P -->|solved| G["Fixed"]
    P -->|not yet| F
```

It is for school and college students who have a syllabus to finish, and for anyone who wants to see how such a tool is built and tested.

## Open Nexora

| How | What to do |
|---|---|
| **On your own computer** | Follow [Run it yourself](#run-it-yourself). You need free accounts for the database and the language services |
| **With Docker** | Follow the [runbook](docs/release/RUNBOOK.md) |
| **On the web** | Not yet. There is no public website |

## Use it, step by step

The pictures show the real app with a made-up sample student. The reasons and the lab results are worked out by the app itself.

### 1. Set up your subjects

Choose your board or university, and your class or semester. Nexora has 714 subjects read from 45 official documents. If yours is missing, upload your own syllabus file.

### 2. Add your books and slides

Upload PDF, Word, PowerPoint, text files or pictures, up to 50 MB each. Nexora suggests which topics each page covers, and you confirm.

### 3. Open the Gap Map

Every topic of a subject is listed with one reason and one next step:

| The map says | What it means | Next step |
|---|---|---|
| No notes | None of your files covers it | Add a file |
| Not practised | You have a file, but no answers yet | Try first |
| Too few answers | One or two answers are too few to judge | Answer one more |
| Getting it wrong | Low marks, sure but wrong, or a mistake the lab named | Run my mistake |
| Needs help | Right with help, wrong alone | Solve it alone |
| Fading | Flashcards of this topic are due | Quick check |
| Check later | Right after a mistake, but too early to be sure | Check again from a given date |
| On the way | Enough answers, not strong yet | Practise |
| Fixed, Solid | Solved alone on a later day, or strong all along | Nothing |

The same page in Tamil:

![The Gap Map in Tamil](docs/img/gap-map-tamil.png)

### 4. Run your own mistake

In the subnetting lab you choose a network size, and the lab runs **your** choice.

| You choose | What happens with 63 computers |
|---|---|
| `/26` | Addresses are handed out one by one. Computer 63 gets `192.168.10.63`, the broadcast address, and fails. The lab names the mistake: you forgot the 2 reserved addresses |
| `/25` | All 63 connect |

![The lab runs the answer /26 until computer 63 fails, then names the mistake](docs/img/run-my-mistake.png)

Then you move the slider until everybody connects.

![The slider at /25: 63 computers, 126 usable addresses, everyone connects](docs/img/fix.png)

### 5. Prove it alone

At least 2 days later you get a different question. Solve it without help and the topic turns green. One lucky pick among four options is not enough.

![A new question without help: split a network for 50, 25 and 10 computers](docs/img/prove.png)

### 6. Use the rest when you need it

| Page | What it does |
|---|---|
| Labs | 21 interactive labs: physics, chemistry, maths, computer science, data, AI and engineering |
| Practice | Checked questions at four levels, and a coach for written exam answers |
| AI Tutor | Answers with links to the exact page or slide |
| Revision | Flashcards that return just before you forget them |
| Articles and notes | Topic articles at four levels, and your own notes |
| Pathways | What to learn next, and how topics connect |
| Progress | Marks alone next to marks with help |

Two of the 21 labs:

| Projectile motion | Resistors in a circuit |
|---|---|
| ![A ball in flight with its sideways and upward speed](docs/img/lab-projectile.png) | ![Two resistors in series with the voltage on each](docs/img/lab-circuit.png) |

## How it works

```mermaid
flowchart TB
    S[Syllabus] --> M
    U[Your files] --> R[Read the pages<br>text, tables, scans] --> K[Search by words<br>and by meaning]
    K --> T[Tutor answers with page links]
    K --> Q[Practice questions<br>checked before you see them]
    Q --> A[Your answers<br>alone or with help]
    L[Labs] --> A
    A --> M[Gap Map<br>fixed rules, no AI]
    M --> N[One reason and one next step]
```

| Step | What happens | Why | Where |
|---|---|---|---|
| Read | Text, tables and scanned pages are read, and page numbers are kept | An answer can point to the exact page | `backend/app/materials/` |
| Search | Words and meaning are searched together. Tamil and Telugu questions are also searched in English | The book is often in another language than the question | [Search and answers](docs/AI_RAG_ARCHITECTURE.md) |
| Check questions | A question is dropped if its quote is not in the source or its answer key does not fit | A wrong answer key teaches the wrong thing | `ml/practice_quality/` |
| Mark | The server works out every lab answer again | What the browser says is not trusted | `backend/app/gaps/` |
| Decide | Fixed rules choose the reason for each topic | The same answers always give the same reason, and it can be explained | `backend/app/gaps/rules.py` |

**The Gap Map and the subnetting lab use no AI.** Language models write tutor answers, articles and questions.

## Does it work?

| What we checked | Result |
|---|---|
| Broken practice questions that were stopped | **99.5%**, while 99.2% of the good ones were kept |
| Tamil question finds the right English page in the top 3 | **90 of 100** |
| Telugu question finds the right English page in the top 3 | **91 of 100** |
| Level of a new text (Easy to Advanced) guessed correctly | **89%** |
| Subnetting engine against Python's own `ipaddress` | **all 4,418 cases match** |

**These numbers come from public or prepared test sets. They do not show that students learn more. That needs a test with classmates, which we have not done.**

### Why the results can be trusted

- **1,667 automatic tests** run on every change: 1,050 for the server and 617 for the web app.
- **The subnetting answers come from Python**, not from our own code, so our code cannot agree with its own mistake.
- **A new model replaces the old one only if it does better** on texts kept aside for the test. Models that lost stay in the [registry](ml/registry.json) with their numbers.

### What it can't do

- **Run every kind of mistake.** Run My Mistake works for subnetting only. Other topics offer practice.
- **See help from outside.** "Alone" means no help inside Nexora.
- **Link files to topics by itself.** This was tested on one real slide deck, so you confirm each link.
- **Mark like your teacher.** The marks for written answers have not been compared with a teacher's marks.
- **Promise perfect Tamil and Telugu.** No native speaker has checked the texts yet.

## What we planned, and where it stands

| Plan | Status | Where to see it |
|---|---|---|
| One reason and one next step for each topic | **Met** | [Gap Map report](docs/reports/LOOP-gap-map-run-my-mistake.md) |
| Green only after a later answer without help | **Met** | `backend/app/gaps/rules.py` |
| Run the student's own mistake | **Partly met**: subnetting only | `frontend/src/features/labs/mistakes/` |
| Answers linked to the page | **Met** | [Tutor report](docs/reports/13R-study-assistant.md) |
| Each student sees only their own data | **Met** | [`isolation_check.sql`](supabase/tests/isolation_check.sql) |
| English, Tamil and Telugu | **Partly met**: built, not checked by a native speaker | `frontend/src/i18n/` |
| Answer coach that agrees with teachers | **Not measured** | [Coach report](docs/reports/26R-answer-coach.md) |
| Every page checked by hand on computer and phone | **Not done** | [Checklist](docs/release/ACCEPTANCE.md) |
| Proof that students learn more | **Not done** | |
| Public website | **Not done** | |

## Run it yourself

You need Python 3.12, Node.js 24 or newer and a free [Supabase](https://supabase.com) project. The commands are for Windows PowerShell.

**1. Get the code**

```powershell
git clone https://github.com/Mitun-S/Nexora.git
cd Nexora
```

**2. Add your keys.** Copy the two example files and fill in the copies. [This page](docs/API_INTEGRATIONS.md) says where each key comes from. Never commit the copies.

```powershell
Copy-Item backend/.env.example backend/.env
Copy-Item frontend/.env.example frontend/.env.local
```

**3. Set up the database.** Run the files in `supabase/migrations/` on your Supabase project, oldest first.

**4. Start the server**

```powershell
cd backend
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -e ".[dev,ml,ocr]"
python -m uvicorn app.main:app --port 8000
```

**5. Start the web app** in a second window

```powershell
cd frontend
npm ci
npm run dev
```

Open http://localhost:5173.

The trained models are not in this repository. The scripts in `ml/` build them again, and `NEXORA_DATA_DIR` sets the folder they are kept in.

**Tests:**

```powershell
cd backend; python -m ruff check . ../ml; python -m pytest -q
```

```powershell
cd frontend; npm run typecheck; npm run lint; npm test; npm run build
```

## Where each number comes from

| Number | File |
|---|---|
| 99.5% and 99.2%, practice questions | [`ml/registry.json`](ml/registry.json), scripts in [`ml/practice_quality/`](ml/practice_quality) |
| 90 and 91 of 100, Tamil and Telugu search | [`ml/registry.json`](ml/registry.json), scripts in [`ml/retrieval_tune/`](ml/retrieval_tune) |
| 89%, text level | [`report_v3.json`](ml/level_classifier/report_v3.json) |
| 4,418 subnetting cases | [`subnetCases.json`](frontend/src/features/labs/engine/subnetCases.json) |
| 714 subjects from 45 documents | [Subject list report](docs/reports/14R-review-world-knowledge-curriculum-2026.md) |
| 1,667 tests | [Test runs on GitHub](https://github.com/Mitun-S/Nexora/actions/workflows/ci.yml), 25 December 2026 |

## What is where

| Folder | What it holds |
|---|---|
| `backend/` | The server: Python and FastAPI, a background worker and tests |
| `frontend/` | The web app and the labs: React, TypeScript, Vite and Tailwind CSS |
| `ml/` | Training and test scripts, with their saved reports |
| `supabase/` | Database changes, official subject lists and the isolation test |
| `deploy/` | Docker and nginx settings |
| `docs/` | Architecture, security, release guides, these pictures and a report for each stage |
| `scripts/` | Windows helper scripts |

## Data rules we follow

- **Your data is yours.** The database itself refuses to show one student's rows to another.
- **Files are private** and open through links that expire.
- **You can leave.** Export your data or delete your account in Settings.
- **Some text leaves the computer.** Groq, Gemini and Sarvam receive the text they need for answers, search and scanned pages.
- **No keys, student files or trained models** in this repository.

## Team

[Mitun.S](https://github.com/Mitun-S) · [Arjhun](https://github.com/vkarjhun)
