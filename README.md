# ContainerMon – Container Resource Monitor

A Docker-based container monitoring dashboard that allows users to monitor, inspect, and manage Docker containers through a web interface.

## Overview

ContainerMon is a full-stack web application built to simplify Docker container management. It provides a centralized dashboard to view running containers, monitor resource usage, inspect container details and logs, and perform container operations such as starting, stopping, and restarting containers.

The application uses Dockerode to communicate with the Docker Engine through its socket and exposes the required functionality through REST APIs.

## Features

- **Docker Connection Status:** Check the connectivity status of the Docker Engine.
- **Container Monitoring:** View available containers and their details.
- **Resource Statistics:** Monitor container CPU and network metrics.
- **Container Logs:** Retrieve and inspect container logs.
- **Container Management:** Start, stop, and restart containers directly from the dashboard.
- **REST API Integration:** Communicate between the frontend and backend using REST APIs.
- **Containerized Deployment:** Deploy the frontend and backend as separate Docker containers.
- **Nginx Reverse Proxy:** Route frontend API requests to the backend service.

## Tech Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, TypeScript, HTML, CSS |
| Backend | Node.js, Express.js, TypeScript |
| Docker Integration | Dockerode, Docker Engine |
| Reverse Proxy | Nginx |
| Containerization | Docker, Docker Compose |
| API Communication | REST APIs |

## Architecture

The application follows a client-server architecture with separate frontend and backend services.

```text
                 User
                   |
                   v
          React Frontend
                   |
                   v
              Nginx
          (Reverse Proxy)
                   |
                   v
          Express Backend
                   |
                   v
              Dockerode
                   |
                   v
             Docker Engine
                   |
                   v
           Docker Containers
```

## Project Structure

```text
ContainerMon/
│
├── backend/
│   ├── src/
│   │   ├── config/
│   │   ├── controllers/
│   │   ├── routes/
│   │   ├── services/
│   │   ├── types/
│   │   └── server.ts
│   └── Dockerfile
│
├── frontend/
│   ├── src/
│   ├── Dockerfile
│   ├── nginx.conf
│   └── package.json
│
└── docker-compose.yml
```

## Getting Started

### Prerequisites

Make sure you have the following installed:

- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- [Git](https://git-scm.com/)

### 1. Clone the Repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd ContainerMon
```

### 2. Build and Start the Containers

Run the following command from the project root directory:

```bash
docker compose up -d --build
```

This command builds the frontend and backend Docker images and starts both services.

### 3. Access the Application

Open your browser and navigate to:

```text
http://localhost:8080
```

### 4. Check Running Containers

```bash
docker compose ps
```

### 5. View Container Logs

```bash
docker compose logs -f
```

### 6. Stop the Application

```bash
docker compose down
```

## API Endpoints

The backend exposes the following REST API endpoints:

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Backend health check |
| GET | `/api/docker/status` | Check Docker Engine connectivity |
| GET | `/api/containers` | Retrieve container list |
| GET | `/api/containers/:id` | Get container details |
| GET | `/api/containers/:id/stats` | Retrieve container statistics |
| GET | `/api/containers/:id/cpu` | Retrieve CPU metrics |
| GET | `/api/containers/:id/network` | Retrieve network metrics |
| GET | `/api/containers/:id/logs` | Retrieve container logs |
| POST | `/api/containers/:id/start` | Start a container |
| POST | `/api/containers/:id/stop` | Stop a container |
| POST | `/api/containers/:id/restart` | Restart a container |

## Docker Images

The frontend and backend are built as separate Docker images and can be published to GitHub Container Registry (GHCR).

- Backend: `ghcr.io/sathyavaishnavi-sr/containermon-backend:v1`
- Frontend: `ghcr.io/sathyavaishnavi-sr/containermon-frontend:v1`

## Security Note

ContainerMon communicates with the Docker Engine through the Docker socket. Access to this socket provides powerful control over the host's Docker environment. Run the application only in trusted environments and avoid exposing it publicly without appropriate authentication and security controls.

## Future Enhancements

- Real-time resource monitoring and visualization.
- Container health monitoring and alerts.
- User authentication and role-based access control.
- Historical resource usage tracking.

## Author

**Sathya Vaishnavi S R**

GitHub: [@Sathyavaishnavi-SR](https://github.com/Sathyavaishnavi-SR)
