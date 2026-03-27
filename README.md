# MeetingMind-
# MeetingMind 🤖

> **ET AI Hackathon 2026 | Problem Statement 2 — Agentic AI for Autonomous Enterprise Workflows**

MeetingMind is a multi-agent AI system that fully automates the post-meeting lifecycle — from transcript ingestion to task assignment, follow-up tracking, and escalation — with zero manual intervention and a full auditable trail of every decision.

---

## 🎯 Problem It Solves

Enterprises lose billions of hours annually to manual post-meeting work. Action items are forgotten, owners are unclear, and SLA breaches happen silently. MeetingMind eliminates this with a four-agent pipeline that:

- Extracts decisions and action items from any meeting transcript
- Assigns owners and deadlines automatically
- Tracks follow-through and detects stalls
- Escalates before SLA breaches happen
- Logs every agent decision for full auditability

---

## 🏗️ Architecture Overview

```
Meeting Transcript
       │
       ▼
 ┌─────────────────────┐
 │   Orchestrator Agent │  ← Routes tasks, manages state, handles retries
 └──────────┬──────────┘
            │
    ┌───────┼────────────┬──────────────┐
    ▼       ▼            ▼              ▼
Decision  Task        Follow-up     Escalation
Extractor Creator     Tracker        Agent
    │       │            │              │
    └───────┴────────────┴──────────────┘
                         │
                  Audit Trail + HITL
                         │
          ┌──────────────┼──────────────┐
          ▼              ▼              ▼
     Task Dashboard  Slack/Email   Decision Log
```

---

## 🚀 Quick Start

### Prerequisites

- Python 3.10+
- Node.js 18+
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/meetingmind.git
cd meetingmind
```

### 2. Set Up the Backend

```bash
cd backend
python -m venv venv
source venv/bin/activate        # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 3. Configure Environment Variables

```bash
cp .env.example .env
```

Edit `.env` and add your keys:

```env
# LLM API (choose one)
ANTHROPIC_API_KEY=your_key_here
OPENAI_API_KEY=your_key_here      # alternative

# Integrations (optional for demo)
SLACK_WEBHOOK_URL=your_slack_webhook
JIRA_API_TOKEN=your_jira_token
JIRA_BASE_URL=https://yourcompany.atlassian.net

# Redis (for agent state)
REDIS_URL=redis://localhost:6379

# App
SECRET_KEY=any_random_string_here
DEBUG=true
```

> **Demo mode**: Leave Slack/Jira keys blank — the system uses mock integrations automatically.

### 4. Start Redis (for agent state)

```bash
# Using Docker (recommended)
docker run -d -p 6379:6379 redis:alpine

# Or install locally: https://redis.io/docs/getting-started/
```

### 5. Start the Backend

```bash
cd backend
uvicorn main:app --reload --port 8000
```

Backend runs at: `http://localhost:8000`
API docs at: `http://localhost:8000/docs`

### 6. Set Up and Start the Frontend

```bash
cd frontend
npm install
npm run dev
```

Frontend runs at: `http://localhost:5173`

---

## 📁 Project Structure

```
meetingmind/
├── backend/
│   ├── agents/
│   │   ├── orchestrator.py       # Central routing + state management
│   │   ├── decision_extractor.py # LLM-based transcript parsing
│   │   ├── task_creator.py       # Task creation + integration push
│   │   ├── followup_tracker.py   # Completion monitoring
│   │   └── escalation_agent.py   # SLA breach detection + alerting
│   ├── integrations/
│   │   ├── slack.py              # Slack webhook (real + mock)
│   │   ├── jira.py               # Jira REST API (real + mock)
│   │   └── email.py              # SMTP notifications
│   ├── api/
│   │   ├── routes.py             # FastAPI endpoints
│   │   └── websocket.py          # Real-time agent updates
│   ├── models/
│   │   ├── task.py               # Task schema
│   │   └── audit.py              # Audit log schema
│   ├── db/
│   │   └── audit_log.db          # SQLite audit trail
│   ├── main.py                   # FastAPI app entry point
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── AgentPanel.jsx    # Live agent activity feed
│   │   │   ├── TaskKanban.jsx    # Task board with owners
│   │   │   ├── AuditLog.jsx      # Decision trail viewer
│   │   │   └── UploadTranscript.jsx
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── package.json
│   └── tailwind.config.js
├── sample_transcripts/
│   ├── product_review.txt        # Sample meeting transcript for demo
│   └── sprint_planning.txt
├── docs/
│   ├── architecture.pdf          # Architecture document
│   └── impact_model.pdf          # Impact model
├── .env.example
└── README.md
```

---

## 🧪 Running a Demo

1. Open `http://localhost:5173` in your browser
2. Click **Upload Transcript** and select `sample_transcripts/product_review.txt`
3. Watch the four agent panels activate in real time
4. Review extracted tasks in the kanban board
5. Check the **Audit Log** tab for every agent decision with confidence scores
6. Click any flagged item to **Approve / Override** (human-in-the-loop)

---

## 🔌 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/transcript` | Submit a meeting transcript |
| GET | `/api/tasks` | Get all extracted tasks |
| GET | `/api/audit` | Get full audit log |
| POST | `/api/tasks/{id}/approve` | Human approval of a task |
| POST | `/api/tasks/{id}/override` | Human override of agent decision |
| WS | `/ws/agents` | Real-time agent activity stream |

---

## 🤖 Agent Details

### Orchestrator
- Receives transcript, validates format, dispatches to Decision Extractor
- Manages shared state in Redis
- Retries failed agent calls up to 3 times with exponential backoff
- Pauses workflow and notifies reviewer if all retries fail

### Decision Extractor
- Uses LLM (Claude Sonnet / GPT-4o) with structured output prompting
- Returns: `{decisions[], action_items[], owners[], deadlines[], confidence_scores[]}`
- Items below 0.75 confidence are flagged for human review

### Task Creator
- Converts action items into structured tasks
- Pushes to Jira (or mock) with owner, deadline, and priority
- Uses content hashing to prevent duplicate task creation on retries

### Follow-up Tracker
- Polls task status every 6 hours
- Sends reminders at 24h and 48h after deadline if incomplete
- Triggers Escalation Agent when staleness threshold is crossed

### Escalation Agent
- Fires when a task is stalled beyond configurable threshold (default: 48h)
- Sends Slack + email alert to task owner and their manager
- Logs escalation event in audit trail

---

## ⚙️ Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `STALL_THRESHOLD_HOURS` | 48 | Hours before escalation triggers |
| `CONFIDENCE_THRESHOLD` | 0.75 | Below this, flag for human review |
| `MAX_RETRIES` | 3 | Agent retry attempts before pause |
| `POLL_INTERVAL_HOURS` | 6 | Follow-up tracker poll frequency |

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 18, Tailwind CSS, Vite |
| Backend | FastAPI (Python 3.10+) |
| Agent Framework | CrewAI / LangChain |
| LLM | Claude Sonnet 3.5 / GPT-4o |
| Real-time | WebSockets (FastAPI) |
| State | Redis |
| Audit Storage | SQLite |
| Integrations | Slack Webhooks, Jira REST API, SMTP |

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

## 👥 Team

Built for ET AI Hackathon 2026 | Avataar.ai Hiring Partner | Unstop Hackathon Partner
