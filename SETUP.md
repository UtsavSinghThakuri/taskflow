# TaskFlow AI — Setup Guide

## Prerequisites

Install these before starting:

| Tool | Version | Install |
|------|---------|---------|
| Node.js | 20+ | https://nodejs.org |
| PostgreSQL | 15+ | https://postgresql.org/download |
| Git | any | https://git-scm.com |

---

## Option A — Run Locally (Recommended for Development)

### 1. Clone and install

```bash
git clone https://github.com/YOUR_USERNAME/taskflow.git
cd taskflow
npm install
npm install --workspace=client
npm install --workspace=server
```

### 2. Set up environment variables

```bash
cp .env.example .env
```

Open `.env` and fill in:

```env
DATABASE_URL=postgresql://postgres:yourpassword@localhost:5432/taskflow_db
JWT_SECRET=run_this_to_generate: node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"
ANTHROPIC_API_KEY=sk-ant-...   # from console.anthropic.com
```

### 3. Create the database

```bash
# Connect to PostgreSQL and create the DB
psql -U postgres -c "CREATE DATABASE taskflow_db;"
psql -U postgres -c "CREATE USER taskflow_user WITH PASSWORD 'yourpassword';"
psql -U postgres -c "GRANT ALL PRIVILEGES ON DATABASE taskflow_db TO taskflow_user;"

# Run the schema
npm run db:setup --workspace=server
```

### 4. Start the dev servers

```bash
npm run dev
```

This starts:
- **Frontend** → http://localhost:5173
- **Backend API** → http://localhost:3001

---

## Option B — Docker (One Command)

### 1. Install Docker Desktop
https://docker.com/products/docker-desktop

### 2. Set env vars

```bash
cp .env.example .env
# Edit .env — set JWT_SECRET and ANTHROPIC_API_KEY
```

### 3. Start everything

```bash
docker compose up --build
```

App runs at http://localhost:5173

---

## API Endpoints Reference

### Auth
```
POST /api/auth/register   { name, email, password }
POST /api/auth/login      { email, password }
GET  /api/auth/me         (requires Bearer token)
```

### Tasks
```
GET    /api/tasks               ?done=false&priority=high&sort=due_date
POST   /api/tasks               { title, priority, category, due_date, project_id }
PATCH  /api/tasks/:id           { title?, done?, priority?, ... }
DELETE /api/tasks/:id
GET    /api/tasks/stats
```

### Projects
```
GET    /api/projects
POST   /api/projects            { name, color, description }
PATCH  /api/projects/:id
DELETE /api/projects/:id
```

### AI
```
POST /api/ai/parse          { prompt }  → structured task
POST /api/ai/chat           { message, history[] }
GET  /api/ai/suggestions    → proactive suggestions
```

---

## Project Structure

```
taskflow/
├── client/                   # React + Vite + Tailwind
│   ├── src/
│   │   ├── api/client.js     # Axios instance + all API calls
│   │   ├── context/          # AuthContext (JWT + user state)
│   │   ├── hooks/            # useTasks, useProjects (React Query)
│   │   ├── components/       # TaskCard, TaskList, AiAssistant, etc.
│   │   └── pages/            # Dashboard, AuthPage, etc.
│   ├── Dockerfile
│   └── nginx.conf
│
├── server/                   # Node.js + Express
│   ├── db/
│   │   ├── index.js          # pg Pool
│   │   ├── schema.sql        # Tables + triggers
│   │   └── setup.js          # DB init script
│   ├── middleware/auth.js     # JWT verify
│   ├── routes/
│   │   ├── auth.js           # Register + login
│   │   ├── tasks.js          # Full CRUD + stats
│   │   ├── projects.js       # Project CRUD
│   │   └── ai.js             # Parse / chat / suggestions
│   ├── index.js              # Express app entry
│   └── Dockerfile
│
├── docker-compose.yml
├── .env.example
└── SETUP.md
```

---

## Deploying Live (Free Tier)

### Frontend → Vercel
```bash
cd client && npm run build
# Push to GitHub → connect repo on vercel.com → auto-deploys
```

### Backend → Railway
1. Go to railway.app → New Project → Deploy from GitHub
2. Add env vars (DATABASE_URL, JWT_SECRET, ANTHROPIC_API_KEY)
3. Railway auto-detects Node.js and deploys

### Database → Neon (free Postgres)
1. neon.tech → new project → copy the connection string
2. Run schema: `psql "your-neon-url" -f server/db/schema.sql`

---

## Next Steps to Polish for GitHub

- [ ] Add Jest unit tests (`server/tests/`)
- [ ] Add GitHub Actions CI (`.github/workflows/ci.yml`)
- [ ] Write README.md with screenshots and live demo link
- [ ] Add email notifications with Nodemailer or Resend
- [ ] Implement WebSocket real-time updates with Socket.io
- [ ] Add CSV/PDF export for tasks
