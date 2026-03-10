# CityBot 🏙️

An AI-powered city issue reporting system. Residents describe problems in plain language — a pothole, broken streetlight, graffiti — and CityBot classifies, extracts structured data, and logs a ticket to Google Sheets automatically.

## How It Works

```
User (chat UI) → n8n Router / Safety Agent → checks spam / emergency
                                           ↓
                                   City Bot Agent → Google Sheets (tickets)
                                           ↓
                              Daily Report Workflow → Google Sheets (summary)
```

1. **Resident** types a report in the chat UI (e.g. *"Pothole on 80th St near Madison"*)
2. **Router / Safety Agent** classifies the message — spam, emergency, or a valid city issue
3. **City Bot Agent** extracts issue type, location, severity and logs a structured row to Google Sheets
4. **Daily Report Workflow** runs on a schedule and generates a summary report tab

## Tech Stack

- **n8n** — workflow automation (self-hosted via Docker)
- **DeepSeek** — LLM powering the AI agents
- **Google Sheets** — ticket storage and reporting
- **HTML/CSS/JS** — frontend chat UI and admin panel (no framework, no build step)

## Project Structure

```
citybot/
├── README.md
├── frontend/
│   ├── citybot-showcase.html   # Chat UI for residents
│   └── admin.html              # Admin panel with embedded report sheet
└── workflows/
    ├── router-safety-agent.json  # Main intake workflow (n8n)
    ├── city-bot-agent.json       # Ticket extraction sub-workflow (n8n)
    └── daily-report.json         # Scheduled report generation (n8n)
```

## Running Locally

### Prerequisites
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- A Google account (for Sheets)
- A DeepSeek API key

### 1. Start n8n

```bash
docker compose up -d
```

n8n will be available at `http://localhost:5678`

### 2. Import Workflows

In n8n:
1. Go to **Workflows → Import**
2. Import `workflows/router-safety-agent.json`
3. Import `workflows/city-bot-agent.json`
4. Import `workflows/daily-report.json`
5. Add your DeepSeek API credentials to the DeepSeek nodes
6. Add your Google Sheets credentials
7. Set each workflow to **Active**

### 3. Configure the Chat UI

Open `frontend/citybot-showcase.html` in a browser. Click the ⚙️ gear icon and paste your n8n chat trigger URL:

```
http://localhost:5678/webhook/<your-id>/chat
```

In n8n, make sure the CityBot Chat trigger node has:
- **Mode**: Embedded Chat
- **Allowed Origins**: `*`
- **Response Mode**: Last Node

### 4. Configure the Admin Panel

Open `frontend/admin.html`. To see the live report sheet embedded:

1. In Google Sheets → **File → Share → Publish to web** → select the report tab → Publish
2. The sheet will load automatically in the admin panel

To enable the **Run Report** button, add a Webhook trigger node to the `daily-report` workflow and paste the URL into `RUN_ENDPOINT` in `admin.html`.

## Features

- Natural language issue reporting
- Auto-classification (pothole, streetlight, trash, graffiti, sidewalk, rodents, etc.)
- Emergency detection — flags urgent reports separately
- Spam filtering
- Structured ticket logging to Google Sheets
- Daily AI-generated report summary
- Admin panel with live sheet embed and workflow trigger

## Screenshots

*(Add screenshots here once deployed)*

---

Built with n8n · DeepSeek · Google Sheets
