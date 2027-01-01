# Docker Commands

A collection of useful Docker commands for daily development, environment setup, and troubleshooting.

## Docker Compose

### 1. Build and Start Containers

```bash
docker compose up -d --build
```

**Description:**
- `up` – Creates and starts containers.
- `-d` – Runs containers in the background.
- `--build` – Forces Docker Compose to build or rebuild images before starting containers.

**When to use:**
- First-time Docker environment setup.
- After modifying a Dockerfile.
- After changing dependencies or PHP extensions in the Docker image.
- When you want to ensure containers use the latest locally built images.

**When not to use:**
- When you have not changed the Dockerfile or image build configuration.
- When you only want to start existing containers.
- When you want to save time by avoiding unnecessary image builds.

### 2. Start Containers

```bash
docker compose up -d
```

**Description:**

Creates and starts containers in the background. Docker Compose uses existing images when they are up to date and builds images if required by the configuration.

**When to use:**
- When starting your existing development environment.
- After stopping containers with `docker compose down`.
- When no image rebuild is required.

**When not to use:**
- When you have changed the Dockerfile and need to rebuild the image. Use `--build` instead.

### 3. Stop and Remove Containers

```bash
docker compose down
```

**Description:**

Stops and removes containers and networks created by Docker Compose. Named volumes are preserved by default.

**When to use:**
- When shutting down your development environment.
- When you want to recreate containers from scratch.

**When not to use:**
- When you only want to stop containers temporarily. Use `docker compose stop` instead.
- Avoid `-v` unless you intentionally want to remove associated named and anonymous volumes.

### 4. List Compose Containers

```bash
docker compose ps
```

**Description:**

Displays the containers associated with the current Docker Compose project, including their status and exposed ports.

**When to use:**
- To check whether services are running.
- To troubleshoot containers that have stopped or failed.

### 5. View Container Logs

```bash
docker compose logs -f
```

**Description:**

Displays logs from all Compose services and continuously follows new log output.

**When to use:**
- To troubleshoot application errors.
- To monitor services during startup.
- To investigate Docker container issues.

**Note:** Press `Ctrl + C` to stop following logs. Containers will continue running.

### 6. Build Images

```bash
docker compose build
```

**Description:**

Builds or rebuilds images for services configured with a `build` section in the Compose file. It does not start containers.

**When to use:**
- After modifying Dockerfiles.
- After changing build arguments or dependencies.
- When you want to build images before starting containers.

**When not to use:**
- When you only want to start existing containers without rebuilding images.

### 7. Restart Services

```bash
docker compose restart
```

**Description:**

Restarts existing containers without recreating them or rebuilding their images.

**When to use:**
- When a service becomes unresponsive.
- When you want to restart services without removing containers.

**When not to use:**
- When you have changed Docker Compose environment variables, ports, volumes, or other container configuration. Use `docker compose up -d` to recreate containers when necessary.

### 8. Pull Images

```bash
docker compose pull
```

**Description:**

Downloads the latest available images for services configured with an image reference.

**When to use:**
- When you want to download updated images from a registry.
- Before starting services that use newer image versions.

**When not to use:**
- When you only want to start existing containers.
- When you want to build an image from a local Dockerfile.

---

## Docker Container Commands

### 1. List Running Containers

```bash
docker ps
```

**Description:** Displays all currently running Docker containers.

### 2. List All Containers

```bash
docker ps -a
```

**Description:** Displays all containers, including stopped and exited containers.

### 3. Access Container Terminal

```bash
docker exec -it CONTAINER bash
```

**Description:** Opens an interactive Bash terminal inside a running container.

**Note:** Replace `CONTAINER` with the container name or ID.

### 4. View Container Logs

```bash
docker logs -f CONTAINER
```

**Description:** Displays container logs and continuously follows new output.

### 5. Restart Container

```bash
docker restart CONTAINER
```

**Description:** Stops and starts the specified container.

---

## Docker Image Commands

### 1. List Images

```bash
docker images
```

**Description:** Displays locally available Docker images.

### 2. Remove Unused Images

```bash
docker image prune
```

**Description:** Removes dangling images that are not tagged or referenced by a container.

**Note:** Review the confirmation prompt before proceeding.

### 3. Pull Image

```bash
docker pull IMAGE
```

**Description:** Downloads a Docker image from a container registry.

**Note:** Replace `IMAGE` with the required image name and tag.
