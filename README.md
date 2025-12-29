# n8n with PostgreSQL (Docker Compose)

This project provides a **production-ready n8n setup using Docker Compose with PostgreSQL**. It is designed to be simple, secure, and suitable for local development or small team deployments.

---

## 🚀 Features

* n8n running in Docker
* PostgreSQL 16 as the database backend
* Persistent volumes for workflows & database
* Environment-variable–based configuration
* Git-safe (secrets and runtime data are ignored)

---

## 📂 Project Structure

```text
.
├── docker-compose.yml
├── .gitignore
├── .env.example
├── README.md
├── n8n_data/        # (ignored) n8n runtime data
├── pg_data/         # (ignored) PostgreSQL data
└── workflows/       # (optional) exported workflows
```

---

## ⚙️ Prerequisites

Make sure you have the following installed:

* Docker
* Docker Compose (v2+ recommended)

Verify installation:

```bash
docker --version
docker compose version
```

---

## 🔐 Environment Configuration

Create a `.env` file from the example:

```bash
cp .env.example .env
```

Edit `.env` and set secure values:

```env
POSTGRES_USER=n8n
POSTGRES_PASSWORD=strongpassword
POSTGRES_DB=n8n

N8N_ENCRYPTION_KEY=your-very-secure-key
N8N_HOST=localhost
N8N_PORT=5678
N8N_PROTOCOL=http
WEBHOOK_URL=http://localhost:5678

TZ=Asia/Bangkok
GENERIC_TIMEZONE=Asia/Bangkok
```

❗ **Never commit the real `.env` file**

---

## ▶️ Start the Project

Run n8n and PostgreSQL:

```bash
docker compose up -d
```

Check running containers:

```bash
docker compose ps
```

Access n8n UI:

```
http://localhost:5678
```

---

## 🗄️ Data Persistence

* **PostgreSQL data** is stored in `pg_data/`
* **n8n data (credentials, workflows)** is stored in `n8n_data/`

These directories are excluded from Git for security.

---

## 🔁 Export Workflows (Recommended)

To version workflows in Git, export them as JSON:

```bash
docker exec -it n8n_n8n_1 n8n export:workflow --all --output=workflows/
```

Commit exported workflows:

```bash
git add workflows/
git commit -m "Export n8n workflows"
```

---

## 🔒 Security Notes

* Do not expose port `5678` publicly without authentication
* Always set a strong `N8N_ENCRYPTION_KEY`
* Use HTTPS + reverse proxy (NGINX / Traefik) for production

---

## 🧪 Stop & Clean Up

Stop services:

```bash
docker compose down
```

Stop and remove volumes (⚠️ deletes all data):

```bash
docker compose down -v
```

---

## 📌 Notes

* This setup uses PostgreSQL instead of SQLite (recommended for production)
* Suitable for local dev, staging, or small production workloads

---

## 📄 License

This project is provided as-is for educational and internal use.

---

## 🙌 Author

Maintained by the project team.
