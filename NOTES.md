# Block 1: Node App and Dockerfile

## 1. Project Overview

The objective of this block is to create a simple Node.js application using Express, write automated tests, containerize the application using Docker, and run it securely using Docker Compose.

The application provides two endpoints:
- `/` – Returns a welcome message and application version.
- `/health` – Returns the application health status.

## 2. Application Details

**Technology Stack:**
- Node.js – JavaScript runtime environment.
- Express.js – Web framework used to create API endpoints.
- Jest – Testing framework.
- Supertest – Used to test HTTP endpoints.
- Docker – Used to containerize the application.
- Docker Compose – Used to build and run the application container.

**Application Port:** 3000

## 3. API Endpoints

| Endpoint | Method | Description | Expected Status |
|---|---|---|---|
| `/` | GET | Returns welcome message and version | 200 |
| `/health` | GET | Checks application health | 200 |
| `/does-not-exist` | GET | Tests an unknown route | 404 |

## 4. Automated Testing

Jest and Supertest are used to test the application endpoints.

Command used:

`npm test`

Test cases:
1. GET `/` returns a welcome message.
2. GET `/health` returns status `ok`.
3. An unknown route returns HTTP 404.

**Result:** All 3 test cases passed.

## 5. Docker Configuration

A Dockerfile was created inside the `app` directory to build the application image.

Important Docker instructions:

- `FROM node:26.13.1-slim` – Uses a lightweight Node.js base image.
- `WORKDIR /app` – Sets the working directory inside the container.
- `COPY` – Copies application files into the image.
- `RUN npm ci --omit=dev` – Installs production dependencies only.
- `ENV` – Sets environment variables.
- `EXPOSE 3000` – Documents the application port.
- `USER node` – Runs the application using a non-root user.
- `CMD` – Starts the Node.js server.

## 6. Docker Layer Caching

Docker uses layer caching to avoid repeating unchanged build steps.

The Dockerfile copies `package.json` and `package-lock.json` before copying the application source code.

Therefore, when only application source code changes, Docker can reuse the cached dependency installation layer.

**Observation:** During the second Docker build, the dependency installation step was reused from cache.

## 7. Docker Image Details

- Image Name: `cicd-demo-app`
- Image Tag: `local`
- Base Image: `node:26.13.1-slim`
- Content Size: 88.1 MB
- Disk Usage: 387 MB

## 8. Docker Compose

Docker Compose is used to build, start, and manage the application container through the `docker-compose.yml` configuration file.

The configuration includes:

- Building the image from the `app` directory.
- Mapping host port 3000 to container port 3000.
- Setting `APP_VERSION=local`.
- Configuring an automatic health check.

Command used:

`docker compose up --build -d`

## 9. Health Check

Docker Compose uses the `/health` endpoint to check whether the application is responding correctly.

- Health endpoint: `/health`
- Expected HTTP status: 200
- Expected response: `{"status":"ok"}`
- Check interval: 10 seconds
- Timeout: 3 seconds
- Retries: 3

## 10. Container Security

The application runs using the unprivileged `node` user instead of the root user.

Commands used to verify:

- `docker compose exec app whoami`
- `docker compose exec app id`

Expected username: `node`

Running containers as non-root users reduces unnecessary privileges and improves container security.

## 11. Important Commands

| Command | Purpose |
|---|---|
| `npm install` | Installs dependencies |
| `npm test` | Runs automated tests |
| `npm start` | Starts the application |
| `docker build -t cicd-demo-app:local .` | Builds Docker image |
| `docker images` | Lists Docker images |
| `docker compose up --build -d` | Builds and starts containers |
| `docker compose ps` | Checks container status |
| `docker compose logs app` | Displays application logs |
| `docker compose exec app whoami` | Checks container user |
| `docker compose down` | Stops and removes containers |

## 12. Conclusion

In Block 1, a Node.js Express application was developed and tested successfully. A Docker image was created using a Dockerfile with optimized layer caching and production-only dependencies. Docker Compose was configured to run the application with port mapping and health checks. The container was designed to run using a non-root user to improve security.

This block establishes the foundation for the next stages of the CI/CD pipeline and Kubernetes deployment.