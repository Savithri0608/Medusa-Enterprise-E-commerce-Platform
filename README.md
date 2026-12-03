# Medusa Enterprise E-commerce Platform

A containerized, DevOps-focused e-commerce platform built using **Medusa.js, Next.js, Docker, PostgreSQL, and Redis**.

This project extends the Medusa DTC Starter with containerized application deployment, optimized Docker images, and a structured environment configuration approach.

The objective is to build a production-oriented e-commerce platform while implementing practical DevOps engineering practices.

---

## Architecture

```text
                   CLIENT
                     |
                     v
             Next.js Storefront
                 Port 8000
                     |
                     v
              Medusa Backend
                 Port 9000
                     |
             Docker Network
                     |
              +------+------+
              |             |
              v             v
          PostgreSQL      Redis
            5432           6379
```

All application containers communicate through a dedicated Docker bridge network.

## Technology Stack

| Category | Technology |
|---|---|
| E-commerce Backend | Medusa.js 2.23 |
| Frontend | Next.js 16 |
| Runtime | Node.js 22 |
| Package Manager | PNPM 10 |
| Containerization | Docker |
| Database | PostgreSQL 16 |
| Caching | Redis 7 |
| Frontend Build | Next.js Standalone |
| Container Network | Docker Bridge Network |

## Project Features

### E-commerce functionality

- Product catalog and variant selection
- Multi-region support
- Shopping cart and promotion codes
- Multi-step checkout
- Payment integration
- Customer accounts
- Order management

### DevOps implementation

- Dockerized backend and storefront
- Multi-stage Docker builds
- Optimized production images
- Next.js standalone deployment
- Dedicated Docker bridge network
- PostgreSQL and Redis containerization
- Externalized runtime environment configuration
- Persistent PostgreSQL data using Docker volumes

## Project Structure

```text
Medusa-Enterprise-E-commerce-Platform/
│
├── apps/
│   ├── backend/
│   │   ├── src/
│   │   ├── medusa-config.ts
│   │   └── package.json
│   │
│   └── storefront/
│       ├── src/
│       ├── public/
│       ├── next.config.js
│       └── package.json
│
├── Dockerfile.backend
├── Dockerfile.storefront
├── .dockerignore
├── .gitignore
├── package.json
├── pnpm-lock.yaml
├── pnpm-workspace.yaml
└── README.md
```

## Docker Implementation

The application is containerized into four services:

| Container | Image | Port |
|---|---|---|
| Backend | medusa-backend | 9000 |
| Storefront | medusa-storefront | 8000 |
| PostgreSQL | postgres:16 | 5432 |
| Redis | redis:7 | 6379 |

### 1. Docker Network

A dedicated bridge network enables communication between containers using their container names.

```powershell
docker network create medusa-network
```

### 2. PostgreSQL

PostgreSQL runs in a separate container with persistent storage.

```powershell
docker run -d `
  --name postgres `
  --network medusa-network `
  -p 5432:5432 `
  -v medusa-postgres-data:/var/lib/postgresql/data `
  --env-file backend.runtime.env `
  postgres:16
```

Configure the database credentials in the backend environment file. Do not commit credentials to Git.

### 3. Redis

```powershell
docker run -d `
  --name redis `
  --network medusa-network `
  -p 6379:6379 `
  redis:7
```

### 4. Backend Docker Image

Build the backend image:

```powershell
docker build -f Dockerfile.backend -t medusa-backend:2.3 .
```

Start the backend with its runtime configuration:

```powershell
docker run -d `
  --name medusa-backend `
  --network medusa-network `
  -p 9000:9000 `
  --env-file backend.runtime.env `
  medusa-backend:2.3
```

### 5. Storefront Docker Image

The storefront uses a multi-stage Docker build.

The build process separates dependency installation, application compilation, and production deployment.

Build the image:

```powershell
docker build -f Dockerfile.storefront -t medusa-storefront:1.4 .
```

Run the storefront:

```powershell
docker run -d `
  --name medusa-storefront `
  --network medusa-network `
  -p 8000:8000 `
  --env-file storefront.runtime.env `
  medusa-storefront:1.4
```

The runtime environment file contains the internal backend URL:

```env
NODE_ENV=production
PORT=8000
HOSTNAME=0.0.0.0
MEDUSA_BACKEND_INTERNAL_URL=http://medusa-backend:9000
```

Public Next.js configuration, including the publishable API key, is supplied during the storefront build.

**Important:** Keep environment files containing credentials out of version control.

## Docker Image Optimization

One of the major improvements in this project was reducing the Next.js storefront image size through multi-stage builds and Next.js standalone output.

| Metric | Before | After |
|---|---:|---:|
| Storefront image | 1.12 GB | 233 MB |
| Approximate reduction | | 79% |

The optimization involved:

- Separating dependencies, build, and production stages.
- Enabling Next.js standalone output.
- Copying only the required standalone runtime files.
- Excluding unnecessary development and build-time files from the production image.

This reduces image size and avoids shipping the complete development environment.

## Environment Configuration

The project uses separate environment configuration for backend and storefront services.

| Variable | Purpose |
|---|---|
| `DATABASE_URL` | PostgreSQL connection |
| `REDIS_URL` | Redis connection |
| `NEXT_PUBLIC_MEDUSA_BACKEND_URL` | Browser-facing Medusa backend URL |
| `NEXT_PUBLIC_MEDUSA_PUBLISHABLE_KEY` | Storefront publishable API key |
| `MEDUSA_BACKEND_INTERNAL_URL` | Internal Docker backend URL |
| `NEXT_PUBLIC_DEFAULT_REGION` | Default storefront region |

Environment files should remain local and must not be committed to the repository.

## Running the Application

Check running containers:

```powershell
docker ps
```

Check backend logs:

```powershell
docker logs medusa-backend
```

Check storefront logs:

```powershell
docker logs medusa-storefront
```

Check PostgreSQL logs:

```powershell
docker logs postgres
```

Check Redis logs:

```powershell
docker logs redis
```

### Application URLs

| Service | URL |
|---|---|
| Storefront | http://localhost:8000 |
| Medusa Backend | http://localhost:9000 |
| Medusa Admin | http://localhost:9000/app |
| Backend Health | http://localhost:9000/health |

---

## Current Implementation Status

- [x] Medusa backend containerization
- [x] PostgreSQL containerization
- [x] Redis containerization
- [x] Dedicated Docker network
- [x] Storefront containerization
- [x] Multi-stage Docker builds
- [x] Next.js standalone deployment
- [x] Storefront image optimization
- [x] Runtime environment configuration
- [x] Storefront-to-backend container communication

## Planned Improvements

The following are future implementation goals, not completed features:

- [ ] Docker Compose orchestration
- [ ] Terraform infrastructure as code
- [ ] AWS deployment
- [ ] GitHub Actions CI/CD pipeline
- [ ] Container image vulnerability scanning
- [ ] Monitoring with Prometheus and Grafana
- [ ] Centralized logging

## Learning Objectives

This project demonstrates practical experience with:

- Docker multi-stage builds
- Container networking
- Application containerization
- Environment and configuration management
- Database persistence
- Production-oriented application packaging
- Image size optimization
- Troubleshooting distributed containerized applications

---

**Note:** This project is a work in progress. Infrastructure automation, CI/CD, monitoring, and cloud deployment are planned for subsequent development stages.

## License

This project is based on the [Medusa DTC Starter](https://github.com/medusajs/dtc-starter). Refer to the original repository and its license for upstream licensing information.
