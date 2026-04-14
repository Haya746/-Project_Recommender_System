# dev.recommender

> *What should you build next?*

A full-stack ML app that recommends software project ideas based on your skills, interests, and experience level — using content-based filtering powered by TF-IDF and cosine similarity.

<br/>

![Python](https://img.shields.io/badge/Python-3.10+-3b82f6?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.100+-06b6d4?style=flat-square&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-18+-7c3aed?style=flat-square&logo=react&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-TF--IDF-f97316?style=flat-square&logo=scikitlearn&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-10b981?style=flat-square)

---

## How It Works

```
skills + interests + level
        │
        ▼
  TF-IDF vectorization
        │
        ▼
  cosine similarity
        │
        ▼
  hybrid scoring
  (0.7 × similarity + 0.3 × popularity)
        │
        ▼
  ranked projects + skill gap report
```

---

## Features

**Core**
- Explainable recommendations — per-project reasoning, not a black box
- Difficulty-based filtering — beginners won't drown in advanced projects
- Skill gap detection — shows exactly what you'd need to learn
- Bookmarks — save projects, persisted in `localStorage`

**Explore Mode**
- Full results list with staggered card animations
- **What-If Simulator** — add hypothetical skills, compare two scenarios side-by-side
- Projects unlocked by new skills get a `✦ Unlocked` badge + cyan glow

**Decide Mode**
- Strips results to top 3 picks
- One strongest reason surfaced per project
- Side-by-side layout + `"Commit to this →"` CTA — for the chronically indecisive

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | FastAPI · scikit-learn · Python 3.10+ |
| Frontend | React 18 · react-select · CSS custom properties |
| ML Engine | TF-IDF Vectorization · Cosine Similarity |
| Data | CSV dataset · 55 curated project entries |
| Design | Terminal Craft — dark theme, cyan/violet accents, JetBrains Mono |

---

## Project Structure

```
dev.recommender/
├── backend/
│   ├── main.py            # FastAPI app + endpoints
│   ├── recommender.py     # ML engine
│   └── requirements.txt
├── frontend/
│   └── src/
│       ├── App.js         # Main component + mode logic
│       ├── ProjectCard.js # Card component
│       ├── WhatIfPanel.js # What-If skill simulator
│       ├── DecideMode.js  # Top 3 decision view
│       └── index.css      # CSS variables + design tokens
├── data/
│   └── projects.csv       # 55 curated projects
└── README.md
```

---

## Setup & Run

### Backend

```bash
cd backend
python3 -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
uvicorn main:app --reload
```

Backend → `http://localhost:8000` · Swagger docs → `http://localhost:8000/docs`

### Frontend

```bash
cd frontend
npm install
npm start
```

Frontend → `http://localhost:3000`

---

## API Reference

### `POST /recommend`
```json
{
  "skills": ["Python", "ML"],
  "interests": ["AI"],
  "level": "beginner"
}
```
Returns top 5 projects with name, description, tech stack, difficulty, reasoning, and missing skills.

### `POST /next-projects`
```json
{
  "completed_project_id": 1,
  "level": "intermediate"
}
```
Returns 3 progression project suggestions.

### `GET /health`
Returns system status and loaded project count.

---

## Deployment

**Backend → [Render](https://render.com)**
```
Build : pip install -r requirements.txt
Start : uvicorn main:app --host 0.0.0.0 --port $PORT
```

**Frontend → [Vercel](https://vercel.com)**
```
REACT_APP_API_URL = <your Render backend URL>
```

---

## Environment Variables

| Variable | Default | Description |
|---|---|---|
| `REACT_APP_API_URL` | `http://localhost:8000` | Backend API base URL |

---

<br/>

```
  built by two people who think side projects
  deserve better recommendation engines

  mihir mandavia  ──  backend · ML
  haya sachin     ──  frontend · design
```

*if this helped you find your next project — give it a ⭐*
