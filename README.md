# cv-scoring-pipeline 🤖

An automated CV scoring pipeline built with n8n, LLaMA 3 (Groq), and Supabase.  
Send a CV as JSON → the pipeline analyzes it with AI → stores the structured result in a database → expose it via REST API.

---

## Architecture

```
POST /webhook/cv-pipeline
        │
        ▼
┌─────────────────┐
│   Webhook       │  Receives CV as JSON payload
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Code (JS)       │  Cleans and normalizes text
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Groq LLM        │  Analyzes CV via LLaMA 3.1
│ (HTTP Request)  │  Extracts skills, experience, level, fit score
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Supabase        │  Stores structured result in PostgreSQL
│ (Create row)    │
└─────────────────┘

GET /webhook/get-results
        │
        ▼
┌─────────────────┐
│ Supabase        │  Fetches all scored candidates
│ (Get many rows) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Respond to      │  Returns JSON response
│ Webhook         │
└─────────────────┘
```

---

## Tech Stack

| Tool | Role |
|------|------|
| **n8n** (self-hosted) | Workflow orchestration |
| **Groq API** (LLaMA 3.1 8B) | NLP analysis and CV scoring |
| **Supabase** (PostgreSQL) | Data storage |
| **JavaScript** | Text parsing and cleaning |

---

## API Endpoints

### `POST /webhook/cv-pipeline`
Submits a CV for analysis and scoring.

**Request body:**
```json
{
  "nom": "Nom",
  "email": "nom@email.com",
  "poste_vise": "poste",
  "cv_texte": "description"
}
```

**Response:**
```json
{
  "success": true
}
```

---

### `GET /webhook/get-results`
Returns all scored candidates from the database.

**Response:**
```json
[
  {
    "id": 1,
    "nom": "Nom",
    "email": "nom@email.com",
    "poste_vise": "poste",
    "competences": "[\"Python\", \"SQL\", \"Spark\", \"Airflow\", \"Docker\", \"AWS\"]",
    "annees_experience": 3,
    "niveau": "mid",
    "fit_score": 78
  }
]
```

---

## Database Schema

Table: `candidats`

| Column | Type | Description |
|--------|------|-------------|
| `id` | int8 | Auto-increment primary key |
| `nom` | text | Candidate full name |
| `email` | text | Candidate email |
| `poste_vise` | text | Target position |
| `competences` | text | Extracted skills (JSON string) |
| `annees_experience` | int4 | Years of experience |
| `niveau` | text | Seniority level (junior / mid / senior) |
| `fit_score` | int4 | AI fit score (0–100) |

---

## Setup

### Prerequisites
- Node.js v18+
- A [Groq](https://console.groq.com) account 
- A [Supabase](https://supabase.com) account 

### Run n8n locally
```bash
npx n8n
```
Then open [http://localhost:5678](http://localhost:5678)

### Environment variables
| Variable | Description |
|----------|-------------|
| `GROQ_API_KEY` | Your Groq API key (`gsk_...`) |
| `SUPABASE_URL` | Your Supabase project URL |
| `SUPABASE_SERVICE_ROLE_KEY` | Your Supabase service role key |

### Import the workflow
1. Download `workflow.json` from this repo
2. In n8n → **Workflows** → **Import from file**
3. Add your credentials (Groq, Supabase)
4. Activate the workflow

---

