# Docker Security

## 1. Introduction to Docker Security

### What is Docker Security?

Docker Security refers to the practices, configurations, technologies, and controls used to protect Docker environments, containerized applications, images, and the underlying host operating system.

Although Docker provides isolation between containers and the host, containers are not automatically secure.

Misconfigured containers, vulnerable images, excessive privileges, exposed Docker APIs, and insecure secrets management can introduce security risks.

### Why is Docker Security Important?

Organizations use Docker to deploy:

- Web applications.
- Databases.
- Microservices.
- APIs.
- Monitoring platforms.
- Security tools.
- CI/CD infrastructure.

If a container is compromised, attackers may attempt to access sensitive data, abuse container privileges, interact with other services, or target the underlying host.

Therefore, Docker security must cover the entire container lifecycle.

### Main Security Objectives

| Objective | Description |
|---|---|
| Confidentiality | Protect sensitive information stored or processed by containers. |
| Integrity | Prevent unauthorized modification of images, applications, and configurations. |
| Availability | Protect containerized services against disruption and resource exhaustion. |
| Isolation | Limit interactions between containers and the host. |
| Least Privilege | Grant only the permissions required by each application. |
| Visibility | Monitor container activity and detect suspicious behavior. |

---

## 2. Docker Security Architecture

Docker security is based on several layers.

### 2.1 Host Security

The host operating system is the foundation of container security.

Important controls include:

- Operating system updates.
- Kernel security patches.
- Firewall configuration.
- User and permission management.
- SSH hardening.
- Access control.
- Security monitoring.

A compromised host can affect multiple containers running on that system.

### 2.2 Docker Daemon Security

The Docker Daemon (`dockerd`) manages containers, images, networks, and volumes.

Access to the Docker Daemon is highly privileged.

For example, a user who can control the Docker socket may be able to create containers with extensive access to host resources.

Important security measures:

- Restrict access to the Docker socket.
- Avoid exposing the Docker API over an unsecured network.
- Use authenticated and encrypted remote access when necessary.
- Monitor Docker administrative operations.
- Apply least privilege to Docker administrators.

### 2.3 Image Security

Docker Images contain application code, dependencies, libraries, and operating system packages.

Potential issues include:

- Outdated packages.
- Known vulnerabilities.
- Malicious or untrusted images.
- Embedded credentials.
- Unnecessary software.
- Insecure configurations.

Security measures:

- Use trusted base images.
- Scan images before deployment.
- Keep dependencies updated.
- Use minimal images.
- Verify image provenance.
- Use image signing and verification where supported.

### 2.4 Container Runtime Security

Runtime security focuses on containers while they are executing.

Important controls include:

- Non-root execution.
- Linux capabilities restrictions.
- Seccomp profiles.
- AppArmor or SELinux.
- Read-only filesystems.
- Resource limits.
- Network isolation.
- Runtime monitoring.

### Security Layers Overview

```text
             Docker Security
                    |
       +------------+------------+
       |            |            |
       v            v            v
   Host OS      Docker Engine   Images
   Security       Security     Security
       |            |            |
       +------------+------------+
                    |
                    v
             Container Runtime
                    |
       +------------+------------+
       |            |            |
       v            v            v
   Isolation     Permissions   Monitoring
                    |
                    v
              Secure Deployment
```

---

## 3. Principle of Least Privilege

### What is Least Privilege?

The Principle of Least Privilege (PoLP) means that every user, process, and application should receive only the permissions necessary to perform its intended tasks.

In Docker, this means avoiding unnecessary privileges for containers.

### 3.1 Root vs Non-root Containers

By default, some container images run their processes as root inside the container.

This can increase the impact of a compromise.

Running an application as a non-root user reduces unnecessary privileges.

In a Dockerfile:

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY --chown=10001:10001 . /app

USER 10001:10001

CMD ["python", "app.py"]
```

The `USER` instruction specifies the user used to execute subsequent commands and the container's default process.

### 3.2 Verify the Container User

```bash
docker exec -it my-container id
```

This displays the user and group identifiers of the process launched by the command.

### 3.3 Security Benefits

- Reduces unnecessary administrative privileges.
- Limits the impact of application compromise.
- Supports better permission management.
- Reduces exposure to certain privilege-related risks.

**Important:** Running as non-root is an important security measure, but it does not independently guarantee container isolation.

---

## 4. Linux Capabilities

### What are Linux Capabilities?

Traditionally, the Linux root user has extensive administrative privileges.

Linux Capabilities divide these privileges into smaller units that can be granted independently.

Docker uses capabilities to control which privileged operations a container process can perform.

### Examples of Capabilities

| Capability | Purpose |
|---|---|
| CAP_NET_ADMIN | Allows network administration operations. |
| CAP_NET_RAW | Allows certain raw and packet socket operations. |
| CAP_SYS_ADMIN | Provides a broad set of administrative operations. |
| CAP_CHOWN | Allows changing file ownership. |
| CAP_SETUID | Allows changing process user IDs. |
| CAP_SETGID | Allows changing process group IDs. |
| CAP_DAC_OVERRIDE | Bypasses certain file permission checks. |
| CAP_SYS_PTRACE | Allows certain process tracing operations. |

### 4.1 Drop Unnecessary Capabilities

Docker supports removing capabilities using `--cap-drop`.

Example:

```bash
docker run -d \
  --name secure-web \
  --cap-drop ALL \
  nginx:alpine
```

This removes all Linux capabilities from the container.

Some applications require specific capabilities, so test the configuration before deployment.

### 4.2 Add Only Required Capabilities

Example:

```bash
docker run -d \
  --name monitoring-app \
  --cap-drop ALL \
  --cap-add NET_RAW \
  nginx:alpine
```

This example demonstrates capability configuration syntax. Nginx does not normally require `NET_RAW`; do not add capabilities without an actual application requirement.

### 4.3 Inspect Container Capabilities

```bash
docker inspect secure-web
```

Review the container's `HostConfig.CapDrop` and `HostConfig.CapAdd` settings.

**Security Recommendation:** Start with minimal privileges and add only the specific capabilities required by the application.

---

## 5. Privileged Containers

### What is a Privileged Container?

A privileged container is launched using:

```bash
docker run --privileged image_name
```

This significantly expands the container's access to host resources and devices and grants extensive capabilities.

It weakens important isolation boundaries.

### Why is It Dangerous?

A privileged container may have access to resources that ordinary containers cannot access.

If the application is compromised, excessive privileges can increase the potential impact on the host.

### Security Best Practices

- Avoid `--privileged` in normal application deployments.
- Use specific capabilities instead.
- Restrict device access.
- Review container security configurations.
- Use dedicated environments for workloads that genuinely require additional privileges.

**Important:** Never assume that a container is secure simply because it runs inside Docker.

---

## 6. Read-only Filesystems

### What is a Read-only Filesystem?

A read-only container filesystem prevents processes from modifying the container's writable filesystem layer.

This reduces the possibility of unauthorized file modifications during runtime.

### Example

```bash
docker run -d \
  --name readonly-nginx \
  --read-only \
  --tmpfs /var/cache/nginx \
  --tmpfs /var/run \
  nginx:alpine
```

Explanation:

- `--read-only`: Makes the container root filesystem read-only.
- `--tmpfs`: Provides temporary writable storage for specified paths.

The required writable paths depend on the application.

### Benefits

- Reduces persistent modification opportunities.
- Limits unauthorized file creation.
- Helps enforce application immutability.
- Reduces some post-compromise persistence opportunities.

---

## 7. Seccomp Security

### What is Seccomp?

Seccomp (Secure Computing Mode) is a Linux kernel security mechanism that restricts the system calls available to a process.

System calls allow applications to interact with the operating system kernel.

Examples include operations related to:

- Process creation.
- File access.
- Network communication.
- Memory management.
- System administration.

### Docker and Seccomp

Docker supports Seccomp profiles to restrict system calls available to containers.

Docker Engine provides a default Seccomp profile that blocks certain system calls.

Example:

```bash
docker run -d \
  --name seccomp-container \
  nginx:alpine
```

Docker applies its default Seccomp profile unless the configuration is changed.

### Custom Seccomp Profiles

Administrators can create custom JSON profiles to restrict system calls according to application requirements.

Example configuration structure:

```json
{
  "defaultAction": "SCMP_ACT_ERRNO",
  "architectures": [
    "SCMP_ARCH_X86_64"
  ],
  "syscalls": [
    {
      "names": [
        "read",
        "write",
        "exit",
        "exit_group"
      ],
      "action": "SCMP_ACT_ALLOW"
    }
  ]
}
```

This is an illustrative, highly restrictive profile, not a production-ready profile for general applications.

### Security Benefits

- Reduces available kernel attack surface.
- Restricts unnecessary system calls.
- Adds another layer of isolation.
- Supports application-specific security policies.

Official documentation:

https://docs.docker.com/engine/security/seccomp/

---

## 8. AppArmor and SELinux

### 8.1 AppArmor

AppArmor is a Linux Mandatory Access Control (MAC) security framework.

It uses security profiles to restrict what applications can access.

It can control:

- File access.
- Network operations.
- Executable permissions.
- Certain system capabilities.

Docker supports AppArmor profiles on compatible Linux systems.

Example:

```bash
docker run -d \
  --security-opt apparmor=docker-default \
  nginx:alpine
```

This explicitly requests the Docker default AppArmor profile where supported.

### 8.2 SELinux

SELinux (Security-Enhanced Linux) is another Mandatory Access Control framework.

It applies security policies to processes and resources through labels and rules.

Docker supports SELinux-related security configurations on compatible systems.

Example:

```bash
docker info
```

Review the security options reported by Docker.

### AppArmor vs SELinux

| Feature | AppArmor | SELinux |
|---|---|---|
| Security Model | Path-based profiles | Label-based policies |
| Policy Structure | Profiles | Policies and labels |
| Main Purpose | Restrict application behavior | Enforce mandatory access control |
| Linux Support | Supported distributions | Supported distributions |

Both frameworks can strengthen container isolation.

---

## 9. Docker Socket Security

### What is Docker Socket?

On many Linux installations, Docker exposes its local API through:

```text
/var/run/docker.sock
```

This Unix socket allows authorized clients to communicate with the Docker Daemon.

### Why is it Sensitive?

Access to the Docker socket can provide extensive control over the Docker host.

An authorized client may be able to:

- Create containers.
- Stop containers.
- Remove containers.
- Manage images.
- Create volumes.
- Configure container resources.

Depending on the configuration, this access can effectively provide administrative control over the host.

### Security Recommendations

1. Restrict access to the Docker socket.
2. Avoid mounting it into ordinary application containers.
3. Do not expose the Docker API through unauthenticated TCP.
4. Audit users and services with Docker administrative access.
5. Use secure authentication and TLS for remote Docker administration.

### Verify Socket Permissions

```bash
ls -l /var/run/docker.sock
```

### Important Warning

Do not treat Docker socket access as an ordinary application permission.

It is a highly privileged administrative interface.

---

## 10. Docker Secrets Management

### What are Secrets?

Secrets are sensitive values used by applications and services.

Examples:

- Database passwords.
- API keys.
- Authentication tokens.
- Private certificates.
- Encryption keys.

### Common Mistake: Hardcoding Credentials

Insecure example:

```dockerfile
ENV DB_PASSWORD="my-secret-password"
```

This can expose credentials through image configuration and related metadata.

Another dangerous practice is committing `.env` files containing real credentials to a public GitHub repository.

### Better Practices

- Use Docker Secrets where supported.
- Use an external secrets manager when appropriate.
- Keep sensitive environment files outside version control.
- Add secret files to `.gitignore`.
- Rotate credentials regularly.
- Never print secrets in application logs.

### Docker Compose Secrets Example

```yaml
services:
  database:
    image: postgres:17
    environment:
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
    secrets:
      - db_password

secrets:
  db_password:
    file: ./secrets/db_password.txt
```

This example uses a file-backed Compose secret.

**Important:** File-backed Compose secrets are not equivalent to the encrypted and centrally managed secrets functionality of Docker Swarm. Protect the source file and its permissions.

---

## 11. Docker Image Security

### Why are Docker Images a Security Concern?

An image may contain vulnerable software even when the application code itself is secure.

Potential problems include:

- Outdated operating system packages.
- Vulnerable libraries.
- Malicious dependencies.
- Embedded credentials.
- Untrusted base images.
- Unnecessary packages.
- Misconfigured software.

### 11.1 Use Trusted Base Images

Prefer images from trusted publishers and official repositories.

Examples:

- Official Docker images.
- Verified publisher images.
- Organization-controlled base images.

Always verify image origin and maintenance status.

### 11.2 Use Minimal Images

Minimal images reduce the number of unnecessary components.

Benefits:

- Smaller attack surface.
- Fewer packages to maintain.
- Reduced image size.
- Potentially faster deployments.

However, minimal images must still include the dependencies required by the application.

### 11.3 Avoid Mutable Tags in Production

Example:

```dockerfile
FROM nginx:latest
```

A mutable tag may point to different image contents over time.

Prefer controlled versioning and immutable image references where appropriate.

### 11.4 Multi-stage Builds

Multi-stage builds separate build dependencies from the final runtime image.

Example:

```dockerfile
FROM golang:1.24 AS builder

WORKDIR /app

COPY . .

RUN go build -o application .

FROM debian:bookworm-slim

WORKDIR /app

COPY --from=builder /app/application .

USER 10001

CMD ["./application"]
```

This avoids including the entire Go build environment in the final runtime image.

### 11.5 Scan Docker Images with Trivy

Trivy is an open-source security scanner that can identify vulnerabilities in container images and other software artifacts.

Example:

```bash
trivy image nginx:alpine
```

Scan with a specific severity filter:

```bash
trivy image \
  --severity HIGH,CRITICAL \
  nginx:alpine
```

Scan for vulnerabilities and configuration issues:

```bash
trivy image --scanners vuln,misconfig nginx:alpine
```

### Important Scan Results

| Field | Meaning |
|---|---|
| Vulnerability ID | Identifier of a known vulnerability. |
| Severity | Criticality classification. |
| Package | Affected software package. |
| Installed Version | Currently installed version. |
| Fixed Version | Version containing an available fix. |
| CVE | Common Vulnerabilities and Exposures identifier. |

A vulnerability scanner does not guarantee that an image is completely secure.

Scan results must be reviewed and prioritized according to actual risk.

---

## 12. Docker Network Security

Container networking can introduce security risks when services are unnecessarily exposed or insufficiently isolated.

### 12.1 Network Isolation

Containers should communicate only with services they need.

For example:

- Frontend communicates with Backend.
- Backend communicates with Database.
- Database does not need direct public exposure.

### 12.2 Custom Bridge Networks

Example:

```bash
docker network create application_network
```

Attach containers to the network:

```bash
docker network connect application_network frontend
docker network connect application_network backend
docker network connect application_network database
```

Custom bridge networks provide container-to-container communication and network separation from unrelated containers.

### 12.3 Avoid Unnecessary Port Exposure

Example:

```bash
docker run -d \
  --name web \
  -p 127.0.0.1:8080:80 \
  nginx:alpine
```

Binding to `127.0.0.1` makes the published port accessible through the host's loopback interface rather than all host interfaces.

Compare:

```bash
-p 8080:80
```

with:

```bash
-p 127.0.0.1:8080:80
```

The first generally publishes the port on all host interfaces; the second restricts it to loopback.

### Security Recommendations

- Avoid exposing database ports publicly.
- Use custom networks.
- Restrict published ports.
- Apply host firewall rules.
- Monitor network traffic.
- Separate sensitive services.

---

## 13. Resource Limits and Availability

Containers can consume host resources.

Without appropriate resource controls, a faulty or compromised application may affect the availability of other services.

### 13.1 Memory Limits

```bash
docker run -d \
  --name limited-memory \
  --memory="512m" \
  nginx:alpine
```

### 13.2 CPU Limits

```bash
docker run -d \
  --name limited-cpu \
  --cpus="1.0" \
  nginx:alpine
```

### 13.3 Process Limits

```bash
docker run -d \
  --name limited-processes \
  --pids-limit=100 \
  nginx:alpine
```

### Why are Resource Limits Important?

They help reduce the impact of:

- Memory exhaustion.
- Excessive CPU consumption.
- Unexpected process creation.
- Resource contention.
- Denial-of-service conditions caused by resource abuse.

Resource limits should be based on application requirements and monitoring data.

---

## 14. Docker Security Monitoring

Container security requires continuous visibility into runtime behavior.

### 14.1 Docker Logs

View container logs:

```bash
docker logs my-container
```

Follow logs in real time:

```bash
docker logs -f my-container
```

Display timestamps:

```bash
docker logs -t my-container
```

### 14.2 Container Resource Monitoring

```bash
docker stats
```

This displays information such as:

- CPU usage.
- Memory usage.
- Network I/O.
- Block I/O.
- Process count.

### 14.3 Container Inspection

```bash
docker inspect my-container
```

Inspect information such as:

- Container configuration.
- Network settings.
- Mounts.
- Runtime state.
- Security-related HostConfig options.

### 14.4 Security Monitoring Tools

| Tool | Purpose |
|---|---|
| Docker Logs | Collect container logs. |
| Prometheus | Collect and monitor metrics. |
| Grafana | Visualize monitoring data. |
| Trivy | Scan images and configurations. |
| Falco | Detect suspicious runtime behavior. |
| Wazuh | Security monitoring and event analysis. |
| Sysdig | Container visibility and security monitoring. |

### Runtime Security vs Image Scanning

| Image Scanning | Runtime Security |
|---|---|
| Examines images before deployment. | Monitors running containers. |
| Identifies known vulnerabilities. | Detects suspicious behavior. |
| Evaluates packages and configurations. | Evaluates runtime activities. |
| Example: Trivy | Example: Falco |

Both approaches are necessary for a more complete container security strategy.

---

## 15. Docker Security in CI/CD Pipelines

Security should be integrated throughout the software delivery lifecycle.

### Recommended Security Pipeline

```text
       Developer
           |
           v
      Git Repository
           |
           v
        Jenkins
           |
           v
      Build Application
           |
           v
      Build Docker Image
           |
           v
     Image Vulnerability Scan
           |
           v
      Security Validation
           |
      +----+----+
      |         |
      v         v
    Failed    Passed
      |         |
      v         v
   Reject    Image Registry
                |
                v
          Secure Deployment
                |
                v
         Runtime Monitoring
```

### Recommended Controls

1. Scan application dependencies.
2. Validate Dockerfile configurations.
3. Scan container images.
4. Use trusted base images.
5. Protect registry credentials.
6. Sign and verify images where supported.
7. Deploy only approved images.
8. Monitor deployed containers.

### Example: Trivy in a Jenkins Pipeline

```groovy
pipeline {
    agent any

    stages {
        stage('Build Image') {
            steps {
                sh 'docker build -t myapp:${BUILD_NUMBER} .'
            }
        }

        stage('Security Scan') {
            steps {
                sh '''
                    trivy image \
                    --exit-code 1 \
                    --severity HIGH,CRITICAL \
                    myapp:${BUILD_NUMBER}
                '''
            }
        }
    }
}
```

This example fails the pipeline when Trivy identifies vulnerabilities matching the configured severity filter.

In production, the organization should also define exception handling, vulnerability policies, and image provenance requirements.

---

## 16. Docker Security Auditing

Security auditing helps identify insecure configurations and potential weaknesses.

### 16.1 Docker Bench for Security

Docker Bench for Security is an automated script that checks Docker deployments against security recommendations based on the CIS Docker Benchmark.

Official repository:

https://github.com/docker/docker-bench-security

It examines several areas:

- Host configuration.
- Docker Daemon configuration.
- Docker Daemon files.
- Container configuration.
- Docker security operations.
- Image security.

### 16.2 Basic Docker Security Checks

Inspect Docker information:

```bash
docker info
```

List running containers:

```bash
docker ps
```

Inspect container configuration:

```bash
docker inspect my-container
```

Review image inventory:

```bash
docker images
```

Check resource usage:

```bash
docker stats
```

Check Docker socket permissions:

```bash
ls -l /var/run/docker.sock
```

These checks provide visibility, but they do not replace a complete security audit.

---

## 17. Common Docker Security Misconfigurations

| Misconfiguration | Potential Risk | Recommended Control |
|---|---|---|
| Running as root unnecessarily | Increased impact of compromise | Use non-root users |
| Using `--privileged` | Weakened isolation | Avoid privileged mode |
| Mounting Docker socket | Excessive host control | Restrict socket access |
| Exposing Docker API without authentication | Unauthorized administration | Secure API access |
| Using outdated images | Known vulnerabilities | Update and scan images |
| Hardcoding credentials | Secret exposure | Use secrets management |
| Publishing database ports publicly | Unauthorized access | Restrict network exposure |
| Missing resource limits | Resource exhaustion | Configure CPU and memory limits |
| Excessive Linux capabilities | Expanded privileges | Drop unnecessary capabilities |
| No runtime monitoring | Delayed detection | Implement runtime monitoring |
| Using mutable image tags | Uncontrolled image changes | Use immutable digests |
| Running with writable filesystems unnecessarily | Increased modification opportunities | Use read-only filesystems |

---

## 18. Practical Security Exercises

These exercises are designed for a controlled local Docker lab.

### Exercise 1: Identify Container Privileges

Run:

```bash
docker run -d --name security-test nginx:alpine
```

Inspect:

```bash
docker inspect security-test
```

Investigate:

- User configuration.
- Capabilities.
- Security options.
- Network mode.
- Mounts.

Goal: Understand the security configuration of a container.

### Exercise 2: Run a Non-root Container

Create a Dockerfile:

```dockerfile
FROM python:3.12-slim

WORKDIR /app

RUN useradd --uid 10001 appuser

COPY --chown=appuser:appuser app.py .

USER appuser

CMD ["python", "app.py"]
```

Build and run:

```bash
docker build -t nonroot-app .
docker run --rm nonroot-app
```

Verify the execution identity.

Goal: Understand non-root execution.

### Exercise 3: Scan a Container Image

```bash
trivy image nginx:alpine
```

Investigate:

- Critical vulnerabilities.
- High vulnerabilities.
- Affected packages.
- Available fixes.

Goal: Understand image vulnerability management.

### Exercise 4: Apply Resource Restrictions

```bash
docker run -d \
  --name resource-test \
  --memory=256m \
  --cpus=0.5 \
  --pids-limit=100 \
  nginx:alpine
```

Verify:

```bash
docker inspect resource-test
docker stats resource-test
```

Goal: Understand resource control.

### Exercise 5: Configure a Read-only Container

```bash
docker run -d \
  --name readonly-test \
  --read-only \
  --tmpfs /var/cache/nginx \
  --tmpfs /var/run \
  nginx:alpine
```

Verify whether the application starts successfully.

Goal: Understand filesystem restrictions and application requirements.

### Exercise 6: Review Docker Security Configuration

Inspect:

```bash
docker info
docker inspect readonly-test
ls -l /var/run/docker.sock
```

Document your findings.

Goal: Develop basic Docker security auditing skills.

---

## 19. Docker Security Checklist

Use this checklist when reviewing a containerized application.

### Host Security

- [ ] Host operating system is updated.
- [ ] Docker Engine is maintained.
- [ ] Docker administrative access is restricted.
- [ ] Docker socket permissions are reviewed.
- [ ] Host firewall rules are configured.

### Image Security

- [ ] Images come from trusted sources.
- [ ] Images are scanned for vulnerabilities.
- [ ] Unnecessary packages are removed.
- [ ] Image versions are controlled.
- [ ] Secrets are not embedded in images.
- [ ] Image provenance and signatures are verified where supported.

### Container Security

- [ ] Containers run as non-root where possible.
- [ ] Unnecessary capabilities are dropped.
- [ ] Privileged mode is avoided.
- [ ] Read-only filesystems are considered.
- [ ] Seccomp is enabled.
- [ ] AppArmor or SELinux is used where supported.
- [ ] CPU and memory limits are configured.

### Network Security

- [ ] Only required ports are published.
- [ ] Database services are not unnecessarily exposed.
- [ ] Custom networks are used where appropriate.
- [ ] Network access is restricted.
- [ ] Host firewall rules are reviewed.

### Monitoring and Operations

- [ ] Container logs are collected.
- [ ] Runtime behavior is monitored.
- [ ] Security scans are integrated into CI/CD.
- [ ] Vulnerabilities are reviewed and remediated.
- [ ] Backups and recovery procedures are tested.

---

## 20. Official Documentation and Security References

| Resource | Link |
|---|---|
| Docker Security Documentation | https://docs.docker.com/engine/security/ |
| Docker Security Best Practices | https://docs.docker.com/engine/security/ |
| Docker Bench for Security | https://github.com/docker/docker-bench-security |
| Trivy Documentation | https://trivy.dev/ |
| Falco Documentation | https://falco.org/docs/ |
| CIS Docker Benchmark | https://www.cisecurity.org/benchmark/docker |
| OWASP Docker Security | https://cheatsheetseries.owasp.org/ |
| Linux Capabilities | https://man7.org/linux/man-pages/man7/capabilities.7.html |
| Linux Seccomp | https://docs.docker.com/engine/security/seccomp/ |
| AppArmor Documentation | https://apparmor.net/ |
| SELinux Documentation | https://docs.redhat.com/ |

---

## 21. Key Takeaways

Docker Security is not a single configuration or tool. It is a collection of security controls applied across the host, Docker Engine, images, containers, networks, and deployment pipeline.

The most important concepts to master are:

1. Principle of Least Privilege.
2. Root vs Non-root Containers.
3. Linux Capabilities.
4. Privileged Container Risks.
5. Read-only Filesystems.
6. Seccomp.
7. AppArmor and SELinux.
8. Docker Socket Security.
9. Secrets Management.
10. Image Vulnerability Scanning.
11. Network Isolation.
12. Resource Restrictions.
13. Runtime Security Monitoring.
14. CI/CD Security Integration.
15. Docker Security Auditing.

**Final Recommendation:**

A security engineer should understand not only how to deploy containers, but also how to evaluate their security configurations, identify misconfigurations, reduce privileges, analyze vulnerabilities, and monitor runtime behavior.

Docker Security is an essential foundation for advanced topics such as Kubernetes Security, Cloud-Native Security, Container Runtime Protection, and DevSecOps.
