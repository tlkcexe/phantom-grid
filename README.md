# Phantom-Grid

A production-ready Infrastructure as Code (IaC) blueprint utilizing Docker Compose. It provisions a highly secure, multi-container microservices environment designed with strict network isolation and reverse proxy routing.

## Architecture & Topology

The stack consists of three primary layers:
1. **Edge Proxy (Nginx):** The only container exposed to the public internet. It handles incoming HTTP/HTTPS traffic, strips server tokens, enforces security headers, applies rate-limiting, and routes valid requests to the internal API.
2. **Core API (Node.js):** The application layer. It resides on an internal network bridge, completely shielded from direct public access. It processes logic and interacts with the database.
3. **Secure Database (PostgreSQL):** Resides in a strictly `internal` Docker network. It possesses zero outgoing or incoming internet access, communicating exclusively with the Core API container to eliminate external breach vectors.

## Features
- **Zero-Trust Network:** Employs Docker's `internal: true` network driver for the backend services.
- **DDoS Mitigation:** Nginx configuration includes `limit_req_zone` for native API rate-limiting.
- **Persistent Storage:** Utilizes named Docker volumes (`pg_data`) to ensure database persistence across container teardowns and rebuilds.
- **Declarative Infrastructure:** Entire architecture is reproducible instantly via a single declarative YAML file.

## Deployment

Ensure you have [Docker](https://www.docker.com/) and Docker Compose installed on your host system (Linux, Windows, or macOS).

1. Clone the repository:
   ```bash
   git clone [https://github.com/yourusername/phantom-grid.git](https://github.com/yourusername/phantom-grid.git)
   cd phantom-grid
   ```

2. Spin up the infrastructure in detached mode:
   ```bash
   docker-compose up -d
   ```

3. Verify the network topology and container health:
   ```bash
   docker ps
   docker network ls
   ```

To gracefully stop and remove the containers (preserving the database volume):
```bash
docker-compose down
```