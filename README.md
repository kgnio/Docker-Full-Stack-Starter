# 🐳 Docker Full-Stack Starter

A full-stack starter project focused on **Docker-based local development and deployment workflows**.

This repository provides a simple structure for running a frontend, backend, and database as separate services with Docker Compose. It is designed to be easy to inspect, extend, and adapt for small full-stack projects or learning environments.

---

## ✨ Features

- 🐳 **Docker Compose Setup** – Run multiple services with a single command
- ⚛️ **Frontend Service** – Ready to connect a React.js or Next.js frontend
- 🟢 **Backend Service** – Node.js/Express.js API structure
- 🍃 **Database Service** – Containerized database setup for local development
- 🔄 **Development Workflow** – Suitable for iterative local development
- 🚀 **Deployment-Friendly Structure** – Can be extended for staging or production use

---

## 🛠️ Tech Stack

- **Docker & Docker Compose** – Containerized development environment
- **React.js / Next.js** – Frontend application layer
- **Node.js + Express.js** – Backend API layer
- **MongoDB / PostgreSQL** – Database service, depending on project configuration
- **Nginx** – Optional reverse proxy layer for production-style setups

---

## 📦 Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/kgnio/Docker-Full-Stack-Starter.git
cd Docker-Full-Stack-Starter
```

### 2. Review the environment variables

Before starting the services, check whether the project includes `.env` or `.env.example` files for the frontend, backend, or database configuration.

Typical values may include:

```env
PORT=5000
DATABASE_URL=mongodb://database:27017/app
CLIENT_URL=http://localhost:3000
```

Adjust these values based on the actual services defined in `docker-compose.yml`.

### 3. Start the services with Docker Compose

```bash
docker compose up --build
```

For older Docker Compose installations, this command may also work:

```bash
docker-compose up --build
```

### 4. Access the app

Default service URLs are usually:

- Frontend → [http://localhost:3000](http://localhost:3000)
- Backend → [http://localhost:5000](http://localhost:5000)
- Database → Internal Docker network or exposed port depending on `docker-compose.yml`

Always check `docker-compose.yml` for the exact port mappings.

---

## 📂 Project Structure

```text
docker-fullstack-starter/
├── frontend/          # Frontend application
├── backend/           # Backend API service
├── db/                # Optional database configuration or seed files
├── docker-compose.yml # Service orchestration
└── README.md          # Project documentation
```

The structure is intentionally simple so it can be adapted to different full-stack setups.

---

## 🧪 Useful Docker Commands

### Start services

```bash
docker compose up
```

### Rebuild services

```bash
docker compose up --build
```

### Stop services

```bash
docker compose down
```

### Stop services and remove volumes

```bash
docker compose down -v
```

### View running containers

```bash
docker ps
```

### View logs

```bash
docker compose logs -f
```

---

## 🧭 Development Notes

This project is intended as a starter foundation, not a one-size-fits-all production architecture.

For real production usage, you should review and customize:

- Environment variable management
- Database persistence and backup strategy
- Container restart policies
- Reverse proxy configuration
- SSL/TLS setup
- CI/CD pipeline
- Logging and monitoring
- Security headers and rate limiting
- Image build optimization

---

## 🤝 Contributing

1. Fork the repository
2. Create your branch:

   ```bash
   git checkout -b feature/your-feature-name
   ```

3. Commit your changes:

   ```bash
   git commit -m "docs: improve project documentation"
   ```

4. Push to your branch:

   ```bash
   git push origin feature/your-feature-name
   ```

5. Open a Pull Request

---

## 📄 License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.