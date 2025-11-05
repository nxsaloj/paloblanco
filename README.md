Perfect — here’s a **polished and developer-friendly `README.md`** with a properly formatted folder tree and an extra section explaining how to **clone the repository with its submodules**.
I’ve also improved readability, added helpful shell snippets, and kept the instructions fully aligned with your Docker + `.env` setup.

---

````markdown
# 🏡 PaloBlanco

**PaloBlanco** is a full-stack project part of a fullstack test, composed of a **FastAPI backend** and a **Vue/Nuxt frontend**, orchestrated through Docker.  
This guide explains how to configure environments, clone with submodules, run migrations, and access the services.

---

## 📦 Repository Setup

> 🧩 The repository uses **Git submodules** for the `backend` and `frontend` directories.  
> Make sure to clone it recursively so both submodules are pulled correctly.

### Clone with submodules

```bash
# Clone the repository including all submodules
git clone --recurse-submodules https://github.com/nxsaloj/paloblanco paloblanco

# If you've already cloned it without submodules
git submodule update --init --recursive

# To force update all submodules (recommended after pulling changes)
git submodule update --force --remote --recursive
```
````

---

## 🗂️ Project Structure

```
paloblanco/
├── backend/                 # FastAPI backend service
│   ├── .env.example         # Example environment file for backend
│   ├── Dockerfile
│   ├── persistencia/
│   │   └── run_migrations.py
│   └── ...
│
├── frontend/                # Nuxt/Vue frontend application
│   ├── .env.example         # Example environment file for frontend
│   ├── Dockerfile
│   └── ...
│
├── docker-compose.yml       # Docker Compose configuration
└── README.md                # This file
```

---

## ⚙️ 1. Configure Environment Variables

Each submodule (`backend` and `frontend`) requires its own `.env` file before running the containers.

### 🐍 Backend `.env`

```dotenv
# Database configuration
HOST=
USER=
PASSWORD=
DATABASE=

OPEN_AI_KEY=<your_openai_api_key>
OPEN_AI_MODEL=<model_name>   # e.g. gpt-4o-mini
OPENAI_MODEL=
```

### 🌐 Frontend `.env`

```dotenv
# API endpoint for backend
VITE_BACKEND_URL=http://localhost:8005
```

> 💡 You can start from `.env.example` in each folder and rename it to `.env`:
>
> ```bash
> cp backend/.env.example backend/.env
> cp frontend/.env.example frontend/.env
> ```

---

## 🐳 2. Run the Project with Docker

Once the `.env` files are configured, build and start the containers:

```bash
docker compose up -d --build
```

This will start:

| Service  | Port | Description        |
| -------- | ---- | ------------------ |
| Frontend | 3005 | Vue/Nuxt app       |
| Backend  | 8005 | FastAPI API server |

---

## 🗄️ 3. Run Database Migrations

After the containers are up and the `.env` is configured, apply migrations:

```bash
docker exec -it paloblanco-backend-1 python ./persistencia/run_migrations.py

or


docker exec -it {your container id} python ./persistencia/run_migrations.py
```

This command initializes or updates the database schema used by the backend.

---

## 🌍 4. Access the Application

| Component                     | URL                                                      |
| ----------------------------- | -------------------------------------------------------- |
| 🧠 Backend API (FastAPI Docs) | [http://localhost:8005/docs](http://localhost:8005/docs) |
| 💻 Frontend (Nuxt/Vue)        | [http://localhost:3005](http://localhost:3005)           |

---

## 🧰 5. Useful Commands

### Rebuild containers after environment changes

```bash
docker compose down
docker compose up -d --build
```

### View live logs

```bash
docker compose logs -f
```

### Access backend shell

```bash
docker exec -it paloblanco-backend-1 sh
```

---

## 🧩 Tech Stack

| Layer            | Technology                         |
| ---------------- | ---------------------------------- |
| Frontend         | Vue 3 / Nuxt 3                     |
| Backend          | FastAPI (Python 3.9+)              |
| Database         | MySQL (configurable via `.env`)    |
| Containerization | Docker & Docker Compose            |
| AI Integration   | OpenAI API (key + model in `.env`) |

---

## 🪄 Quick Start Summary

1. Clone with submodules

   ```bash
   git clone --recurse-submodules <repo_url> paloblanco
   ```

2. Create `.env` in both `/backend` and `/frontend`.

3. Run:

   ```bash
   docker compose up -d --build
   ```

4. Run migrations:

   ```bash
   docker exec -it paloblanco-backend-1 python ./persistencia/run_migrations.py
   ```

5. Visit:

   - [http://localhost:3005](http://localhost:3005) → Frontend
   - [http://localhost:8005](http://localhost:8005) → Backend

---
