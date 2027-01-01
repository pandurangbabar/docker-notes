# Docker Commands

A collection of commonly used Docker commands for daily development and troubleshooting.

## Docker Compose

### ➜ Build and Start Containers

```bash
docker compose up -d --build
```

**Description:**
- `up` – Creates and starts containers.
- `-d` – Runs containers in the background.
- `--build` – Builds or rebuilds images before starting containers.

**Note:** Use this command after modifying a Dockerfile, PHP extensions, or other image build configurations.

### ➜ Start Containers

```bash
docker compose up -d
```

**Description:** Creates and starts containers in the background without forcing an image rebuild.

### ➜ Stop and Remove Containers

```bash
docker compose down
```

**Description:** Stops and removes containers and networks. Named volumes are preserved by default.

### ➜ Check Container Status

```bash
docker compose ps
```

**Description:** Displays the status of containers managed by the current Docker Compose project.

### ➜ View Container Logs

```bash
docker compose logs -f
```

**Description:** Displays logs from all services and continuously follows new output.

**Note:** Press `Ctrl + C` to stop following logs. Containers continue running.

### ➜ Restart Containers

```bash
docker compose restart
```

**Description:** Restarts existing containers without rebuilding images or recreating containers.

## Docker Container Commands

### ➜ List Running Containers

```bash
docker ps
```

**Description:** Displays all currently running Docker containers.

### ➜ Access Container Terminal

```bash
docker exec -it CONTAINER bash
```

**Description:** Opens an interactive Bash terminal inside a running container.

**Note:** Replace `CONTAINER` with the container name or ID.

### ➜ View Container Logs

```bash
docker logs -f CONTAINER
```

**Description:** Displays logs from a specific container and continuously follows new output.

## Docker Image Commands

### ➜ List Docker Images

```bash
docker images
```

**Description:** Displays all locally available Docker images.
