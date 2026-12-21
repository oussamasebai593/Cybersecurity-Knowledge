# Docker Commands – Complete Practical Reference

## 1. Introduction

Docker provides a command-line interface (CLI) that allows administrators and developers to manage containers, images, networks, volumes, and other Docker resources.

The Docker CLI communicates with the Docker Daemon through the Docker API.

This document provides a practical reference to essential Docker commands, including:

- Docker System Management.
- Image Management.
- Container Management.
- Container Inspection.
- Logs and Monitoring.
- Docker Networking.
- Docker Volumes.
- Resource Management.
- Security and Auditing.
- Cleanup and Troubleshooting.
- Registry Operations.

---

# 2. Docker System Commands

These commands provide information about the Docker installation and its environment.

### 2.1 Check Docker Version

```bash
docker version
```

Displays the installed Docker Client and Server versions.

### 2.2 Display Docker System Information

```bash
docker info
```

Displays information such as:

- Containers.
- Images.
- Storage Driver.
- Operating System.
- Architecture.
- Docker Root Directory.
- Security Options.
- Available CPUs and Memory.

### 2.3 Display Docker Help

```bash
docker --help
```

Displays available Docker commands.

### 2.4 Get Help for a Specific Command

```bash
docker run --help
```

Displays the available options and parameters for `docker run`.

### 2.5 Check Docker Daemon Status (Linux)

```bash
sudo systemctl status docker
```

Checks whether the Docker service is running.

Start Docker:

```bash
sudo systemctl start docker
```

Stop Docker:

```bash
sudo systemctl stop docker
```

Restart Docker:

```bash
sudo systemctl restart docker
```

Enable Docker at startup:

```bash
sudo systemctl enable docker
```

View Docker service logs:

```bash
sudo journalctl -u docker
```

Follow logs in real time:

```bash
sudo journalctl -u docker -f
```

---

# 3. Docker Image Management

Images are templates used to create containers.

### 3.1 List Local Images

```bash
docker images
```

Displays locally available Docker images.

Alternative:

```bash
docker image ls
```

### 3.2 Download an Image

```bash
docker pull nginx
```

Downloads the Nginx image from the default registry.

Download a specific version:

```bash
docker pull nginx:1.27
```

Download an image from another registry:

```bash
docker pull ghcr.io/owner/image:tag
```

### 3.3 Build an Image

```bash
docker build -t myapp:v1 .
```

Parameters:

| Parameter | Description |
|---|---|
| `build` | Builds an image. |
| `-t` | Assigns an image name and tag. |
| `myapp:v1` | Image name and version. |
| `.` | Build context (current directory). |

### 3.4 Build Without Using Cache

```bash
docker build --no-cache -t myapp:v1 .
```

Forces Docker to execute build steps without using previously cached build layers.

### 3.5 Build Using a Specific Dockerfile

```bash
docker build -f Dockerfile.prod -t myapp:production .
```

The `-f` option specifies the Dockerfile path.

### 3.6 Remove an Image

```bash
docker rmi nginx
```

Removes the specified image if it is not being used by existing containers.

### 3.7 Remove an Image by ID

```bash
docker rmi IMAGE_ID
```

### 3.8 Inspect an Image

```bash
docker image inspect nginx
```

Displays detailed image metadata, including:

- Image ID.
- Architecture.
- Operating System.
- Layers.
- Configuration.
- Environment variables.
- Exposed ports.

### 3.9 Display Image History

```bash
docker history nginx
```

Displays the history of image layers and their build instructions.

### 3.10 Tag an Image

```bash
docker tag myapp:v1 myapp:production
```

Creates another tag referencing the same image content.

### 3.11 Save an Image to a TAR File

```bash
docker save -o myapp.tar myapp:v1
```

Exports an image to an archive.

### 3.12 Load an Image from a TAR File

```bash
docker load -i myapp.tar
```

Loads an image archive into the local Docker image store.

---

# 4. Docker Container Management

Containers are runnable instances of Docker images.

### 4.1 Create and Start a Container

```bash
docker run nginx
```

Creates and starts a container using the Nginx image.

### 4.2 Run in Detached Mode

```bash
docker run -d nginx
```

The `-d` option runs the container in the background.

### 4.3 Assign a Container Name

```bash
docker run -d --name web-server nginx
```

The `--name` option assigns a recognizable container name.

### 4.4 Publish Container Ports

```bash
docker run -d -p 8080:80 nginx
```

Maps:

- Host port: 8080.
- Container port: 80.

Access the application through:

```text
http://localhost:8080
```

Bind the published port to localhost only:

```bash
docker run -d -p 127.0.0.1:8080:80 nginx
```

### 4.5 Run an Interactive Container

```bash
docker run -it ubuntu bash
```

Parameters:

- `-i`: Keeps standard input open.
- `-t`: Allocates a terminal.
- `ubuntu`: Image.
- `bash`: Command executed inside the container.

### 4.6 Run a Temporary Container

```bash
docker run --rm ubuntu echo "Hello Docker"
```

The `--rm` option automatically removes the container after it exits.

### 4.7 List Running Containers

```bash
docker ps
```

Displays currently running containers.

### 4.8 List All Containers

```bash
docker ps -a
```

Displays running and stopped containers.

### 4.9 List Only Container IDs

```bash
docker ps -q
```

Useful when passing container IDs to other commands.

### 4.10 Stop a Container

```bash
docker stop web-server
```

Gracefully stops a running container.

### 4.11 Kill a Container

```bash
docker kill web-server
```

Sends a termination signal immediately, using SIGKILL by default.

### 4.12 Start a Stopped Container

```bash
docker start web-server
```

### 4.13 Restart a Container

```bash
docker restart web-server
```

### 4.14 Pause a Container

```bash
docker pause web-server
```

Suspends processes in a container.

### 4.15 Unpause a Container

```bash
docker unpause web-server
```

Resumes suspended processes.

### 4.16 Remove a Container

```bash
docker rm web-server
```

Removes a stopped container.

### 4.17 Force Remove a Container

```bash
docker rm -f web-server
```

Forcefully removes a running or stopped container.

**Warning:** Removing a container does not automatically remove named volumes associated with it.

### 4.18 Rename a Container

```bash
docker rename old-name new-name
```

Changes the container name.

---

# 5. Executing Commands Inside Containers

These commands are useful for debugging and inspecting containerized applications.

### 5.1 Open an Interactive Shell

```bash
docker exec -it web-server bash
```

Opens a Bash shell inside a running container.

Some minimal images do not include Bash. Use:

```bash
docker exec -it web-server sh
```

### 5.2 Execute a Single Command

```bash
docker exec web-server hostname
```

Executes a command without opening an interactive shell.

### 5.3 Execute as a Specific User

```bash
docker exec -u 10001 web-server id
```

The `-u` option specifies the user ID or username for the executed command.

### 5.4 Execute in a Specific Working Directory

```bash
docker exec -w /tmp web-server pwd
```

The `-w` option specifies the working directory.

### 5.5 Execute with Environment Variables

```bash
docker exec -e APP_MODE=debug web-server printenv APP_MODE
```

Sets an environment variable for the executed process.

---

# 6. Container Inspection and Information

Inspection commands help administrators understand container configuration and diagnose problems.

### 6.1 Inspect a Container

```bash
docker inspect web-server
```

Displays detailed JSON information.

### 6.2 Display Container Logs

```bash
docker logs web-server
```

Displays the container's available logs from its standard output and standard error streams.

### 6.3 Follow Logs in Real Time

```bash
docker logs -f web-server
```

The `-f` option follows new log entries.

### 6.4 Display Recent Logs

```bash
docker logs --tail 100 web-server
```

Displays the last 100 log lines.

### 6.5 Display Logs with Timestamps

```bash
docker logs -t web-server
```

Adds timestamps to log entries.

### 6.6 Display Logs from a Specific Time

```bash
docker logs --since 30m web-server
```

Displays logs generated during the last 30 minutes.

Another example:

```bash
docker logs --since "2026-12-20T10:00:00" web-server
```

### 6.7 Display Container Processes

```bash
docker top web-server
```

Displays processes running inside the container.

### 6.8 Display Container Changes

```bash
docker diff web-server
```

Shows filesystem changes made to the container's writable layer.

The output uses:

- `A`: Added.
- `C`: Changed.
- `D`: Deleted.

### 6.9 Display Container Port Mappings

```bash
docker port web-server
```

Displays published port mappings.

### 6.10 Display Container Statistics

```bash
docker stats
```

Displays real-time resource usage for running containers.

Display statistics for one container:

```bash
docker stats web-server
```

Display a single snapshot:

```bash
docker stats --no-stream
```

---

# 7. Docker Networking Commands

Docker networking allows containers to communicate with each other and external networks.

### 7.1 List Networks

```bash
docker network ls
```

Displays available Docker networks.

### 7.2 Inspect a Network

```bash
docker network inspect bridge
```

Displays detailed network configuration.

### 7.3 Create a Network

```bash
docker network create app_network
```

Creates a custom bridge network.

### 7.4 Create a Network with a Specific Driver

```bash
docker network create --driver bridge app_network
```

The `--driver` option specifies the network driver.

### 7.5 Connect a Container to a Network

```bash
docker network connect app_network web-server
```

Connects an existing container to a network.

### 7.6 Disconnect a Container

```bash
docker network disconnect app_network web-server
```

Disconnects the container from the specified network.

### 7.7 Remove a Network

```bash
docker network rm app_network
```

Removes a network if no containers are connected to it.

### 7.8 Remove Unused Networks

```bash
docker network prune
```

Removes unused custom networks.

**Security Note:** Network isolation is important when deploying applications containing Frontend, Backend, and Database services.

---

# 8. Docker Volume Commands

Volumes provide persistent storage for containers.

### 8.1 List Volumes

```bash
docker volume ls
```

### 8.2 Create a Volume

```bash
docker volume create database_data
```

### 8.3 Inspect a Volume

```bash
docker volume inspect database_data
```

### 8.4 Remove a Volume

```bash
docker volume rm database_data
```

### 8.5 Remove Unused Volumes

```bash
docker volume prune
```

### 8.6 Run a Container with a Named Volume

```bash
docker run -d \
  --name database \
  -v database_data:/var/lib/postgresql/data \
  postgres:17
```

The volume stores database data independently of the container's writable layer.

### 8.7 Run a Container with a Bind Mount

```bash
docker run -d \
  --name web \
  -v /home/user/html:/usr/share/nginx/html:ro \
  nginx
```

Mounts a host directory inside the container.

The `:ro` option makes the mount read-only from the container's perspective.

---

# 9. Docker Compose Commands

Docker Compose manages multi-container applications using YAML configuration files.

### 9.1 Start Services

```bash
docker compose up
```

Creates and starts the services defined in the Compose file.

### 9.2 Start Services in Detached Mode

```bash
docker compose up -d
```

Runs services in the background.

### 9.3 Stop Services

```bash
docker compose stop
```

Stops running services without removing their containers.

### 9.4 Stop and Remove Services

```bash
docker compose down
```

Stops and removes containers and networks created by the Compose project.

Named volumes are retained by default.

### 9.5 Remove Containers and Volumes

```bash
docker compose down -v
```

Also removes Compose-managed named and anonymous volumes.

**Warning:** This can permanently delete persistent application data.

### 9.6 Build Services

```bash
docker compose build
```

Builds images defined by the Compose configuration.

### 9.7 Build and Start Services

```bash
docker compose up -d --build
```

Builds required images and starts services.

### 9.8 Display Service Status

```bash
docker compose ps
```

### 9.9 Display Service Logs

```bash
docker compose logs
```

### 9.10 Follow Service Logs

```bash
docker compose logs -f
```

### 9.11 Display Logs for a Specific Service

```bash
docker compose logs -f backend
```

### 9.12 Execute a Command in a Service

```bash
docker compose exec backend sh
```

### 9.13 Restart Services

```bash
docker compose restart
```

### 9.14 Validate Compose Configuration

```bash
docker compose config
```

Displays the resolved Compose configuration and checks its structure.

Be careful: the rendered configuration may contain resolved sensitive environment values. Do not publish its output without reviewing it.

---

# 10. Docker Resource Management

These commands help monitor and manage Docker resource consumption.

### 10.1 Display Docker Disk Usage

```bash
docker system df
```

Displays disk space used by:

- Images.
- Containers.
- Local volumes.
- Build cache.

### 10.2 Detailed Disk Usage

```bash
docker system df -v
```

Displays more detailed disk usage information.

### 10.3 Monitor Container Resources

```bash
docker stats
```

### 10.4 Set Memory Limits

```bash
docker run -d \
  --name limited-app \
  --memory="512m" \
  nginx
```

### 10.5 Set CPU Limits

```bash
docker run -d \
  --name cpu-limited-app \
  --cpus="1.0" \
  nginx
```

### 10.6 Set Process Limits

```bash
docker run -d \
  --name process-limited-app \
  --pids-limit=100 \
  nginx
```

### 10.7 Configure Restart Policies

```bash
docker run -d \
  --restart unless-stopped \
  nginx
```

Common restart policies:

| Policy | Description |
|---|---|
| `no` | Do not automatically restart. |
| `on-failure` | Restart after a non-zero exit status. |
| `always` | Always restart the container when applicable. |
| `unless-stopped` | Restart unless explicitly stopped by the user or administrator. |

---

# 11. Docker Security Commands

These commands help administrators review and improve container security.

### 11.1 Run a Container as Non-root

```bash
docker run -d \
  --name secure-app \
  --user 10001:10001 \
  nginx:alpine
```

Runs the container process using the specified UID and GID.

The image and application must support this user configuration.

### 11.2 Drop All Linux Capabilities

```bash
docker run -d \
  --name restricted-app \
  --cap-drop ALL \
  nginx:alpine
```

Removes all Linux capabilities from the container.

### 11.3 Drop Specific Capabilities

```bash
docker run -d \
  --cap-drop NET_RAW \
  nginx:alpine
```

Removes the specified capability.

### 11.4 Enable Read-only Filesystem

```bash
docker run -d \
  --name readonly-app \
  --read-only \
  --tmpfs /var/cache/nginx \
  --tmpfs /var/run \
  nginx:alpine
```

Prevents modifications to the container root filesystem while allowing temporary writable paths.

### 11.5 Apply a Memory Limit

```bash
docker run -d \
  --memory=512m \
  nginx:alpine
```

Limits the container's memory consumption.

### 11.6 Inspect Container Security Settings

```bash
docker inspect secure-app
```

Review:

- User.
- Privileged mode.
- Capabilities.
- Security options.
- Read-only root filesystem.
- Mounts.

### 11.7 Scan an Image with Trivy

```bash
trivy image nginx:alpine
```

### 11.8 Scan High and Critical Vulnerabilities

```bash
trivy image \
  --severity HIGH,CRITICAL \
  nginx:alpine
```

### 11.9 Scan Docker Configuration Files

```bash
trivy config .
```

Scans supported configuration files in the current directory for security misconfigurations.

### 11.10 Audit Docker Configuration

Docker Bench for Security:

```bash
git clone https://github.com/docker/docker-bench-security.git

cd docker-bench-security
```

Follow the project's official instructions to run the audit in your lab.

The audit requires access to Docker and host configuration information. Review its execution requirements before running it on production systems.

---

# 12. Docker Registry Commands

Registries store and distribute container images.

### 12.1 Log in to a Registry

```bash
docker login
```

Authenticates against the default registry.

For another registry:

```bash
docker login ghcr.io
```

Avoid placing passwords directly in command-line arguments.

For automated environments, use supported credential helpers or secure standard-input authentication.

### 12.2 Log Out

```bash
docker logout
```

### 12.3 Tag an Image

```bash
docker tag myapp:v1 username/myapp:v1
```

### 12.4 Push an Image

```bash
docker push username/myapp:v1
```

Uploads the image to the configured registry.

### 12.5 Pull an Image

```bash
docker pull username/myapp:v1
```

Downloads the image from the registry.

---

# 13. Docker Cleanup Commands

Docker can accumulate unused images, containers, networks, and build cache.

Cleanup commands should be used carefully.

### 13.1 Remove Stopped Containers

```bash
docker container prune
```

Removes all stopped containers.

### 13.2 Remove Unused Images

```bash
docker image prune
```

Removes dangling images by default.

### 13.3 Remove All Unused Images

```bash
docker image prune -a
```

Removes images not referenced by existing containers.

### 13.4 Remove Unused Networks

```bash
docker network prune
```

### 13.5 Remove Unused Volumes

```bash
docker volume prune
```

Review volumes carefully before deletion.

### 13.6 Remove Build Cache

```bash
docker builder prune
```

### 13.7 General Cleanup

```bash
docker system prune
```

Removes unused containers, networks, dangling images, and build cache.

### 13.8 Aggressive Cleanup

```bash
docker system prune -a
```

Removes more unused image data.

**Important:** Avoid using destructive cleanup commands on production systems without reviewing what will be removed.

Volumes are not removed by ordinary `docker system prune`; additional options can change that behavior.

---

# 14. Docker Export and Import

Docker provides commands for exporting container filesystems and importing them as images.

### 14.1 Export a Container Filesystem

```bash
docker export -o container.tar web-server
```

Exports the container filesystem to a TAR archive.

### 14.2 Import an Archive as an Image

```bash
docker import container.tar imported-image:v1
```

Creates a new image from an exported filesystem archive.

### Important Difference: Save vs Export

| Command | Purpose |
|---|---|
| `docker save` | Saves image layers and image metadata. |
| `docker load` | Loads an image archive. |
| `docker export` | Exports a container filesystem. |
| `docker import` | Creates an image from a filesystem archive. |

Exporting a container does not preserve its original image history or full configuration.

---

# 15. Docker Troubleshooting Commands

These commands help identify common Docker problems.

### 15.1 Check Running Containers

```bash
docker ps
```

### 15.2 Check All Containers

```bash
docker ps -a
```

### 15.3 Inspect a Failed Container

```bash
docker inspect container_name
```

### 15.4 Review Container Logs

```bash
docker logs container_name
```

### 15.5 Check Container Processes

```bash
docker top container_name
```

### 15.6 Check Container Resource Usage

```bash
docker stats
```

### 15.7 Check Port Mappings

```bash
docker port container_name
```

### 15.8 Check Network Configuration

```bash
docker network inspect bridge
```

### 15.9 Check Docker Daemon Logs

```bash
sudo journalctl -u docker -n 100
```

### 15.10 Check Disk Usage

```bash
docker system df
```

### 15.11 Check Docker Service

```bash
sudo systemctl status docker
```

### Troubleshooting Reference

| Problem | Useful Commands |
|---|---|
| Container exits immediately | `docker ps -a`, `docker logs` |
| Application unavailable | `docker port`, `docker logs` |
| Image pull failure | `docker pull`, `docker info` |
| Container permission error | `docker inspect`, `docker exec` |
| Network communication issue | `docker network inspect` |
| High CPU usage | `docker stats` |
| High memory usage | `docker stats`, `docker inspect` |
| Disk space issue | `docker system df` |
| Docker daemon failure | `systemctl status docker`, `journalctl` |

---

# 16. Useful Docker Command Combinations

These combinations are useful during daily administration.

### 16.1 List Running Container Names

```bash
docker ps --format "{{.Names}}"
```

### 16.2 Display Container ID and Status

```bash
docker ps --format "table {{.ID}}\t{{.Names}}\t{{.Status}}"
```

### 16.3 Display All Image Names and Tags

```bash
docker images --format "table {{.Repository}}\t{{.Tag}}\t{{.Size}}"
```

### 16.4 Follow Logs for a Specific Container

```bash
docker logs -f --tail 100 web-server
```

### 16.5 Display Container IP Address

```bash
docker inspect \
  -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' \
  web-server
```

### 16.6 Display Container Restart Count

```bash
docker inspect -f '{{.RestartCount}}' web-server
```

### 16.7 Display Container Exit Code

```bash
docker inspect -f '{{.State.ExitCode}}' web-server
```

### 16.8 Display Container Start Time

```bash
docker inspect -f '{{.State.StartedAt}}' web-server
```

---

# 17. Essential Commands Quick Reference

| Category | Command | Purpose |
|---|---|---|
| System | `docker version` | Docker version |
| System | `docker info` | System information |
| Images | `docker images` | List images |
| Images | `docker pull` | Download image |
| Images | `docker build` | Build image |
| Images | `docker rmi` | Remove image |
| Containers | `docker run` | Create and start |
| Containers | `docker ps` | Running containers |
| Containers | `docker ps -a` | All containers |
| Containers | `docker stop` | Stop container |
| Containers | `docker start` | Start container |
| Containers | `docker rm` | Remove container |
| Execution | `docker exec` | Execute a command |
| Logs | `docker logs` | Display logs |
| Inspection | `docker inspect` | Inspect object |
| Monitoring | `docker stats` | Resource usage |
| Networking | `docker network ls` | List networks |
| Networking | `docker network inspect` | Inspect network |
| Volumes | `docker volume ls` | List volumes |
| Volumes | `docker volume inspect` | Inspect volume |
| Compose | `docker compose up -d` | Start services |
| Compose | `docker compose down` | Stop and remove services |
| Security | `docker inspect` | Review configuration |
| Cleanup | `docker system df` | Disk usage |
| Cleanup | `docker system prune` | Remove unused resources |

---

# 18. Official Documentation

| Resource | Link |
|---|---|
| Docker CLI Reference | https://docs.docker.com/reference/cli/docker/ |
| Docker Run Reference | https://docs.docker.com/reference/cli/docker/container/run/ |
| Docker Image Commands | https://docs.docker.com/reference/cli/docker/image/ |
| Docker Network Commands | https://docs.docker.com/reference/cli/docker/network/ |
| Docker Volume Commands | https://docs.docker.com/reference/cli/docker/volume/ |
| Docker Compose CLI | https://docs.docker.com/reference/cli/docker/compose/ |
| Docker Engine Security | https://docs.docker.com/engine/security/ |
| Docker System Prune | https://docs.docker.com/reference/cli/docker/system/prune/ |

---

# 19. Final Recommendations

Knowing Docker commands is not enough. A professional administrator or security engineer should understand:

1. What each command actually changes.
2. Which Docker resources are affected.
3. Whether an operation is reversible.
4. Whether persistent data can be lost.
5. What permissions are required.
6. What security implications the command introduces.
7. How to verify the result.

**Professional Tip:**

Before executing destructive commands such as `docker rm -f`, `docker volume prune`, or `docker system prune -a`, inspect the affected resources and understand their dependencies.

In production environments, always consider backups, service availability, and change-management procedures.

Use this document as a practical reference while working with Docker in development, administration, cybersecurity labs, and DevSecOps pipelines.
