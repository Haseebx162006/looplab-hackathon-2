# SEEKH AI

**Personalized Adaptive Career & Assessment Platform**

SEEKH AI is an AI‑driven education platform that delivers:
- Adaptive skill assessments
- AI‑generated learning roadmaps
- Mentor‑in‑the‑loop review workflow
- Context‑grounded RAG chatbot

The project is organized as a monorepo of four independent services orchestrated with Docker (and optionally Kubernetes/Terraform).

---

## Architecture

```mermaid
graph TD
    FE[Next.js Frontend]
    BE[Express.js Backend Gateway]
    RAG[RAG Service (Node/pgvector/Gemini)]
    AGT[Agent Service (FastAPI/LiteLLM/Groq)]
    DB[(PostgreSQL + pgvector)]
    FE -->|REST API| BE
    BE -->|proxy RAG queries| RAG
    BE -->|trigger AI workflows| AGT
    BE -->|CRUD & auth| DB
    RAG -->|vector & full‑text search| DB
```

- **Frontend** – Next.js (React 19) with Tailwind, Redux Toolkit, GSAP animations.
- **Backend Gateway** – Express.js (TypeScript) handling auth, email, calendar, and routing to the AI services.
- **RAG Service** – Node.js service that indexes mentor PDFs in PostgreSQL + pgvector, performs hybrid similarity + full‑text retrieval, and generates grounded answers via Gemini.
- **Agent Service** – FastAPI service that orchestrates LLM calls (Groq via LiteLLM) for roadmap generation, skill evaluation, and CV analysis.
- **Database** – PostgreSQL with the `pgvector` extension stores user data, roadmaps, and vector embeddings.

---

## Services Overview

| Service | Language / Framework | Key Responsibilities |
|---------|----------------------|----------------------|
| **frontend** | Next.js (React) | UI, state management, visualisations |
| **backend** | Express.js (TS) | Auth, JWT, email, calendar, API gateway |
| **RAG** | Node.js (Express) | Document ingestion, embedding (Gemini), hybrid retrieval |
| **Agent** | Python (FastAPI) | LLM orchestration (Groq), roadmap & CV pipelines |

---

## Quick Start (Docker Compose)

```bash
# Clone the repo and cd into the project root
git clone <repo-url>
cd repo

# Create .env files from the examples (adjust secrets as needed)
cp backend/.env.example backend/.env
cp RAG-Service/.env.example RAG-Service/.env
cp Agent-Service/.env.example Agent-Service/.env
cp frontend/.env.local.example frontend/.env.local

# Build and start all containers in the background
docker-compose up --build -d
```

The services will be available at:
- Frontend: http://localhost:3000
- Backend API: http://localhost:5000
- RAG API: http://localhost:5002
- Agent API: http://localhost:8000

---

## Local Development

### Backend (Express)
```bash
cd backend
npm install
npm run db:migrate   # creates tables in the local Postgres instance
npm run dev            # starts the server on port 5000
```

### RAG Service
```bash
cd RAG-Service
npm install
npm run dev   # runs on port 5002
```

### Agent Service
```bash
cd Agent-Service
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload   # runs on port 8000
```

### Frontend
```bash
cd frontend
npm install
npm run dev   # runs on port 3000
```

---

## Production Deployment

- **Kubernetes** – Manifests live in `k8s/`. Deploy with `kubectl apply -f k8s/`.
- **Terraform** – Infrastructure (VPC, EKS, IAM, etc.) is defined in `terraform/`. Apply with:
```bash
cd terraform
terraform init
terraform apply
```

---

## Contributing

1. Fork the repository.
2. Create a feature branch.
3. Ensure code passes linting and type checks (`npm run lint`, `mypy`, etc.).
4. Open a Pull Request describing the change.

---

## License

MIT License – see the `LICENSE` file for details.
