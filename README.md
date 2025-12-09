# Sustainable Finance Deal Narratives Generator

AI copilot for generating internal risk narratives and external sustainability impact snippets using synthetic deal data and public ESG taxonomy.

## Features

### 🗂️ Projects Library (NEW!)
- Browse 32+ pre-loaded synthetic sustainable finance deals
- Filter by eligibility status (Excellent, Eligible, Minimum, Not Eligible)
- Search by project name or sector
- Click any project to auto-fill the input form
- Diverse sectors: Wind, solar, EV infrastructure, building retrofits, waste-to-energy, and more

### Core Features
- Generate internal risk narratives (150-200 words)
- Generate external sustainability snippets (1-2 sentences)
- Lightweight RAG with ChromaDB for taxonomy retrieval
- Export to TXT and PDF
- Separate pages for Assessment, Narratives, Dashboard, Taxonomy, and Export
- Uses synthetic data only

## Setup

```bash
npm install
```

## Run

Terminal 1 - Backend server:
```bash
npm run server
```

Terminal 2 - Frontend:
```bash
npm run dev
```

Open http://localhost:5173

## Architecture

- Frontend: React + TailwindCSS + Vite
- Backend: Express + ChromaDB (local RAG)
- Model: AI Prototype (simulated in this version)

## Integration with AI Model

Replace the simulation in `server/index.js` `generateNarratives()` function with actual AI model endpoint calls.

## Success Metrics

- Generation time: <10 seconds
- ESG framing consistency
- Reduced review edits
