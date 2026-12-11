# FeedMind

### Intelligent Personalized Content Aggregation and Recommendation Platform

FeedMind is a personalized content aggregation platform that brings articles from curated RSS sources into one place. It combines content-based filtering and lightweight hybrid ranking to help users discover articles relevant to their interests.

Instead of switching between multiple publisher websites, users can follow their preferred sources, explore a unified feed, and receive recommendations that adapt to their reading activity and feedback.

**Repository:** [github.com/yash-yeole/FeedMind](https://github.com/yash-yeole/FeedMind)

---

## Overview

Online content is fragmented across news websites, blogs, and publishing platforms. Keeping up with relevant information often means visiting multiple websites and manually filtering through large volumes of content.

FeedMind addresses this by providing:

- A centralized feed from curated RSS sources.
- Personalized article recommendations.
- Category-based content discovery.
- Reading history and bookmarks.
- Interaction-based feedback to improve recommendations.

FeedMind stores article metadata and descriptions. Full articles remain on their original publisher websites, which users can visit directly from the application.

## Features

### Content Discovery
- Browse a curated catalog of RSS sources.
- Follow and unfollow publishers.
- Explore source information and available articles.
- Browse articles from followed sources in one unified feed.
- Filter content by category.
- Switch between recommended and latest feeds.

### Personalized Recommendations
- Content-based filtering using TF-IDF.
- Cosine similarity for measuring article relevance.
- Hybrid ranking combining content similarity, category preferences, inferred interests, and recency.
- Reading activity and feedback influence recommendations.
- Cold-start handling for users with limited interaction history.

### Reading and Library
- Mark articles as read or unread.
- Track article-opening history.
- View previously opened articles.
- Bookmark and remove bookmarks.
- Access a dedicated bookmarks page.
- Like, dislike, or dismiss articles.

### User Preferences and Authentication
- User registration and login.
- JWT-based authentication.
- Binary category preferences.
- User-specific bookmarks, reading history, and interactions.

## Recommendation Engine

FeedMind uses a content-based recommendation approach combined with lightweight hybrid ranking.

The recommendation pipeline consists of:

1. Candidate generation from followed sources.
2. Article text preprocessing using titles and descriptions.
3. TF-IDF vectorization.
4. User interest profile construction.
5. Cosine similarity calculation.
6. Hybrid scoring and ranking.
7. Filtering and pagination.

The initial hybrid scoring formula is:

\[
S(u,a)=0.50C(u,a)+0.20P(u,a)+0.20I(u,a)+0.10R(a)
\]

Where:

| Component | Description | Weight |
|---|---|---:|
| C | Content similarity | 0.50 |
| P | Explicit category preference match | 0.20 |
| I | Inferred category interest | 0.20 |
| R | Article recency | 0.10 |

These are fixed global ranking coefficients, not individual user preference weights.

Inferred category interests are derived from reading activity: opening at least three distinct articles from the same category within a rolling 30-day period activates an inferred interest.

Disliked and dismissed articles are excluded from recommendations, while previously opened articles remain eligible but are deprioritized.

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React, TypeScript, Vite |
| Styling | Tailwind CSS |
| Routing | React Router |
| Backend | Python, FastAPI |
| API Validation | Pydantic |
| Database | PostgreSQL |
| ORM | SQLAlchemy 2.x |
| Migrations | Alembic |
| RSS Ingestion | HTTPX, feedparser |
| Scheduling | APScheduler |
| Recommendation Engine | scikit-learn, TF-IDF, Cosine Similarity |
| Authentication | JWT, Argon2 |
| Frontend Testing | Vitest, React Testing Library |
| Backend Testing | Pytest, HTTPX |
| Containerization | Docker, Docker Compose |

## System Architecture

FeedMind follows a **Modular Monolith architecture with a separate RSS background worker**.

The application consists of four main components:

- **React Frontend:** User interface and communication with the backend API.
- **FastAPI Backend:** REST API, authentication, business logic, and recommendation orchestration.
- **PostgreSQL:** Persistent storage for users, sources, articles, preferences, and interactions.
- **RSS Worker:** Periodically fetches, parses, normalizes, and stores article metadata.

The API and background worker share the backend codebase and database but run as separate processes.

### High-Level Architecture

```mermaid
flowchart TD
    U[User] --> FE[React Frontend]
    FE --> API[FastAPI REST API]
    API --> S[Service Layer]
    S --> DB[(PostgreSQL)]
    S --> RE[Recommendation Engine]
    RE --> DB
    W[RSS Background Worker] --> DB
    W --> RSS[Curated RSS Sources]
```

### Recommendation Flow

```mermaid
flowchart TD
    A[Followed Sources] --> B[Candidate Articles]
    B --> C[Text Preprocessing]
    C --> D[TF-IDF Vectors]
    D --> E[Cosine Similarity]
    F[User Preferences and Activity] --> G[User Interest Profile]
    G --> H[Hybrid Ranking]
    E --> H
    I[Recency and Feedback] --> H
    H --> J[Filtering and Pagination]
    J --> K[Personalized Feed]
```

## Project Structure

```text
FeedMind/
│
├── backend/
│   ├── app/
│   │   ├── api/
│   │   ├── core/
│   │   ├── db/
│   │   ├── ingestion/
│   │   ├── models/
│   │   ├── recommendation/
│   │   ├── repositories/
│   │   ├── schemas/
│   │   ├── services/
│   │   ├── main.py
│   │   └── worker.py
│   │
│   ├── migrations/
│   ├── tests/
│   ├── requirements.txt
│   └── alembic.ini
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── context/
│   │   ├── hooks/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── types/
│   │   └── utils/
│   │
│   ├── package.json
│   └── vite.config.ts
│
├── compose.yaml
├── .env.example
└── .gitignore
```

## Getting Started

### Prerequisites

Install the following:

- Python 3.12
- Node.js and npm
- Docker Desktop (or Docker Engine with Docker Compose)
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/yash-yeole/FeedMind.git
cd FeedMind
```

### 2. Configure Environment Variables

Create a local environment file from the template:

**Windows PowerShell**

```powershell
Copy-Item .env.example .env
```

**macOS / Linux**

```bash
cp .env.example .env
```

Update `.env` with your local configuration.

At minimum:
- Set `SECRET_KEY` to a securely generated value of at least 32 characters.
- Configure `DATABASE_URL`.
- Ensure `POSTGRES_DB`, `POSTGRES_USER`, and `POSTGRES_PASSWORD` match the database URL credentials.
- Keep `CORS_ORIGINS` configured for your local frontend origin.

Generate a secret key with:

```bash
python -c "import secrets; print(secrets.token_urlsafe(48))"
```

The frontend API URL defaults to `http://localhost:8000/api/v1`. To override it, copy `frontend/.env.example` to `frontend/.env.local` and update `VITE_API_BASE_URL`.

Never commit actual environment files or secrets.

### 3. Start PostgreSQL

The included Docker Compose configuration starts the PostgreSQL database:

```bash
docker compose up -d db
```

Check its status:

```bash
docker compose ps
```

### 4. Set Up the Backend

Create and activate a Python virtual environment from the repository root.

**Windows PowerShell**

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux**

```bash
python3.12 -m venv .venv
source .venv/bin/activate
```

Install backend dependencies:

```bash
python -m pip install -r backend/requirements.txt
```

Run database migrations:

```bash
cd backend
alembic upgrade head
```

Start the FastAPI development server:

```bash
uvicorn app.main:app --reload
```

The API will be available at:

`http://localhost:8000`

Interactive API documentation:

`http://localhost:8000/docs`

### 5. Start the RSS Background Worker

In a separate terminal, activate the same Python virtual environment and run:

```bash
cd backend
python -m app.worker
```

The worker periodically fetches active RSS sources using the configured ingestion interval.

### 6. Set Up the Frontend

In another terminal:

```bash
cd frontend
npm ci
npm run dev
```

The frontend will be available at:

`http://localhost:5173`

The frontend, backend, RSS worker, and PostgreSQL database run as separate development processes/services. Docker Compose currently manages PostgreSQL.

## Running Tests

### Backend

From the `backend/` directory:

```bash
python -m pytest
```

Run Ruff checks:

```bash
python -m ruff check .
```

PostgreSQL integration tests require a running database and the integration-test environment flag described in the backend test configuration.

### Frontend

From the `frontend/` directory:

```bash
npm run test:run
```

Type-check:

```bash
npm run typecheck
```

Production build:

```bash
npm run build
```

## API Overview

The backend exposes a versioned REST API under `/api/v1`.

| Area | Endpoint |
|---|---|
| Authentication | `/auth/register`, `/auth/login` |
| User profile | `/users/me` |
| Sources | `/sources`, `/users/me/sources` |
| Feed | `/feed` |
| Articles | `/articles` |
| Bookmarks | `/users/me/bookmarks` |
| Reading history | `/users/me/history` |
| Categories | `/categories` |
| Preferences | `/users/me/preferences` |
| Feedback | `/articles/{article_id}/feedback` |

Private endpoints use JWT Bearer authentication.

API responses follow a consistent JSON envelope, with structured error responses.

## Project Status

The core FeedMind application is functional, including:

- Backend authentication and user management.
- RSS ingestion and article management.
- Content-based and hybrid recommendation logic.
- Personalized feed and source discovery.
- Bookmarks, reading history, and preferences.
- Frontend integration across the main application workflows.

The project is continuing through final presentation, visual refinement, and deployment preparation.

## Design Principles

FeedMind is built around a few deliberate engineering decisions:

- Prefer a modular monolith over unnecessary microservices.
- Keep RSS ingestion separate from API request handling.
- Store article metadata rather than scraping full articles.
- Use PostgreSQL constraints to maintain data integrity.
- Keep user category preferences binary.
- Use TF-IDF and cosine similarity as the recommendation baseline.
- Keep recommendation ranking explainable and lightweight.
- Prioritize a reliable, functional product over unnecessary infrastructure.

---

**FeedMind — Discover content that matters to you.**