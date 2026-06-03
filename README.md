# Day5-6-Lap--Hackthon-Travel 🌍✈️

AI Travel Chatbot built for the Day 5-6 Hackathon.

## Stack

| Layer    | Technology                     |
|----------|-------------------------------|
| Frontend | React 18 + TypeScript + Vite + Tailwind CSS |
| Backend  | FastAPI (Python 3.11)          |
| AI       | OpenAI GPT-3.5 / Rule-based fallback |
| Container| Docker + Docker Compose        |

## Quick Start

### 1. Clone & configure

```bash
cp .env.example .env
# Edit .env and add your OPENAI_API_KEY (optional – works without it)
```

### 2. Run with Docker

```bash
docker compose up --build
```

- **Frontend** → http://localhost:3000  
- **Backend API** → http://localhost:8000  
- **API Docs** → http://localhost:8000/docs  

### 3. Run locally (without Docker)

**Backend:**
```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

**Frontend:**
```bash
cd frontend
npm install
npm run dev
```

## Features

- 💬 Multi-conversation sidebar
- 🤖 AI-powered travel advice (OpenAI GPT-3.5)
- 🗺️ Built-in knowledge: Hà Nội, Đà Nẵng, Hội An, Sapa, Phú Quốc, Bangkok, Tokyo, Paris…
- ⚡ Quick-prompt buttons
- 📱 Responsive design
- 🐳 Fully Dockerized

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | `/health` | Health check |
| POST | `/api/chat/` | Send chat messages |
| GET | `/docs` | Swagger UI |
