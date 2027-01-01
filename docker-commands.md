# Docker Commands

A collection of useful Docker commands for daily development, environment setup, and troubleshooting.

## Docker Compose

### ▶ Build and Start Containers

```bash
docker compose up -d --build
```

**Description:**
- `up` – Creates and starts containers.
- `-d` – Runs containers in the background.
- `--build` – Builds or rebuilds images before starting containers.

**When to use:**
- First-time Docker environment setup.
- After modifying a Dockerfile.
- After changing PHP extensions or image dependencies.

**When not to use:**
- When no Dockerfile or image build configuration has changed.
- When you only want to start existing containers.

### ▶ Start Containers

```bash
docker compose up -d
```

**Description:**

Creates and starts containers in the background. Builds images if required by the configuration.

**When to use:**
- When starting your existing development environment.
- When no explicit image rebuild is required.

**When not to use:**
- When you have changed the Dockerfile and need to rebuild the image.

### ▶ Stop and Remove Containers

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

### ▶ List Compose Containers

```bash
docker compose ps
```

**Description:** Displays containers associated with the current Docker Compose project, including their status and exposed ports.

### ▶ View Container Logs

```bash
docker compose logs -f
```

**Description:** Displays logs from all Compose services and continuously follows new log output.

**Note:** Press `Ctrl + C` to stop following logs. Containers will continue running.

### ▶ Build Images

```bash
docker compose build
```

**Description:** Builds or rebuilds images for services configured with a `build` section. It does not start containers.

### ▶ Restart Services

```bash
docker compose restart
```

**Description:** Restarts existing containers without recreating them or rebuilding their images.

### ▶ Pull Images

```bash
docker compose pull
```

**Description:** Downloads images for services configured with an image reference from a container registry.

---

## Docker Container Commands

### ▶ List Running Containers

```bash
docker ps
```

**Description:** Displays all currently running Docker containers.

### ▶ List All Containers

```bash
docker ps -a
```

**Description:** Displays all containers, including stopped and exited containers.

### ▶ Access Container Terminal

```bash
docker exec -it CONTAINER bash
```

**Description:** Opens an interactive Bash terminal inside a running container.

**Note:** Replace `CONTAINER` with the container name or ID.

### ▶ View Container Logs

```bash
docker logs -f CONTAINER
```

**Description:** Displays container logs and continuously follows new output.

### ▶ Restart Container

```bash
docker restart CONTAINER
```

**Description:** Stops and starts the specified container.

---

## Docker Image Commands

### ▶ List Images

```bash
docker images
```

**Description:** Displays locally available Docker images.

### ▶ Remove Unused Images

```bash
docker image prune
```

**Description:** Removes dangling images that are not tagged or referenced by a container.

### ▶ Pull Image

```bash
docker pull IMAGE
```

**Description:** Downloads a Docker image from a container registry.

**Note:** Replace `IMAGE` with the required image name and tag.

---

## Docker Network Commands

*More commands will be added here.*

## Docker Volume Commands

*More commands will be added here.*

## Docker Troubleshooting

*More commands will be added here.*
