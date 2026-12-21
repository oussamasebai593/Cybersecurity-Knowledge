# Docker Fundamentals

## 1. Introduction to Docker

### What is Docker?

Docker is an open-source platform that allows developers and system administrators to build, package, distribute, and run applications inside isolated environments called **Containers**.

A container packages an application together with its dependencies, libraries, runtime, and configuration files.

This allows applications to run consistently across different environments, such as:

- Development machines.
- Testing environments.
- Production servers.
- Cloud infrastructure.
- CI/CD pipelines.

### Why Docker?

Before containerization, applications often faced environment-related problems:

- Different software versions between development and production.
- Dependency conflicts.
- Difficult application deployment.
- Inconsistent configurations.
- Resource overhead associated with traditional virtual machines.

Docker helps address these problems by providing lightweight, portable, and reproducible application environments.

### Main Benefits

| Benefit | Explanation |
|---|---|
| Portability | Run applications across compatible environments. |
| Isolation | Separate application processes and resources. |
| Efficiency | Share the host operating system kernel. |
| Scalability | Easily create and remove application instances. |
| Consistency | Maintain similar environments across development and production. |
| Automation | Integrate containers into CI/CD pipelines. |
| Faster Deployment | Start containers without booting a complete guest OS. |

---

## 2. Containers vs Virtual Machines

Containers and Virtual Machines provide isolation, but they use different architectures.

### Virtual Machines

A Virtual Machine emulates a complete computer system using a hypervisor.

Each VM generally contains:

- Virtual hardware.
- A Guest Operating System.
- System libraries.
- Application dependencies.
- Applications.

### Containers

Containers isolate applications using operating system features such as:

- Linux Namespaces.
- Control Groups (cgroups).
- Linux capabilities.
- Security mechanisms such as Seccomp and AppArmor.

Containers share the host operating system kernel rather than running an independent guest kernel for every container.

### Architecture Comparison

| Feature | Virtual Machines | Containers |
|---|---|---|
| Virtualization | Hardware-level | OS-level |
| Operating System | Separate guest OS | Shared host kernel |
| Startup | Generally slower | Generally faster |
| Resource Usage | Generally higher | Generally lower |
| Isolation | Hardware virtualization boundary | OS-level isolation |
| Portability | VM images | Container images |
| Typical Usage | Running different OS environments | Packaging and deploying applications |

**Important:** Containers are not automatically as strongly isolated as virtual machines. Their security depends on the runtime, kernel configuration, permissions, and deployment settings.

---

## 3. Docker Architecture

Docker uses a client-server architecture.

Its main components are:

### 3.1 Docker Client

The Docker Client is the interface used to communicate with Docker.

Users interact with it through commands such as:

```bash
docker run nginx
docker ps
docker images
docker stop container_name
```

The Docker Client sends requests to the Docker Daemon through the Docker API.

### 3.2 Docker Daemon (dockerd)

The Docker Daemon is the background service responsible for managing Docker objects.

Its responsibilities include:

- Building images.
- Creating containers.
- Managing networks.
- Managing volumes.
- Communicating with registries.
- Managing container lifecycle operations.

### 3.3 Docker Engine

Docker Engine is the core containerization platform.

It includes:

- Docker Daemon.
- Docker API.
- Docker CLI integration.

### 3.4 Docker Registry

A Docker Registry stores and distributes Docker images.

Examples:

- Docker Hub.
- GitHub Container Registry (GHCR).
- Amazon Elastic Container Registry (ECR).
- Azure Container Registry (ACR).
- Private Docker Registries.

Example:

```bash
docker pull nginx
```

This command downloads an image from a registry, using Docker Hub by default when no other registry is specified.

### Architecture Overview

```text
              USER
                |
                v
          Docker CLI
                |
                v
           Docker API
                |
                v
         Docker Daemon
           (dockerd)
                |
       +--------+--------+
       |        |        |
       v        v        v
     Images  Containers Networks
                |
                v
             Volumes

                |
                v
         Docker Registry
          (Docker Hub)
```

**Note:** Docker uses several underlying components, including containerd and OCI-compatible runtimes such as runc, to manage container execution.

---

## 4. Core Docker Concepts

Understanding these concepts is essential before working with Docker in production environments.

### 4.1 Docker Image

A Docker Image is a read-only template used to create containers.

It contains:

- Application files.
- Dependencies.
- Libraries.
- Runtime components.
- Configuration instructions.
- Image metadata.

Example:

```bash
docker pull nginx
docker images
```

This downloads the Nginx image and displays available local images.

Images are built in layers. Each instruction in a Dockerfile may create a new filesystem layer, depending on the instruction and build process.

### 4.2 Docker Container

A Docker Container is a runnable instance of an image.

It includes the image filesystem plus a writable container layer and runtime configuration.

Example:

```bash
docker run -d --name web-server nginx
```

Explanation:

- `docker run`: Creates and starts a container.
- `-d`: Runs it in detached mode.
- `--name`: Assigns a container name.
- `nginx`: Specifies the image.

Useful commands:

```bash
docker ps
docker ps -a
docker stop web-server
docker start web-server
docker restart web-server
docker rm web-server
```

### 4.3 Image vs Container

| Docker Image | Docker Container |
|---|---|
| Template | Running or stopped instance |
| Read-only image layers | Image layers plus writable layer |
| Used to create containers | Executes the application |
| Can create multiple containers | Has an independent lifecycle |

**Real-world analogy:**

An image is like a software installation template, while a container is an actual running application created from that template.

### 4.4 Docker Layers

Docker Images are composed of layers.

Each layer represents filesystem changes introduced during the image build process.

Benefits:

- Reusability.
- Efficient storage.
- Faster builds through caching.
- Faster image distribution when layers are already available.

Example:

```dockerfile
FROM ubuntu:24.04

RUN apt-get update

RUN apt-get install -y nginx

COPY index.html /var/www/html/
```

The resulting image contains multiple filesystem layers.

### 4.5 Docker Volume

A Docker Volume is a storage mechanism used to persist data independently of a container's writable layer.

For example, a database container may be deleted and recreated without losing its persistent database files if they are stored in a correctly configured volume.

Example:

```bash
docker volume create database_data
```

### 4.6 Docker Network

Docker Networks allow containers to communicate with each other and, depending on their configuration, with external networks.

Example:

```bash
docker network create app_network
```

A custom bridge network can allow containers to communicate using their container names through Docker's embedded DNS.

### 4.7 Dockerfile

A Dockerfile is a text file containing instructions used to build a Docker image.

Example:

```dockerfile
FROM nginx:alpine

COPY index.html /usr/share/nginx/html/

EXPOSE 80
```

Build the image:

```bash
docker build -t my-nginx:v1 .
```

---

## 5. Container Lifecycle

A container has a lifecycle that can be managed through Docker commands.

### Main States

| State | Description |
|---|---|
| Created | Container created but not started. |
| Running | Container process is executing. |
| Paused | Container processes are suspended. |
| Restarting | Docker is restarting the container. |
| Exited | Main container process has stopped. |
| Dead | Container failed to reach a normal stopped state. |

### Lifecycle Commands

Create a container without starting it:

```bash
docker create --name test-container nginx
```

Start it:

```bash
docker start test-container
```

Pause it:

```bash
docker pause test-container
```

Unpause it:

```bash
docker unpause test-container
```

Stop it gracefully:

```bash
docker stop test-container
```

Remove it:

```bash
docker rm test-container
```

### Important Concept: Container Process

A container normally remains running while its primary process (PID 1 inside the container) is running.

When that process exits, the container stops.

This explains why some containers exit immediately after being launched.

---

## 6. How Docker Achieves Isolation

Docker uses several Linux kernel mechanisms to isolate containers.

### 6.1 Namespaces

Namespaces provide isolation by giving processes different views of system resources.

Important Linux namespaces include:

| Namespace | Purpose |
|---|---|
| PID | Isolates process identifiers. |
| NET | Isolates network interfaces and network configuration. |
| MNT | Isolates mount points. |
| UTS | Isolates hostname and domain information. |
| IPC | Isolates inter-process communication resources. |
| USER | Isolates user and group identifiers. |
| CGROUP | Isolates the view of control group resources. |

Example:

A process inside a container may see itself as PID 1, while the host operating system assigns it a different process identifier.

### 6.2 Control Groups (cgroups)

Control Groups manage and limit the resources consumed by processes.

They help control:

- CPU usage.
- Memory usage.
- I/O resources.
- Process resource consumption.

Example:

```bash
docker run -d \
  --name limited-container \
  --memory="512m" \
  --cpus="1.0" \
  nginx
```

This configures a memory limit of 512 MB and a CPU limit of one CPU's worth of processing capacity.

### 6.3 Linux Capabilities

Linux Capabilities divide traditional root privileges into smaller permissions.

Instead of giving a container extensive privileges, administrators can remove unnecessary capabilities.

Example:

```bash
docker run --cap-drop ALL nginx
```

This drops all Linux capabilities from the container.

Some applications may require specific capabilities, so configurations should be tested before production deployment.

### 6.4 Seccomp

Seccomp (Secure Computing Mode) is a Linux kernel security feature that restricts the system calls a process can use.

Docker supports Seccomp profiles to reduce the available system-call attack surface.

### 6.5 AppArmor and SELinux

These Linux security frameworks provide mandatory access control.

They can restrict what processes are allowed to access, even when traditional file permissions would otherwise allow access.

---

## 7. Docker Image Registries

A Registry is a service used to store, manage, and distribute container images.

### Docker Hub

Docker Hub is a widely used public image registry.

Example:

```bash
docker pull redis
docker pull nginx:alpine
```

### Private Registries

Organizations often use private registries to manage internal images.

Examples:

- GitHub Container Registry.
- Amazon ECR.
- Azure Container Registry.
- Self-hosted registries.

### Image Tags

Tags identify different versions or variants of an image.

Example:

```bash
docker pull nginx:1.27
docker pull nginx:alpine
```

**Security Best Practice:**

Avoid relying on mutable tags such as `latest` for production deployments. Prefer controlled versioning and, where appropriate, image digests.

Example:

```bash
docker pull nginx@sha256:<image-digest>
```

A digest identifies a specific image content reference, unlike a mutable tag.

---

## 8. Docker in Cybersecurity and DevSecOps

Docker is important in cybersecurity because containers are widely used in modern application infrastructure.

### 8.1 SOC and Security Monitoring

Docker can be used to deploy security monitoring platforms such as:

- Wazuh.
- Elastic Stack.
- Grafana.
- Prometheus.
- Security testing environments.

Example:

A SOC analyst may use Docker Compose to deploy a local monitoring environment containing Elasticsearch, Kibana, and supporting services.

### 8.2 Vulnerability Management

Container images may contain vulnerable operating system packages or application dependencies.

Security tools such as Trivy can scan images for known vulnerabilities.

Example:

```bash
trivy image nginx:alpine
```

The scan can identify known vulnerabilities in packages included in the image.

### 8.3 CI/CD Security

Docker can be integrated into CI/CD pipelines to automate:

1. Application build.
2. Docker image creation.
3. Image vulnerability scanning.
4. Image publishing.
5. Secure deployment.

Example pipeline:

```text
Developer Push
      |
      v
   GitHub
      |
      v
   Jenkins
      |
      v
Application Build
      |
      v
Docker Image Build
      |
      v
Trivy Security Scan
      |
      v
Security Validation
      |
      v
Docker Registry
      |
      v
Production Deployment
```

### 8.4 Container Runtime Security

Container security does not end after image scanning.

Organizations must also monitor running containers for suspicious activity, unexpected processes, abnormal network communication, and configuration violations.

---

## 9. Essential Docker Commands

| Command | Description |
|---|---|
| `docker version` | Displays Docker version information. |
| `docker info` | Displays Docker system information. |
| `docker images` | Lists local images. |
| `docker pull` | Downloads an image. |
| `docker build` | Builds an image. |
| `docker run` | Creates and starts a container. |
| `docker ps` | Lists running containers. |
| `docker ps -a` | Lists all containers. |
| `docker logs` | Displays container logs. |
| `docker exec` | Executes a command in a running container. |
| `docker inspect` | Displays detailed object information. |
| `docker stats` | Displays resource usage statistics. |
| `docker stop` | Stops a container. |
| `docker rm` | Removes a container. |
| `docker rmi` | Removes an image. |
| `docker volume ls` | Lists volumes. |
| `docker network ls` | Lists networks. |
| `docker system df` | Displays Docker disk usage. |

---

## 10. Docker Security Fundamentals

Docker provides isolation, but it does not automatically make applications secure.

Security depends on proper configuration and continuous monitoring.

### Essential Security Practices

1. **Use Non-root Users:** Avoid running applications as root inside containers whenever possible.

2. **Use Trusted Images:** Download images from trusted registries and verify their origins.

3. **Scan Images:** Use tools such as Trivy to detect known vulnerabilities.

4. **Apply Least Privilege:** Remove unnecessary Linux capabilities.

5. **Avoid Privileged Containers:** Do not use `--privileged` unless there is a clearly justified requirement.

6. **Protect Docker Socket:** Access to `/var/run/docker.sock` can grant extensive control over the Docker host.

7. **Manage Secrets Securely:** Never hardcode passwords, tokens, or API keys inside Dockerfiles or source repositories.

8. **Limit Resources:** Configure CPU and memory limits to reduce resource exhaustion risks.

9. **Keep Docker Updated:** Regularly update Docker Engine and container images.

10. **Monitor Runtime Behavior:** Collect logs and monitor containers for abnormal activities.

---

## 11. Practical Learning Exercises

The following exercises help transform theoretical knowledge into practical skills.

### Exercise 1: Run Your First Container

```bash
docker pull nginx

docker run -d \
  --name my-web-server \
  -p 8080:80 \
  nginx
```

Open:

```text
http://localhost:8080
```

Verify:

```bash
docker ps
docker logs my-web-server
docker inspect my-web-server
```

### Exercise 2: Explore Container Isolation

```bash
docker exec -it my-web-server sh

hostname

ps

exit
```

Investigate how the container's process environment differs from the host.

### Exercise 3: Inspect Docker Networks

```bash
docker network ls

docker network inspect bridge
```

Create a custom network:

```bash
docker network create test_network

docker network inspect test_network
```

### Exercise 4: Manage Persistent Storage

```bash
docker volume create test_data

docker volume ls

docker volume inspect test_data
```

Explore how volumes preserve data independently of container lifecycle.

### Exercise 5: Scan an Image

Install Trivy according to its official documentation, then run:

```bash
trivy image nginx:alpine
```

Review:

- Vulnerability ID.
- Severity.
- Affected package.
- Installed version.
- Fixed version, when available.

### Exercise 6: Apply Basic Container Hardening

Run an Nginx container with a read-only filesystem:

```bash
docker run -d \
  --name secure-nginx \
  --read-only \
  --tmpfs /var/cache/nginx \
  --tmpfs /var/run \
  nginx:alpine
```

Observe whether the application starts correctly and identify which filesystem paths require write access.

---

## 12. Common Docker Misconceptions

| Misconception | Reality |
|---|---|
| Containers are Virtual Machines. | Containers use OS-level isolation. |
| Deleting a container always deletes its data. | External volumes can preserve data. |
| Docker automatically makes applications secure. | Security requires proper configuration. |
| An image is the same as a container. | An image is a template; a container is an instance. |
| Containers always run as root. | Containers can run as non-root users. |
| `EXPOSE` publishes a port. | `EXPOSE` documents a port; `-p` publishes it. |
| Docker containers are completely isolated. | Isolation depends on kernel and runtime security controls. |
| `latest` always means the newest secure version. | Tags are mutable and do not guarantee security. |

---

## 13. Official Documentation and References

Always prefer official documentation when learning Docker or troubleshooting production environments.

| Resource | Link |
|---|---|
| Docker Documentation | https://docs.docker.com/ |
| Docker Engine | https://docs.docker.com/engine/ |
| Docker Architecture | https://docs.docker.com/get-started/docker-overview/ |
| Docker Security | https://docs.docker.com/engine/security/ |
| Docker Networking | https://docs.docker.com/engine/network/ |
| Docker Storage | https://docs.docker.com/engine/storage/ |
| Docker Compose | https://docs.docker.com/compose/ |
| Dockerfile Reference | https://docs.docker.com/reference/dockerfile/ |
| Trivy Documentation | https://trivy.dev/ |
| OCI Specifications | https://opencontainers.org/ |
| Linux Namespaces | https://man7.org/linux/man-pages/man7/namespaces.7.html |
| Linux Cgroups | https://docs.kernel.org/admin-guide/cgroup-v2.html |

---

## 14. Key Takeaways

Docker is more than a tool for running applications. It is an important component of modern infrastructure, cloud computing, DevOps, and cybersecurity.

The most important concepts to understand are:

- Docker Architecture and Engine.
- Images and Containers.
- Container Lifecycle.
- Dockerfile and Image Layers.
- Networking and Volumes.
- Linux Namespaces and Cgroups.
- Container Isolation.
- Image Security and Vulnerability Scanning.
- Container Runtime Security.
- Docker Integration with CI/CD.

**Final Recommendation:**

Do not memorize Docker commands without understanding what happens behind them.

Focus on understanding how containers interact with the host operating system, how resources are isolated, how network communication works, and how security controls reduce the attack surface.

These fundamentals provide the foundation for advanced topics such as Docker Security, Kubernetes, Container Orchestration, and Cloud-Native Security.
