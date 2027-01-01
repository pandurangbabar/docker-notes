# Docker Commands

A collection of useful Docker commands for daily development.

| Command | Description |
|---|---|
| `docker compose up -d --build` | Build images and start containers in the background. |
| `docker compose up -d` | Start containers in the background. |
| `docker compose down` | Stop and remove containers and networks. |
| `docker compose ps` | List containers and their status. |
| `docker compose logs -f` | View and follow container logs. |
| `docker compose build` | Build Docker images. |
| `docker compose restart` | Restart all services. |
| `docker compose pull` | Pull the latest images. |

## Container Commands

| Command | Description |
|---|---|
| `docker ps` | List running containers. |
| `docker ps -a` | List all containers. |
| `docker exec -it CONTAINER bash` | Open a Bash shell inside a container. |
| `docker logs -f CONTAINER` | Follow container logs. |
| `docker restart CONTAINER` | Restart a container. |

## Image Commands

| Command | Description |
|---|---|
| `docker images` | List Docker images. |
| `docker image prune` | Remove unused images. |
| `docker pull IMAGE` | Download an image. |
