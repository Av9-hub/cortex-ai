# Cortex AI

Cortex AI is a full-stack AI assistant platform built with a React + Vite frontend and a multi-service Node.js backend. It includes authentication, chat history, billing, AI agent workflows, file handling, search, and vision capabilities.

## Architecture

- `frontend/` - React + Vite application with Firebase authentication, Redux state management, and a chat UI.
- `backend/` - Node.js backend folder containing:
  - `gateway/` - central API gateway and reverse-proxy for auth, chat, agent, and billing services.
  - `services/auth/` - auth service using Firebase Admin, Mongoose, and custom user management.
  - `services/chat/` - conversation and messaging service with MongoDB persistence.
  - `services/billing/` - Razorpay billing and payment handling.
  - `services/agent/` - AI agent service for chat, code, image generation, PDF / PPT generation, search, vision, and RAG.
  - `shared/redis/` - Redis client shared by backend services.
- `backend/docker-compose.yml` - Redis compose service definition.

## Tech Stack

- Frontend: React, Vite, Tailwind CSS, Redux Toolkit, Firebase Auth
- Backend: Node.js, Express, Mongoose, Redis, LangChain
- AI / Vector: OpenRouter, Groq, Google Generative AI, Qdrant, AWS S3
- Billing: Razorpay

## Prerequisites

- Node.js 18+ / npm
- Docker (for Redis) or an existing Redis instance
- MongoDB instance accessible from backend services
- Firebase project and service credentials for auth
- Razorpay account for billing
- AWS account for S3 uploads
- Google API key for generative model usage
- Qdrant vector database endpoint

## Environment Variables

### Frontend

Create `frontend/.env` or configure your environment with:

- `VITE_SERVER_URL` - base URL of the gateway API, e.g. `http://localhost:5000`
- `VITE_FIREBASE_API_KEY` - Firebase web API key

### Gateway

Create `backend/gateway/.env` with:

- `PORT` - gateway port, e.g. `5000`
- `AUTH_SERVICE` - auth service URL, e.g. `http://localhost:5001`
- `CHAT_SERVICE` - chat service URL, e.g. `http://localhost:5002`
- `AGENT_SERVICE` - agent service URL, e.g. `http://localhost:5004`
- `BILLING_SERVICE` - billing service URL, e.g. `http://localhost:5003`
- `REDIS_URL` - Redis connection URL, e.g. `redis://localhost:6379`

### Auth Service

Create `backend/services/auth/.env` with:

- `PORT` - auth service port
- `MONGODB_URL` - MongoDB connection string
- `REDIS_URL` - Redis connection URL
- Firebase service account is expected in `backend/services/auth/serviceAccount.json`

### Chat Service

Create `backend/services/chat/.env` with:

- `PORT` - chat service port
- `MONGODB_URL` - MongoDB connection string

### Billing Service

Create `backend/services/billing/.env` with:

- `PORT` - billing service port
- `MONGODB_URL` - MongoDB connection string
- `RAZORPAY_KEY_ID` - Razorpay key id
- `RAZORPAY_KEY_SECRET` - Razorpay key secret
- `AUTH_SERVICE` - auth service URL, used for plan updates

### Agent Service

Create `backend/services/agent/.env` with:

- `PORT` - agent service port
- `MONGODB_URL` - MongoDB connection string
- `REDIS_URL` - Redis connection URL
- `AUTH_SERVICE` - auth service URL
- `CHAT_SERVICE` - chat service URL
- `AWS_REGION` - AWS region
- `AWS_ACCESS_KEY_ID` - AWS access key id
- `AWS_SECRET_ACCESS_KEY` - AWS secret access key
- `AWS_BUCKET_NAME` - S3 bucket name
- `GOOGLE_API_KEY` - Google Generative AI API key
- `QDRANT_URL` - Qdrant endpoint URL
- `QDRANT_API_KEY` - Qdrant API key

## Install and Run

### 1. Start Redis

From the repo root:

```bash
cd backend
docker compose up -d
```

If you do not use Docker, start Redis separately and set `REDIS_URL` accordingly.

### 2. Install dependencies

Install packages for each service:

```bash
cd frontend && npm install
cd ../backend/gateway && npm install
cd ../backend/services/auth && npm install
cd ../backend/services/chat && npm install
cd ../backend/services/billing && npm install
cd ../backend/services/agent && npm install
```

### 3. Start backend services

Open separate terminals and run:

```bash
cd backend/gateway && npm run dev
cd backend/services/auth && npm run dev
cd backend/services/chat && npm run dev
cd backend/services/billing && npm run dev
cd backend/services/agent && npm run dev
```

### 4. Start the frontend

```bash
cd frontend
npm run dev
```

Open the app in your browser at `http://localhost:5173`.

## Available Services

- `frontend` - React app and UI workflows
- `gateway` - proxy and route aggregator for public API requests
- `auth` - user authentication and Firebase-backed login flow
- `chat` - conversation storage and messaging endpoints
- `billing` - Razorpay checkout and payment verification
- `agent` - AI orchestration for chat, code, image, PDF, PPT, search, and vision
- `redis` - shared cache / session store

## Folder Structure

- `frontend/` - web client
- `backend/gateway/` - API gateway
- `backend/services/auth/` - auth microservice
- `backend/services/chat/` - chat microservice
- `backend/services/billing/` - billing microservice
- `backend/services/agent/` - AI agent microservice
- `backend/shared/redis/` - Redis client config

## Notes

- The gateway uses `express-http-proxy` and protects routes with auth middleware.
- Service ports and URLs are configured via environment variables.
- Firebase client config uses `VITE_FIREBASE_API_KEY` in `frontend/firebase.js`.
- The frontend Axios client uses `VITE_SERVER_URL` as the gateway base URL.

## Contribution

1. Fork the repository
2. Create a feature branch
3. Install dependencies and run the app locally
4. Submit a pull request with your changes

---

Built for Cortex AI: a modular full-stack AI assistant platform.