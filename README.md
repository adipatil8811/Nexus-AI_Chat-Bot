<div align="center">

# 🤖 NexusAI

### Premium AI Chatbot Platform with RAG & Multi-Model Support

[![CI](https://github.com/yourusername/nexusai/actions/workflows/ci.yml/badge.svg)](https://github.com/yourusername/nexusai/actions/workflows/ci.yml)
[![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js)](https://nextjs.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688?logo=fastapi)](https://fastapi.tiangolo.com)
[![LangChain](https://img.shields.io/badge/LangChain-0.3-blue)](https://langchain.com)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?logo=typescript)](https://typescriptlang.org)
[![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python)](https://python.org)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

*A production-ready AI chatbot that rivals ChatGPT, Claude, and Perplexity — built with modern technologies and premium design.*

</div>

---

## ✨ Features

### 💬 Chat Experience
- **ChatGPT-style interface** with streaming responses
- **Multi-model support** — OpenAI, Anthropic, Google Gemini, Ollama
- **Markdown rendering** with syntax highlighting for 50+ languages
- **LaTeX math** and **Mermaid diagram** support
- **AI typing animation** with smooth transitions
- **Image & PDF upload** with inline preview
- **Source citations** from knowledge base

### 📚 Knowledge Base (RAG)
- **Upload documents** — PDF, DOCX, TXT, CSV, Markdown
- **Website ingestion** — crawl and index web pages
- **Semantic search** across all your documents
- **Hybrid search** — vector + keyword search with reranking
- **Automatic chunking** with configurable overlap

### 🗂️ Organization
- **Multiple conversations** with full history
- **Folders** for organizing chats
- **Pinned chats** for quick access
- **Search** across all conversations
- **Rename, delete, archive** conversations
- **Export** chats as JSON, Markdown, or PDF

### 🎨 Premium Design
- **Dark/Light mode** with smooth transitions
- **Glassmorphism** UI effects
- **Animated gradients** on auth pages
- **Micro-interactions** and spring animations
- **Mobile responsive** — works on all devices
- Inspired by **OpenAI, Anthropic, Cursor, Notion**

### 🔧 Advanced AI
- **LangGraph agent** with tool calling
- **Calculator, web search, Python execution** tools
- **Conversation memory** with compression
- **Context management** for long conversations
- **Temperature, Top-P, Max Tokens** controls
- **Custom system prompts**

### 🛡️ Security & Admin
- **JWT authentication** with HttpOnly cookies
- **Google OAuth** login
- **User roles** (user/admin)
- **Admin panel** with analytics dashboard
- **Usage statistics** and token tracking

---

## 🏗️ Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | Next.js 16, React 19, TypeScript, Tailwind CSS v4, Shadcn UI |
| **Animation** | Motion (Framer Motion) |
| **Backend** | FastAPI, Python 3.12+, Pydantic v2 |
| **AI/ML** | LangChain, LangGraph, OpenAI, Anthropic, Gemini, Ollama |
| **Database** | PostgreSQL 16, SQLAlchemy 2.0+ (async) |
| **Cache** | Redis 7 |
| **Vector DB** | ChromaDB |
| **Auth** | JWT + Google OAuth |
| **DevOps** | Docker, GitHub Actions |

---

## 🚀 Quick Start

### Prerequisites
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) installed
- [Node.js 20+](https://nodejs.org/) installed
- [Python 3.12+](https://python.org/) installed
- At least one AI API key (OpenAI, Anthropic, or Google)

### 1. Clone the Repository
```bash
git clone https://github.com/yourusername/nexusai.git
cd nexusai
```

### 2. Configure Environment
```bash
cp .env.example .env
```
Edit `.env` and add your API keys:
```env
OPENAI_API_KEY=sk-...       # Get from https://platform.openai.com/api-keys
ANTHROPIC_API_KEY=sk-ant-... # Get from https://console.anthropic.com/
GOOGLE_API_KEY=AIza...       # Get from https://aistudio.google.com/apikey
```

### 3. Start with Docker (Recommended)
```bash
docker-compose up -d
```
This starts PostgreSQL, Redis, ChromaDB, the API, and the frontend.

- **Frontend**: http://localhost:3000
- **API**: http://localhost:8000
- **API Docs**: http://localhost:8000/docs

### 4. Or Start Manually

#### Backend
```bash
cd backend
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # macOS/Linux
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

#### Frontend
```bash
cd frontend
npm install
npm run dev
```

#### Infrastructure (PostgreSQL, Redis, ChromaDB)
```bash
# Start only the databases
docker-compose up -d db redis chromadb
```

---

## 📁 Project Structure

```
nexusai/
├── frontend/                 # Next.js 16 Application
│   ├── src/
│   │   ├── app/              # App Router (pages & layouts)
│   │   ├── components/       # React components
│   │   │   ├── ui/           # Shadcn UI primitives
│   │   │   ├── chat/         # Chat-specific components
│   │   │   ├── sidebar/      # Sidebar components
│   │   │   ├── layout/       # Layout components
│   │   │   ├── knowledge/    # Knowledge base components
│   │   │   ├── settings/     # Settings components
│   │   │   └── admin/        # Admin components
│   │   ├── hooks/            # Custom React hooks
│   │   ├── lib/              # Utilities & API client
│   │   ├── store/            # Zustand state stores
│   │   └── types/            # TypeScript interfaces
│   └── package.json
│
├── backend/                  # FastAPI Application
│   ├── app/
│   │   ├── api/routes/       # API endpoints
│   │   ├── core/             # Config, security, logging
│   │   ├── db/               # Database models & connection
│   │   ├── schemas/          # Pydantic request/response models
│   │   ├── services/         # Business logic layer
│   │   ├── ai/               # LangChain/LangGraph AI engine
│   │   └── vector/           # ChromaDB vector operations
│   └── requirements.txt
│
├── docker-compose.yml        # Development setup
├── docker-compose.prod.yml   # Production overrides
├── .env.example              # Environment template
└── .github/workflows/ci.yml  # CI pipeline
```

---

## 🔑 Environment Variables

| Variable | Required | Description |
|---|---|---|
| `OPENAI_API_KEY` | ❌* | OpenAI API key |
| `ANTHROPIC_API_KEY` | ❌* | Anthropic API key |
| `GOOGLE_API_KEY` | ❌* | Google Gemini API key |
| `OLLAMA_BASE_URL` | ❌ | Ollama server URL (default: http://localhost:11434) |
| `JWT_SECRET_KEY` | ✅ | Secret for JWT token signing |
| `DATABASE_URL` | ✅ | PostgreSQL connection string |
| `REDIS_URL` | ✅ | Redis connection string |
| `GOOGLE_CLIENT_ID` | ❌ | Google OAuth client ID |
| `GOOGLE_CLIENT_SECRET` | ❌ | Google OAuth client secret |

*\*At least one AI provider API key is required*

---

## 🌐 Deployment

### Vercel (Frontend) + Railway (Backend)
1. Deploy frontend to [Vercel](https://vercel.com) — connect your GitHub repo
2. Deploy backend to [Railway](https://railway.app) — add PostgreSQL, Redis plugins
3. Set environment variables on both platforms

### Docker (Self-Hosted)
```bash
docker-compose -f docker-compose.yml -f docker-compose.prod.yml up -d
```

### AWS
1. Use ECS/Fargate for containers
2. RDS for PostgreSQL
3. ElastiCache for Redis
4. S3 for file storage
5. CloudFront for CDN

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Commit your changes: `git commit -m 'Add amazing feature'`
4. Push to branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

<div align="center">

**Built with ❤️ by Aditya**

*A portfolio project demonstrating full-stack AI engineering skills*

</div>
