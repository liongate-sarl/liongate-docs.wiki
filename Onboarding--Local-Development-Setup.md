# Local Development Setup

## Purpose

This is a step-by-step **"Zero-to-Hero"** guide for setting up your local development environment.

By following this page from top to bottom, a new developer can go from a **fresh machine** to a **fully running local environment** on their own. This covers local databases, Docker containers, and environment (`.env`) configuration, without needing informal help.

---

## Overview

Without a shared setup guide, developers piece together steps themselves, which leads to inconsistent environments, wasted time, and "it works on my machine" problems.

This guide gives everyone the **same, repeatable setup**. In plain terms, you will:

1. Install the required tools.
2. Get a copy of the code (clone the repository).
3. Start the local services with Docker.
4. Set up the database.
5. Configure your environment variables (`.env`).
6. Run the app and check it works.

Follow the steps **in order**, because later steps depend on earlier ones.

---

## Prerequisites

Before you start, install these tools. (Version numbers are examples; confirm the exact versions your project needs.)

| Tool                    | What it's for                          |
| ----------------------- | -------------------------------------- |
| Git                     | Downloading and managing the code      |
| Docker + Docker Compose | Running local services in containers   |
| Language runtime        | Running the app (e.g. Node.js)         |
| Package manager         | Installing the app's dependencies (e.g. `npm` / `pnpm`) |
| Code editor (VS Code / Cursor) | Editing the code                |

> **Open point:** Confirm the required tool versions (Docker, runtimes, package managers).

**Check your tools are installed** by running:

```bash
git --version
docker --version
docker compose version
```

If each command prints a version number, you're ready to continue.

---

## Main Content

### Step 1: Clone the Repository

"Cloning" means downloading your own copy of the project code.

1. Make sure you have GitHub access (see [Development Tools](Onboarding--Development-Tools)).
2. Clone the repository and move into the project folder:

```bash
git clone <repository-url>
cd <project-folder>
```

> **Open point:** Confirm the repository access request process and required permissions.

---

### Step 2: Configure Environment Variables (`.env`)

The app reads its settings (database connection, ports, keys) from a `.env` file. This file is **not** committed to Git because it can contain secrets.

Most projects include an example file you can copy:

```bash
cp .env.example .env
```

Then open `.env` and fill in the values. Example:

```bash
# App
APP_ENV=local
APP_PORT=3000

# Database
DB_HOST=localhost
DB_PORT=5432
DB_NAME=app_db
DB_USER=app_user
DB_PASSWORD=change_me
```

> **Important:** Never commit your `.env` file or share secret values. Real values should come from an approved source (see the Open Points).

> **Open point:** Confirm the source of `.env` values and how secrets are handled.

---

### Step 3: Start Local Services with Docker

Docker runs the services your app needs (like the database) inside "containers", so you don't have to install them manually.

Start everything defined in the project's `docker-compose` file:

```bash
docker compose up -d
```

- `up` starts the services.
- `-d` runs them in the background ("detached").

Check the services are running:

```bash
docker compose ps
```

> **Open point:** Confirm which services run locally vs. mocked/remote.

---

### Step 4: Install Dependencies

Install the libraries the app needs (this reads the project's dependency list):

```bash
npm install
# or, if the project uses pnpm:
pnpm install
```

---

### Step 5: Set Up the Database

Set up the database structure (migrations) and add starter data (seeding). The exact commands depend on the project, but they usually look like:

```bash
# Create the database tables
npm run migrate

# Add sample/seed data
npm run seed
```

> **Open point:** Confirm the exact database setup and seed commands for the project.

---

### Step 6: Start the App

Run the development server:

```bash
npm run dev
# or:
pnpm dev
```

Leave this running while you work.

---

### Step 7: Verify Everything Works

Confirm your environment is healthy:

- The app starts with no errors in the terminal.
- You can open the app in your browser (e.g. `http://localhost:3000`).
- The app can connect to the database (data loads correctly).

If all three are true, your local environment is ready.

---

### Managing the Environment: Start, Stop, Reset

| Action              | Command                                   | What it does                              |
| ------------------- | ----------------------------------------- | ----------------------------------------- |
| Start services      | `docker compose up -d`                    | Starts local services in the background   |
| Stop services       | `docker compose down`                     | Stops and removes the containers          |
| Reset (clean slate) | `docker compose down -v` then `up -d`     | Deletes local data and starts fresh       |
| Start the app       | `npm run dev`                             | Runs the development server               |

> **Note:** `docker compose down -v` also **deletes the database data**. Use it when you want a completely clean environment.

---

### Day-One Local Environment Readiness Checklist

- [ ] Git, Docker, and Docker Compose installed and verified
- [ ] Language runtime and package manager installed
- [ ] Repository cloned and GitHub access confirmed
- [ ] `.env` file created and filled in
- [ ] Docker services started (`docker compose up -d`)
- [ ] Dependencies installed
- [ ] Database migrated and seeded
- [ ] App runs with `npm run dev`
- [ ] App opens in the browser and connects to the database

---

## Usage / Workflow

1. Start your services: `docker compose up -d`.
2. Start the app: `npm run dev`.
3. Do your work.
4. When finished, stop services: `docker compose down`.
5. If your environment gets into a bad state, reset it (see the reset command above) and start again.

---

## Troubleshooting

| Issue                                   | Possible Solution                                                         |
| --------------------------------------- | ------------------------------------------------------------------------- |
| `docker: command not found`             | Make sure Docker is installed and running (open Docker Desktop).          |
| Port already in use                     | Stop the app using that port, or change the port in your `.env`.          |
| App can't connect to the database       | Check `docker compose ps`, and confirm the DB values in `.env` are correct. |
| Migrations/seed fail                    | Ensure the database container is running before running migrations.       |
| "Works on my machine" differences       | Confirm your tool versions match the project's required versions.         |
| Changes not taking effect               | Restart the app; for service changes, run `docker compose down` then `up -d`. |

---

## References

- [Hardware & Equipment](Onboarding--Hardware-And-Equipment)
- [Software & Accounts](Onboarding--Software-And-Accounts)
- [Development Tools](Onboarding--Development-Tools)
- [Getting Started](Onboarding--Getting-Started)
- [First Week Onboarding Checklist](Onboarding--First-Week-Onboarding-Checklist)
- [Development Workflow](Development--Workflow)
