# Docker: Comprehensive Study Notes + Interview Q&A

> **Purpose:** A self-contained Docker and containerization handbook for study, hands-on practice, and backend interviews. It expands the uploaded course outline and the original notes into one reference, with practical Windows/Linux setup, Docker CLI, Dockerfiles, networking, storage, Compose, registries, monitoring/logging, Kubernetes fundamentals, Spring Boot examples, projects, troubleshooting, and interview Q&A.
>
> **How to use this document:** Read sections 1–3 first, then jump to section 11 to install and verify Docker before running commands. Return to sections 4–10, study sections 12–17, complete both projects, and finish with the interview Q&A and revision sheets. You should not need a second set of notes; add personal observations only when a lab behaves differently on your machine.
>
> **Scope:** This is a complete Docker-course reference plus an introductory Kubernetes bridge. It is not a full Kubernetes administrator, Linux networking, or production platform engineering manual.

## Course-outline coverage map

| Course module | Where it is covered |
|---|---|
| Introduction to Docker | Section 1 |
| Docker architecture | Section 2 |
| Installing Docker | Sections 4.1 and 11 |
| Docker images | Sections 2–5 and 14 |
| Docker containers | Sections 3–4 and 8 |
| Docker networking | Sections 7 and 12 |
| Docker volumes and storage | Section 6 and Projects 1–2 |
| Docker Compose | Sections 9 and 13; Projects 1–2 |
| Docker registry | Sections 2.5–2.6 and 14 |
| Multi-stage Docker builds | Sections 5.9 and 9.3; Project 1 |
| Monitoring and logging | Section 15 |
| Kubernetes introduction | Section 16 |
| Three-tier application with Compose | Project 1 in Section 17 |
| Nginx + MySQL web application | Project 2 in Section 17 |

## Source scope and accuracy note

The uploaded PDF covers Docker basics and advantages/disadvantages (pp. 2–3), architecture and components (pp. 3–4), images and containers (pp. 4–5), CLI commands and manual image creation (pp. 5–8), Dockerfile instructions (pp. 9–11), volumes (pp. 12–15), and `docker attach`/`docker exec` plus port exposure (p. 16).

The PDF is a useful introductory outline, but a few statements are simplified or outdated. These notes preserve its topic coverage while explicitly correcting those points. In particular:

- A stopped container is still a container. It does not turn back into an image.
- `EXPOSE` documents a container port; it does not publish that port to the host.
- `CMD` and `ENTRYPOINT` do not have a simple “ENTRYPOINT has higher priority” relationship. They work together.
- `VOLUME` in a Dockerfile declares a mount point. It is not the same as explicitly creating a named volume with `docker volume create`.
- Containers are not universally cross-platform. Kernel and CPU architecture compatibility still matter.
- Docker does not automatically back up data. Persistent storage and backup/restore are separate design responsibilities.

---

# 1. What problem does Docker solve?

## 1.1 The “works on my machine” problem

Imagine a Spring Boot application that runs on a developer’s laptop but fails in the QA environment. The application code may be identical, but the environments are not:

- Developer has Java 21; QA has Java 17.
- Developer uses PostgreSQL 16; QA uses PostgreSQL 14.
- One machine has a required native library; the other does not.
- Environment variables, file paths, locale settings, and dependency versions differ.
- A local service is running on a port that is already occupied in another environment.

The failure is often not in the business logic. It is in the environment around the application.

**Docker addresses this by packaging an application and its required user-space dependencies into an image, then running that image as an isolated container.** The host still provides the kernel, CPU, memory, network and storage resources.

A useful way to think about it:

- **Source code** is what the team writes.
- **Dockerfile** is the recipe for packaging it.
- **Image** is the built, versioned package.
- **Container** is an instance created from that image.
- **Registry** is where images are stored and distributed.

The same image can be tested in CI, promoted to staging, and deployed to production. Environment-specific configuration is injected at runtime rather than baked into separate images for every environment.

## 1.2 What is Docker?

Docker is a platform and toolchain for building, distributing, and running containerized applications. It uses OS-level isolation rather than booting a complete guest operating system for every application.

Docker is commonly used for:

1. Consistent local development environments.
2. Packaging applications and dependencies.
3. Running databases, caches, queues, and supporting services locally.
4. CI/CD pipelines, where the same image is tested and promoted.
5. Deploying and scaling application workloads on servers or cloud platforms.

Docker was first released in 2013. The Docker ecosystem is primarily implemented in Go. Those historical facts are not as useful in an interview as understanding the runtime model.

## 1.3 Docker container vs Virtual Machine

| Area | Docker container | Virtual machine |
|---|---|---|
| Isolation model | OS-level process isolation | Hardware virtualization |
| Kernel | Shares the host kernel (for Linux containers) | Runs its own guest OS kernel |
| Startup | Usually starts quickly | Usually takes longer because a guest OS boots |
| Footprint | Usually smaller | Usually larger |
| What is packaged | Application, dependencies, user-space filesystem and configuration | Full guest OS plus application and dependencies |
| Best fit | Application packaging, microservices, repeatable environments | Strong OS boundary, different guest OS/kernel requirements, legacy workloads |

**Important nuance:** Containers are isolated, but they are not tiny VMs. A Linux container does not bring its own Linux kernel. On macOS and Windows, Docker Desktop provides a Linux environment (typically through a managed VM) to run Linux containers.

**Cross-platform correction:** A Linux container image cannot simply run natively on a Windows kernel, and a Windows container cannot simply run on a Linux kernel. CPU architecture matters too (`amd64` vs `arm64`). Multi-platform images can publish multiple platform variants, allowing Docker to select a compatible one. Compatibility is not magic; it has boundaries.

## 1.4 Advantages

- **Consistent environments:** A tested image can be run in development, CI, staging, and production.
- **Fast and repeatable delivery:** Build once, store in a registry, and deploy the same artifact.
- **Efficient resource usage:** Containers share the host kernel instead of each booting a full guest OS.
- **Portability:** Images can run across compatible hosts and cloud environments.
- **Isolation:** Processes, filesystems, network namespaces and resource controls help separate workloads.
- **Reproducible setup:** A Compose file can describe an application and its dependencies.
- **Scaling:** Multiple instances can be started from the same image, subject to available resources and application design.

## 1.5 Limitations and trade-offs

- Containers share the host kernel, so they do not provide the same isolation boundary as a full VM in every threat model.
- Persistent data must be designed separately. Deleting a container can delete its writable-layer data.
- A large number of containers need orchestration, monitoring, networking, security and lifecycle management.
- Images must be rebuilt and patched as base images and dependencies receive security updates.
- A containerized GUI application is possible, but Docker is usually chosen for services and workloads rather than desktop GUI applications.
- Containers still consume CPU, memory, disk and network resources. “Lightweight” does not mean “free.”

**Interview takeaway:** Docker solves packaging and environment consistency. It does not automatically solve application architecture, database backup, high availability, monitoring, or production orchestration.

---

# 2. Docker architecture and components

```mermaid
flowchart LR
    CLI[Docker CLI / Client] -->|Docker API| D[dockerd daemon]
    D --> CT[containerd]
    CT --> OCI[OCI runtime such as runc]
    OCI --> C[Container process]
    D <--> REG[Registry]
    D --> IMG[Images]
    D --> NET[Networks]
    D --> VOL[Volumes]
```

## 2.1 Client-server architecture

Docker Engine follows a client-server model:

1. The **Docker client** (`docker`) accepts commands such as `docker build`, `docker pull`, and `docker run`.
2. The client sends requests through the Docker API.
3. The **Docker daemon** (`dockerd`) performs the work: building images, creating containers, managing networks and volumes, and interacting with registries.
4. Docker objects are managed on a **Docker host**.
5. A **registry** stores images so machines and deployment systems can pull them.

The client and daemon can run on the same machine or communicate with a remote daemon. Docker Compose is another client-side tool that uses the Docker Engine API to manage multi-container applications.

### Architecture diagram explained

- **Client:** The command interface used by a developer or automation pipeline.
- **Daemon:** The service that manages Docker objects.
- **Host:** The machine or VM providing the runtime environment.
- **Registry:** A remote image store, public or private.
- **Images:** Read-only templates used to create containers.
- **Containers:** Runtime instances created from images.
- **Volumes and networks:** Supporting objects used for persistent storage and communication.

Modern Docker Engine implementations also use lower-level runtime components such as `containerd` and an OCI runtime such as `runc` to create and run containers. For an introductory interview, understand the client → daemon → container flow first.

## 2.2 Docker daemon (`dockerd`)

The Docker daemon runs on the Docker host and manages Docker Engine resources, including:

- Images
- Containers
- Networks
- Volumes
- Build operations

The daemon listens for API requests. It can also communicate with other daemons in supported service-management setups.

**Production concern:** Access to the Docker daemon is powerful. A user who can control a rootful Docker daemon may be able to mount and modify host filesystems. Do not expose an unauthenticated Docker API or give untrusted users unrestricted access to the Docker socket.

## 2.3 Docker client

The client is the CLI most developers use. Examples:

```bash
docker build -t claims-api:1.0 .
docker pull postgres:16
docker run --name claims-api claims-api:1.0
docker ps
```

The CLI sends these requests to the daemon. The CLI itself is not the component that directly creates Linux namespaces or starts the application process.

## 2.4 Docker host

The Docker host is the machine or VM where the Docker Engine runtime manages containers. It provides CPU, memory, networking, storage and the kernel.

On a Linux server, Docker Engine can run directly on the Linux host. With Docker Desktop on macOS or Windows, Linux containers run inside a managed Linux VM/environment.

## 2.5 Docker registry, repository and image tag

These terms are related but not interchangeable:

- **Registry:** Service that stores images, e.g. Docker Hub, Amazon ECR, GitHub Container Registry, or a company-managed registry.
- **Repository:** A named collection of related images in a registry, e.g. `company/claims-api`.
- **Tag:** A human-readable label pointing to an image, e.g. `1.4.2`, `staging`, or `latest`.
- **Digest:** A content-addressed identifier for a particular image manifest, commonly shown as `sha256:...`.

Example image reference:

```text
registry.example.com/claims/claims-api:1.4.2
```

Breakdown:

- `registry.example.com` → registry
- `claims/claims-api` → repository path
- `1.4.2` → tag

**Production rule:** Avoid relying on `latest` for controlled releases. Tags can be moved to point to a different image. A digest identifies the exact content. Teams often deploy using a release tag and record or pin the digest for auditability and rollback.

## 2.6 Image and container lifecycle

```mermaid
flowchart TD
    SRC[Source code + Dockerfile] --> BUILD[docker build]
    BUILD --> IMG[Image]
    IMG --> RUN[docker run]
    RUN --> C[Container]
    IMG --> TAG[Tag image]
    TAG --> PUSH[docker push]
    PUSH --> REG[Registry]
    REG --> PULL[docker pull]
    PULL --> DEPLOY[Run on another host]
```

A typical workflow:

```text
Source code + Dockerfile
          |
          v
     docker build
          |
          v
      Docker image
          |
      docker push
          |
          v
       Registry
          |
       docker pull
          |
          v
   docker run / deploy
          |
          v
   Running container(s)
```

One image can create many containers. Those containers share the image’s read-only layers but each has its own writable layer and runtime configuration.

---

# 3. Docker images vs containers

## 3.1 Docker image

A Docker image is a read-only, layered template used to create containers. It contains the user-space filesystem and the application components required to start the workload, along with image configuration such as its default command and environment metadata.

An image is not necessarily one giant file. It is represented by metadata and layers. Layers can be reused across images, which reduces repeated storage and downloads.

Examples:

- `eclipse-temurin:21-jre` provides a Java runtime base.
- `postgres:16` provides a PostgreSQL database image.
- `nginx:stable` provides an Nginx image.
- `company/claims-api:1.4.2` could be a custom application image.

## 3.2 Docker container

A container is a runnable instance of an image. Docker creates the container with a writable layer, process configuration, networking, and any mounted storage.

A container can be:

- Created
- Started
- Running
- Paused
- Stopped/exited
- Restarted
- Removed

A stopped container remains a container. Its image remains a separate object. Restarting the container starts its configured process again; it does not rebuild the image.

## 3.3 What happens when a container starts?

At a high level:

1. Docker checks whether the image is available locally.
2. If needed, Docker pulls the image from a registry.
3. Docker creates a container configuration from the image plus runtime options.
4. Docker adds a writable layer for the container.
5. Docker configures its network and mounts.
6. Docker starts the container’s primary process.

If the primary process exits, the container stops. A restart policy may cause Docker to start it again.

## 3.4 Why data disappears when a container is removed

Changes written only to the container’s writable layer belong to that container. When the container is removed, those changes are removed with it.

For example, suppose a PostgreSQL container writes database files only into its writable layer. If the container is deleted and recreated, the database files may be lost. A volume mount at PostgreSQL’s data directory prevents the database files from being tied only to that container instance.

**Rule:** Treat containers as replaceable. Store durable application state outside their writable layers.

## 3.5 Ways to create an image

The PDF lists three approaches:

1. Pull an existing image from a registry.
2. Build an image from a Dockerfile.
3. Create an image from an existing container using `docker commit`.

The third approach is useful for experiments or capturing a quick state, but it is not the preferred repeatable application-build workflow. A Dockerfile is version-controlled, reviewable, and reproducible. For production, prefer building from a Dockerfile or a controlled build system such as Buildpacks/Jib.

---

# 4. Docker CLI: essential commands

> Commands below assume a recent Docker CLI. Some service-management commands differ by Linux distribution.

## 4.1 Check installation and daemon status

```bash
docker --version
docker version
docker info
```

On a systemd-based Linux host:

```bash
sudo systemctl status docker
sudo systemctl start docker
sudo systemctl enable docker
```

The older PDF uses commands such as `service docker start` and an AWS `yum install docker` example. Those are distribution-specific and should not be treated as universal installation instructions. Follow the official installation steps for the exact OS and cloud image you use.

## 4.2 Search, pull and list images

```bash
# Search Docker Hub
docker search nginx

# Pull an image
docker pull nginx:stable

# List local images
docker images
# Equivalent modern form:
docker image ls

# Inspect image metadata
docker image inspect nginx:stable

# Show layer/build history
docker history nginx:stable
```

## 4.3 Build an image

Run from the directory containing the Dockerfile:

```bash
docker build -t claims-api:1.0 .
```

- `build` builds an image.
- `-t` gives it a repository name and tag.
- `.` is the build context: the files Docker can access for `COPY` and `ADD`.

Do not casually use your entire home directory as the build context. Keep the context small and add a `.dockerignore` file.

## 4.4 Run a container

```bash
# Interactive container
docker run -it --name ubuntu-lab ubuntu:24.04 bash

# Detached web server, host port 8080 -> container port 80
docker run -d --name web -p 8080:80 nginx:stable

# Automatically remove a short-lived container after it exits
docker run --rm alpine:3.21 echo "hello"
```

Useful flags:

| Flag | Meaning |
|---|---|
| `-d` | Detached/background mode |
| `-i` | Keep standard input open |
| `-t` | Allocate a pseudo-terminal |
| `--name` | Assign a readable container name |
| `-p HOST:CONTAINER` | Publish/map a container port on the host |
| `--rm` | Remove the container after it exits |
| `-e KEY=value` | Set an environment variable |
| `--env-file file` | Load environment variables from a file |
| `--network` | Connect the container to a Docker network |
| `-v` / `--mount` | Mount a volume, bind mount, or other storage |
| `--restart` | Configure a restart policy |

## 4.5 List containers

```bash
# Running containers only
docker ps

# All containers, including stopped ones
docker ps -a

# More focused output
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
```

## 4.6 Start, stop, restart and remove

```bash
docker start web
docker stop web
docker restart web
docker rm web

# Force-remove a running container (use carefully)
docker rm -f web
```

`docker run` creates and starts a new container. `docker start` starts an existing, previously created container.

## 4.7 Logs, shell access and inspection

```bash
# Show logs
docker logs web

# Follow logs live
docker logs -f web

# Start a new shell process inside a running container
docker exec -it web sh

# Inspect detailed configuration/state
docker inspect web

# Live resource usage
docker stats

# Processes running inside a container
docker top web

# Show filesystem changes in the container writable layer
docker diff web
```

Minimal images may not include Bash. Try `sh` if `bash` is unavailable.

## 4.8 Delete images

```bash
docker image rm nginx:stable
```

Docker cannot remove an image if existing containers still depend on it unless those containers are removed first or the force option is used. Avoid force-removing objects blindly on shared hosts.

## 4.9 Manual image creation with `docker commit`

The PDF demonstrates creating a container, changing files inside it, and using `docker commit` to save the changes as a new image.

Example:

```bash
docker run -it --name lab ubuntu:24.04 bash
# inside container:
mkdir -p /tmp/demo
touch /tmp/demo/hello.txt
exit

# Save the container changes as an image
docker commit lab demo-image:manual
```

This illustrates the relationship between a container and an image. However, it is not a strong production workflow because the changes are hidden in manual interactive steps. A Dockerfile documents the build process and should normally be preferred.

---

# 5. Dockerfile: building images properly

## 5.1 What is a Dockerfile?

A Dockerfile is a text file containing instructions used by Docker to build an image. It is a version-controlled recipe for packaging the application.

Typical workflow:

1. Create a file named `Dockerfile`.
2. Add the required instructions.
3. Build the image using `docker build`.
4. Run a container from the resulting image.

## 5.2 Common Dockerfile instructions

| Instruction | What it does | Important detail |
|---|---|---|
| `FROM` | Chooses a base image and starts a build stage | Usually the first instruction; can appear multiple times for multi-stage builds |
| `RUN` | Executes a command while building the image | Its filesystem changes are committed into an image layer |
| `WORKDIR` | Sets the working directory for later instructions | Creates the directory if needed |
| `COPY` | Copies files from the build context or another stage/image | Preferred for ordinary local file copying |
| `ADD` | Copies files and has extra features such as local archive extraction and remote/Git sources | Use only when those extra features are needed |
| `EXPOSE` | Documents the port the application listens on | Does not publish the port to the host |
| `CMD` | Provides the default command or default arguments | Can be overridden by arguments supplied to `docker run` |
| `ENTRYPOINT` | Defines the main executable for the container | Commonly combined with `CMD` for default arguments |
| `ENV` | Sets environment variables that persist in the image/container environment | Do not use it to bake secrets into an image |
| `ARG` | Defines a build-time variable | Not available as an environment variable in the final running container unless copied to `ENV` |
| `VOLUME` | Declares a mount point for external storage | Does not by itself create a named volume with a meaningful lifecycle policy |
| `USER` | Selects the user used for subsequent build steps and runtime commands | Prefer a non-root application user |
| `LABEL` | Adds image metadata | Use instead of the old `MAINTAINER` instruction |
| `HEALTHCHECK` | Defines a command to test whether the container is healthy | The check needs the required executable to exist in the image |

### `MAINTAINER` note

Older notes may show `MAINTAINER`. It is deprecated in modern Dockerfile practice. Use a `LABEL`, for example:

```dockerfile
LABEL org.opencontainers.image.authors="platform-team@example.com"
```

## 5.3 `RUN` vs `CMD` vs `ENTRYPOINT`

This is one of the most common interview traps.

### `RUN`

- Executes during **image build time**.
- Its filesystem changes become part of the image.
- Commonly used to install packages, compile code, or prepare directories.

### `CMD`

- Specifies the default command or default arguments when a container starts.
- It does not run while the image is being built.
- Runtime arguments supplied to `docker run` can replace the default `CMD`.

### `ENTRYPOINT`

- Specifies the main executable that the container is intended to run.
- Often used when the image behaves like a dedicated executable.
- Can be combined with `CMD` to provide default arguments.

Recommended pattern for a Java API:

```dockerfile
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
```

A simple illustration of the combination:

```dockerfile
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
CMD ["--spring.profiles.active=prod"]
```

The default command becomes:

```bash
java -jar /app/app.jar --spring.profiles.active=prod
```

If the operator supplies different runtime arguments, those default `CMD` arguments can be replaced while the exec-form `ENTRYPOINT` remains the executable.

**Correction to the PDF:** `ENTRYPOINT` does not merely “have higher priority” than `CMD`. The two instructions have defined interaction rules. Prefer exec form (`["program", "arg"]`) for long-running application processes because it avoids an unnecessary shell wrapper and supports cleaner signal handling.

## 5.4 `COPY` vs `ADD`

Use `COPY` for ordinary files from the local build context:

```dockerfile
COPY target/app.jar /app/app.jar
```

`ADD` has extra behaviour, including extracting local tar archives and supporting remote/Git sources. That extra behaviour is useful in specific cases, but can make a Dockerfile less obvious.

**Rule:** Use `COPY` by default. Use `ADD` only when you intentionally need its extra behaviour.

## 5.5 `EXPOSE` vs `-p`

```dockerfile
EXPOSE 8080
```

This documents that the application listens on port 8080 inside the container. It does not make the service reachable from the host by itself.

```bash
docker run -p 8080:8080 claims-api:1.0
```

This publishes/maps host port 8080 to container port 8080.

A process listening on a port inside a container can generally be reached by other containers connected to the same Docker network, even without `EXPOSE`. `EXPOSE` is image metadata/documentation. Port publishing is the operation that makes the container port available through a host address.

**Security note:** Publishing a port without specifying a host IP commonly binds it to all host interfaces. For local-only access, use a loopback binding such as `-p 127.0.0.1:8080:8080`.

## 5.6 `ARG` vs `ENV`

| `ARG` | `ENV` |
|---|---|
| Build-time variable | Environment variable persisted into image configuration and available to running containers |
| Set using `docker build --build-arg NAME=value` | Set in Dockerfile or overridden at runtime |
| Not automatically available in the final container | Available to application processes unless overridden |
| Not safe for secrets | Also not safe for secrets |

Never treat `ARG` as a secure secret store. Build arguments can be exposed through build metadata/history/provenance. Use BuildKit secret mounts for build-time secrets and a secret manager or orchestrator-managed secrets for runtime credentials.

## 5.7 Layers and build cache

Docker builds images in ordered steps. Many Dockerfile instructions create filesystem layers. Docker can reuse cached results when the relevant instruction and inputs have not changed.

A poor Dockerfile may copy the entire source tree before resolving dependencies. Any source change can then invalidate the dependency-install layer and force an expensive reinstall.

A better order is:

1. Copy dependency metadata first (`pom.xml`, lockfiles, etc.).
2. Resolve/download dependencies.
3. Copy the frequently changing source files.
4. Compile/package the application.

This makes dependency layers reusable when only application source changes.

## 5.8 `.dockerignore`

A `.dockerignore` file excludes unnecessary files from the build context. This improves build speed and reduces accidental inclusion of secrets, local build output, and developer-specific files.

Example:

```text
.git
.idea
.vscode
*.log
.env
.env.*
target
.DS_Store
```

Review the exclusions so you do not accidentally omit files required by the build.

## 5.9 Multi-stage builds

A multi-stage build uses multiple `FROM` instructions in one Dockerfile. One stage can compile/test the application; another stage can contain only the runtime and compiled artifact.

Why it matters:

- The final image does not need the full compiler, build toolchain, or source tree.
- Smaller images are faster to pull and deploy.
- Fewer packages can reduce the attack surface.
- Build and runtime responsibilities are clearly separated.

The production Spring Boot example below uses this pattern.

---

# 6. Docker storage and volumes

```mermaid
flowchart TD
    C[Container filesystem] --> W[Writable container layer]
    C --> V[Named / anonymous volume]
    C --> B[Bind mount]
    C --> T[tmpfs mount]
    W --> NOTE1[Removed with container]
    V --> NOTE2[Docker-managed; persists until removed]
    B --> NOTE3[Uses a path on the host]
    T --> NOTE4[Memory-backed; temporary]
```

## 6.1 Why storage requires special attention

Containers are designed to be replaceable. Their writable layer is tied to the container lifecycle. If an application stores its only copy of important data inside that layer, replacing the container can destroy that data.

Examples of data that may need persistence:

- PostgreSQL database files
- Uploaded documents or images
- Generated reports that must survive redeployment
- Application data shared by multiple services

Examples of data that usually should not be treated as durable application storage:

- Temporary files
- Cache data that can be regenerated
- Build artifacts that belong in an image or artifact store

## 6.2 Docker volume

A Docker volume is a persistent data store created and managed by Docker. It exists outside the lifecycle of an individual container and can be mounted into one or more containers.

Create and inspect a named volume:

```bash
docker volume create postgres_data
docker volume ls
docker volume inspect postgres_data
```

Mount it into a container:

```bash
docker run -d \
  --name postgres-lab \
  -e POSTGRES_PASSWORD=local-only-password \
  -v postgres_data:/var/lib/postgresql/data \
  postgres:16
```

The named volume `postgres_data` stores PostgreSQL data outside the container writable layer. If the container is removed and a new container mounts the same volume, the data can remain available.

Remove a volume only when it is no longer needed:

```bash
docker volume rm postgres_data
```

Remove unused volumes:

```bash
docker volume prune
```

**Warning:** `docker volume prune` can delete volumes that are not currently in use. Do not run cleanup commands on production hosts without understanding what will be removed.

## 6.3 Named volume vs anonymous volume

- **Named volume:** Explicit name such as `postgres_data`; easier to recognise, reuse, inspect and manage.
- **Anonymous volume:** Docker assigns a generated name. It can persist after a container is removed unless specific cleanup behaviour such as `--rm` applies.

For important data, prefer named volumes or externally managed storage whose lifecycle is deliberately designed.

## 6.4 Bind mount

A bind mount maps a specific path on the host into a path in the container.

```bash
docker run -d \
  --name api-dev \
  -v "$PWD:/workspace" \
  -w /workspace \
  node:22
```

Use cases:

- Development hot reload: mount your source folder into a development container.
- Accessing files that must be shared with the host.
- Supplying configuration files in controlled environments.

Trade-off: bind mounts depend on host paths and permissions. They are convenient for development, but named volumes are often preferable for Docker-managed persistent application data.

## 6.5 tmpfs mount

A tmpfs mount stores temporary files in memory rather than persistent disk storage. The data is not intended to survive container stop/restart or host reboot.

Use it for short-lived sensitive or temporary data where disk persistence is not wanted. Do not use it for information that must survive a restart.

## 6.6 Volume vs bind mount vs tmpfs

| Type | Backing storage | Survives container removal? | Typical use |
|---|---|---|---|
| Named volume | Docker-managed storage | Yes, until explicitly removed | Database files or persistent application data on a Docker host |
| Anonymous volume | Docker-managed storage with generated name | Often yes, unless cleanup rules remove it | Temporary experiments; less convenient to manage |
| Bind mount | Specific host path | Host files remain independently | Source-code mount during development, controlled host-file sharing |
| tmpfs | Host memory | No | Temporary files or non-persistent sensitive scratch data |

## 6.7 Can multiple containers share one volume?

Yes. A volume can be mounted into multiple containers. This can be useful for shared files, but concurrent write access needs application-level coordination. Sharing a directory does not automatically make two applications safe to write the same files simultaneously.

The PDF demonstrates `--volumes-from` for sharing a container's volume declarations. This is a valid concept, but named volumes and explicit mounts are often clearer in newer workflows.

## 6.8 Does Docker automatically back up volumes?

No. A volume provides persistence relative to container lifecycle; it is not a complete backup strategy.

A production data plan must consider:

- Backup frequency and retention.
- Consistent snapshots for databases.
- Encryption at rest and in transit.
- Off-host or cross-region copies where needed.
- Restore testing and recovery-time objectives.
- Monitoring backup success and failure.

For production databases, a managed database service such as Amazon RDS is often preferable to running a database container on a single Docker host. The application can still run in a container.

## 6.9 Dockerfile `VOLUME` vs `docker volume create`

These are different operations:

```dockerfile
VOLUME ["/var/lib/app-data"]
```

This marks a directory as a volume mount point in the image configuration.

```bash
docker volume create app-data
```

This explicitly creates a named volume managed by Docker.

A volume can also be created automatically when a container is created with an appropriate mount declaration. Do not memorise the claim that a volume can only be declared at one specific time; understand the difference between image metadata and runtime storage management.

---

# 7. Networking, ports and container communication

## 7.1 Container networking basics

Docker creates network interfaces and connects containers to networks. A container can communicate with other containers that share an appropriate network, and it can make outbound connections subject to host/network configuration.

For local multi-container development, a user-defined bridge network or Docker Compose's default application network is common.

## 7.2 Why Compose service names matter

When services are on the same Compose network, containers can usually resolve each other by service name.

For example:

```text
API container  --->  postgres:5432
API container  --->  redis:6379
```

Inside the API container, `localhost` refers to the API container itself, not the PostgreSQL or Redis container. Therefore, use the service name `postgres` or `redis` as the hostname.

## 7.3 `EXPOSE` vs published port

- `EXPOSE 8080` in a Dockerfile documents the application port.
- `-p 8080:8080` publishes host port 8080 to container port 8080.

Example:

```bash
docker run -d --name api -p 127.0.0.1:8080:8080 company/api:1.0
```

The service is reachable from the host through `127.0.0.1:8080`.

For a private database used only by the API, you often do **not** publish the database port to the host or public network. Keep the database and API on an internal application network and expose only the required entry point.

**Correction to the PDF:** `EXPOSE` is not a firewall rule and does not by itself make a port accessible to other containers. Network membership and the process listening on the port determine container-to-container communication. Publishing (`-p`) controls host-level exposure.

---

# 8. `docker exec` vs `docker attach`

## 8.1 `docker exec`

`docker exec` starts a **new process** inside an already-running container.

Example:

```bash
docker exec -it claims-api sh
```

This launches a new shell process in the container. You can inspect files, environment, and processes without replacing the main application process.

Use it for:

- Opening a shell for diagnosis.
- Running a one-off command.
- Checking files or process state.

The command only runs while the container's primary process is running.

## 8.2 `docker attach`

`docker attach` connects your terminal to the standard input/output/error streams of the container's main process.

```bash
docker attach claims-api
```

It does not create a new shell process. It attaches to the existing main process streams.

## 8.3 Comparison

| `docker exec` | `docker attach` |
|---|---|
| Creates a new process in the running container | Connects to the existing main process streams |
| Useful for a new shell or diagnostic command | Useful when you specifically need to view/interact with the main process I/O |
| Exiting the new shell normally leaves the main process running | Detaching/interrupting can affect the attached session and, depending on signals/terminal handling, the main process |

**Interview answer:** Use `docker exec` when you need to run a new command in a running container. Use `docker attach` when you need to attach to the main process's standard streams.

---

# 9. Production example: Spring Boot API + PostgreSQL + Redis

This example connects Docker concepts to a realistic backend application. Imagine a service named **UniqueVerse API** (or a claims-processing API) built with Spring Boot.

## 9.1 Application architecture

The application has three services:

1. **Spring Boot API:** handles HTTP requests and business logic.
2. **PostgreSQL:** stores durable relational data such as users, orders, claims, or payments.
3. **Redis:** stores cache data, short-lived tokens, rate-limit state, or other fast-access data.

Development topology:

```text
Browser / Postman
       |
       | http://localhost:8080
       v
+------------------+
| Spring Boot API  |
| container        |
+------------------+
     |         |
     |         +--------------------+
     v                              v
+------------------+        +------------------+
| PostgreSQL       |        | Redis            |
| container        |        | container        |
+------------------+        +------------------+
     |
     v
Named volume: postgres_data
```

The API container is replaceable. PostgreSQL data is mounted into a named volume for local development. Redis is treated as a cache here, so its data can be recreated. If Redis stores durable state in a real system, configure its persistence and recovery model deliberately.

## 9.2 Suggested project structure

```text
uniqueverse/
├── src/
│   ├── main/
│   │   ├── java/...
│   │   └── resources/
│   │       └── application.yml
│   └── test/
├── pom.xml
├── Dockerfile
├── .dockerignore
├── compose.yaml
└── .env                 # local only; do not commit
```

## 9.3 Production-minded multi-stage Dockerfile

This is an illustrative Java 21 + Maven example. Adjust the Java version, Maven version, artifact name, and base-image patch/digest to match the project and your organisation's approved base images.

```dockerfile
# syntax=docker/dockerfile:1

# ----------------------
# Stage 1: Build the app
# ----------------------
FROM maven:3.9-eclipse-temurin-21 AS build

WORKDIR /workspace

# Copy dependency metadata first to improve build-cache reuse.
COPY pom.xml .
RUN mvn -B dependency:go-offline

# Copy application source after dependencies are resolved.
COPY src ./src
RUN mvn -B -DskipTests package

# ----------------------
# Stage 2: Runtime image
# ----------------------
FROM eclipse-temurin:21-jre

WORKDIR /app

# Create a dedicated non-root account.
RUN groupadd --system app && useradd --system --gid app app

# Copy only the packaged JAR from the build stage.
COPY --from=build /workspace/target/*.jar /app/app.jar

# The application listens inside the container on port 8080.
EXPOSE 8080

# Do not run the Java process as root.
USER app

# Exec form: Java becomes the main container process (PID 1).
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
```

### Why this Dockerfile is better than a beginner single-stage build

- The Maven/JDK build environment stays in the build stage.
- The runtime stage contains a JRE and the packaged JAR rather than the complete Maven toolchain.
- Dependency metadata is copied before source code to improve caching.
- The process runs as a non-root user.
- Exec-form `ENTRYPOINT` starts Java directly, helping proper signal forwarding and shutdown behaviour.
- The final image is built from a known runtime base rather than a manually modified running container.

**Testing note:** The example skips Maven tests while creating the runtime artifact. A real CI pipeline must run unit/integration tests as a required build gate before the image is promoted. Alternatively, the Docker build can run tests in a dedicated test stage. Do not interpret `-DskipTests` as a production recommendation to skip testing.

## 9.4 `.dockerignore`

```text
.git
.idea
.vscode
*.log
.env
.env.*
target
.DS_Store
```

This prevents local build output, developer files, logs and environment files from unnecessarily entering the build context. Check whether any excluded file is genuinely required by your build.

## 9.5 Spring Boot configuration

Example `application.yml`:

```yaml
spring:
  datasource:
    url: ${SPRING_DATASOURCE_URL}
    username: ${SPRING_DATASOURCE_USERNAME}
    password: ${SPRING_DATASOURCE_PASSWORD}
  data:
    redis:
      host: ${SPRING_DATA_REDIS_HOST:localhost}
      port: ${SPRING_DATA_REDIS_PORT:6379}

server:
  port: 8080
```

The application receives connection details at runtime. The Docker image does not need a different build for local, QA and production databases.

For a real Spring Boot application, include the required PostgreSQL JDBC driver and Redis starter/dependencies in `pom.xml`. The exact configuration keys may vary by Spring Boot version and the libraries used by the project.

## 9.6 Local `compose.yaml`

This Compose file is for local development and integration testing. It is not a complete production deployment design.

```yaml
services:
  api:
    build:
      context: .
    image: uniqueverse-api:dev
    ports:
      - "8080:8080"
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://postgres:5432/uniqueverse
      SPRING_DATASOURCE_USERNAME: ${DB_USERNAME:-uniqueverse}
      SPRING_DATASOURCE_PASSWORD: ${DB_PASSWORD:?Set DB_PASSWORD in your local .env file}
      SPRING_DATA_REDIS_HOST: redis
      SPRING_DATA_REDIS_PORT: "6379"
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    restart: unless-stopped

  postgres:
    image: postgres:16
    environment:
      POSTGRES_DB: uniqueverse
      POSTGRES_USER: ${DB_USERNAME:-uniqueverse}
      POSTGRES_PASSWORD: ${DB_PASSWORD:?Set DB_PASSWORD in your local .env file}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${DB_USERNAME:-uniqueverse} -d uniqueverse"]
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  postgres_data:
```

Create a local `.env` file (never commit it):

```dotenv
DB_USERNAME=uniqueverse
DB_PASSWORD=replace-with-a-local-only-password
```

### Important Compose observations

- Compose creates a network for the application by default.
- The API can reach PostgreSQL at `postgres:5432` and Redis at `redis:6379` because those are service names on the Compose network.
- `localhost` inside the API container would refer to the API container, not the database container.
- Only the API publishes a host port. PostgreSQL and Redis are not published to the host in this example.
- `postgres_data` is a named volume, so replacing the PostgreSQL container does not automatically delete the database files.
- The health checks let Compose wait for healthy database/cache services before starting the API. This is startup coordination, not a substitute for application-level retry logic.
- `restart: unless-stopped` is a local container restart policy. It does not create multi-host high availability.

## 9.7 Build and run locally

From the project root:

```bash
# Build and start the stack
docker compose up --build -d

# List Compose services
docker compose ps

# Follow API logs
docker compose logs -f api

# Open a shell inside the API container
docker compose exec api sh

# Stop and remove containers and network, but keep named volumes
docker compose down

# Stop and remove containers, network, AND named volumes (destructive to local DB data)
docker compose down -v
```

Use `docker compose down -v` only when you intentionally want to delete the local database volume. Otherwise, `docker compose down` leaves the named volume in place.

## 9.8 What changes in production?

A realistic production flow looks like this:

```mermaid
flowchart LR
    DEV[Developer pushes code] --> CI[CI tests and scans]
    CI --> BUILD[Build image]
    BUILD --> REG[Push to registry]
    REG --> DEPLOY[Deployment platform pulls digest]
    DEPLOY --> HEALTH[Health checks and smoke tests]
    HEALTH -->|Pass| LIVE[Release serving traffic]
    HEALTH -->|Fail| ROLLBACK[Rollback to known-good image]
```

1. Developer pushes code and opens a pull request.
2. CI runs formatting, unit tests, integration tests, static analysis and security checks.
3. CI builds a Docker image from the Dockerfile.
4. The image is scanned and tagged with a release identifier; its digest is recorded.
5. CI pushes the image to a private registry such as Amazon ECR or another company registry.
6. A deployment platform pulls that exact image and starts the application.
7. Health/readiness checks and smoke tests verify the rollout.
8. If the new version is unhealthy, the deployment system can roll back to the previous known-good image.

### What should remain outside the API container?

- PostgreSQL data: use a managed database or properly operated persistent database storage.
- Redis: use a managed cache/service when appropriate.
- Credentials: inject through a secret manager or orchestrator-managed secrets.
- Environment-specific settings: pass through deployment configuration.
- Logs: write to standard output/error so the platform can collect them.
- Uploaded files: store in object storage or an explicitly managed persistent storage system, not only inside an API container.

### Production checklist

- Build one release image and promote that same artifact between environments.
- Avoid relying on the mutable `latest` tag for deployments.
- Pin and update base images deliberately; record the image digest.
- Use a non-root runtime user.
- Keep the final image small and remove unneeded build tools.
- Do not bake passwords, API keys, certificates or tokens into the image.
- Scan images and dependencies for known vulnerabilities.
- Use a health/readiness strategy suitable for the platform.
- Set CPU and memory requests/limits at the orchestration layer.
- Configure restart, rollout and rollback behaviour.
- Send logs to stdout/stderr and centralise them.
- Monitor metrics, traces, logs, restarts, latency and error rates.
- Back up databases and test restores.
- Restrict network access and published ports.
- Do not mount `/var/run/docker.sock` into ordinary application containers.

## 9.9 Is Docker alone enough for production?

Docker can build and run containers. A production platform also needs scheduling, service discovery, scaling, health management, rollout strategy, secrets, observability, networking and recovery.

For a small single-host deployment, Docker Compose may be sufficient. For larger or multi-host deployments, teams often use an orchestrator or a managed container platform, such as Kubernetes, Amazon ECS, or another platform chosen by the organisation.

**Do not confuse the tools:** Docker packages and runs containers; Kubernetes/ECS-style platforms manage deployed workloads across infrastructure.

---

# 10. Common production mistakes

1. **Using `latest` as a release strategy.** It makes it harder to know exactly what is deployed and to roll back consistently.
2. **Writing database data into the container writable layer.** Recreating the container may destroy the data.
3. **Publishing every port.** Databases and caches should not be exposed publicly without a deliberate security design.
4. **Putting secrets in the Dockerfile.** Anyone with access to the image or build metadata may recover them.
5. **Running as root unnecessarily.** Use a dedicated low-privilege user.
6. **Copying the entire repository into the image.** Use `.dockerignore` and multi-stage builds.
7. **Using `docker commit` as the normal build pipeline.** It hides the build process and makes releases hard to reproduce.
8. **Assuming `depends_on` means the application is ready forever.** It coordinates startup; the application still needs robust connection handling and retries.
9. **Assuming a running process is a healthy service.** Add health/readiness checks that test the application meaningfully.
10. **Forgetting resource limits.** An unconstrained container can consume more host memory/CPU than intended.
11. **Assuming a volume is a backup.** Persistence and backup/restore are different capabilities.
12. **Treating container isolation as a complete security boundary.** Keep the host, daemon, image, runtime settings and application dependencies patched and restricted.

---

# 11. Installing and verifying Docker

This chapter fills the difference between knowing Docker commands and having a working Docker environment.

## 11.1 Docker Desktop vs Docker Engine

| Option | What it is | Typical use |
|---|---|---|
| Docker Desktop | Desktop application that bundles Docker Engine, Docker CLI, Buildx, Compose, and a managed environment | Windows/macOS development; also available on supported Linux desktops |
| Docker Engine | Docker's daemon/runtime installed directly on Linux | Linux servers, cloud VMs, headless development machines |
| Docker CLI | The `docker` command-line client | Sends requests to a Docker Engine daemon; it is not the daemon itself |

On Windows, Docker Desktop commonly uses the WSL 2 backend to run Linux containers. The Linux container's kernel is provided by the Linux environment, not by the Windows kernel directly.

## 11.2 Windows setup (WSL 2 backend)

1. Check that hardware virtualization is enabled in firmware/BIOS and that Windows supports the required WSL 2 features.
2. Open PowerShell as Administrator and install/update WSL:

```powershell
wsl --install
wsl --update
wsl --status
wsl --list --verbose
```

3. Restart Windows when prompted and complete the Linux distribution's first-run setup if one was installed.
4. Download and install Docker Desktop from the [official Docker Desktop installation guide](https://docs.docker.com/desktop/setup/install/windows-install/).
5. In Docker Desktop settings, confirm that the WSL 2 based engine is enabled. Enable integration for the Linux distribution you intend to use, if needed.
6. Start Docker Desktop and wait until its engine reports that it is running.
7. Open PowerShell or the integrated terminal in your IDE and verify the installation:

```powershell
docker --version
docker version
docker info
docker compose version
docker buildx version
docker run --rm hello-world
```

**What the commands prove:**

- `docker --version` prints the CLI version only.
- `docker version` shows client and server information. A missing server section usually means the daemon is unavailable or the selected context is wrong.
- `docker info` reports engine configuration, storage driver, containers, images, and logging driver.
- `docker compose version` confirms the Compose plugin is installed.
- `docker run --rm hello-world` verifies that the client can contact the daemon, download an image if needed, create a container, run it, and remove it after exit.

## 11.3 Linux setup

Use the official installation instructions for the exact distribution and release: [Install Docker Engine](https://docs.docker.com/engine/install/). Package names and repository configuration differ between Ubuntu, Debian, Fedora, and other distributions.

On a systemd-based Linux host, common service checks are:

```bash
sudo systemctl status docker
sudo systemctl enable --now docker
sudo docker version
sudo docker run --rm hello-world
```

The convenience installation script is intended for development/test environments. For a production server, use the distribution-specific package repository instructions so that package versions and upgrades are controlled.

A user may be added to the `docker` group to run Docker without `sudo`, but membership in this group grants highly privileged control over the Docker daemon and can effectively provide root-level access. Do not treat it as a harmless convenience permission.

## 11.4 Common installation failures

| Symptom | Likely cause | First checks |
|---|---|---|
| `Cannot connect to the Docker daemon` | Docker Desktop/daemon is not running, or CLI is targeting the wrong context | Start Docker Desktop; run `docker context ls`, `docker context show`, and `docker version` |
| `docker` is not recognised | CLI not installed or not on PATH | Re-run Docker Desktop installation; open a new terminal; check PATH |
| WSL integration error | WSL is outdated, distro integration is disabled, or virtualization is unavailable | Run `wsl --update`, `wsl --status`, and review Docker Desktop WSL settings |
| Permission denied on `/var/run/docker.sock` | Linux user lacks daemon access | Check group membership and daemon permissions; understand the security implications before changing them |
| Port is already allocated | Another process/container uses the host port | Change the host side of `-p`, inspect with `docker ps`, or identify the process holding the port |
| `hello-world` cannot be pulled | Network, DNS, proxy, registry authentication, or firewall issue | Check network/proxy configuration and try `docker pull hello-world` |

## 11.5 Installation verification checklist

- [ ] Docker CLI responds.
- [ ] Docker daemon/server responds.
- [ ] Docker Compose responds.
- [ ] A test image can be pulled.
- [ ] A test container can run and exit successfully.
- [ ] `docker ps -a` shows the test container as exited (it may be absent if `--rm` was used).
- [ ] The active Docker context is the one you intend to use.

---

# 12. Docker networking: deeper understanding

The earlier networking chapter explains service-name communication and port publishing. This chapter covers the network drivers and the commands you should be comfortable using independently.

## 12.1 The core networking model

A Docker network connects containers through virtual network interfaces and gives them a way to communicate. A container can be attached to more than one network. Network membership is a major part of isolation: two containers that do not share a network generally cannot directly communicate through that network.

A useful mental model:

- **Container port:** The port on which a process listens inside the container.
- **Host port:** A port on the Docker host that may be mapped to a container port.
- **Network:** A communication boundary connecting containers.
- **DNS/service name:** A stable name that other containers on a suitable user-defined network can resolve.

For example, an API container can reach a database at `mysql:3306` over a shared network. It does not need a host-published database port for that container-to-container connection.

## 12.2 Default bridge vs user-defined bridge

Docker creates a default `bridge` network. Containers attached to this default network can communicate using IP addresses, but the default bridge does not provide the same automatic name-based DNS discovery as a user-defined bridge.

A **user-defined bridge** is usually the better choice for a group of containers on one Docker host:

- Containers attached to the same network can communicate.
- Docker provides DNS resolution by container name/alias.
- The network creates a project-level isolation boundary.
- Containers can be attached to or disconnected from the network while running.

Create and inspect a user-defined network:

```bash
docker network create app-net
docker network ls
docker network inspect app-net
```

Run two test containers on it:

```bash
docker run -d --name web-test --network app-net nginx:stable-alpine
docker run --rm -it --network app-net busybox sh
```

Inside the BusyBox shell:

```sh
nslookup web-test
wget -qO- http://web-test
```

The second container can resolve `web-test` because both containers share the user-defined network. Exit the shell with `exit`.

Remove the lab resources:

```bash
docker rm -f web-test
docker network rm app-net
```

## 12.3 Network drivers

| Driver | Scope/behaviour | Typical use |
|---|---|---|
| `bridge` | Private virtual network on one Docker host | Most local multi-container applications |
| `host` | Container shares the host network namespace; network isolation is removed | Special cases where host networking is deliberately required |
| `none` | No normal external network connectivity is configured for the container | Isolated batch or security-sensitive workloads |
| `overlay` | Connects services across multiple Docker hosts when using Swarm | Multi-host Docker Swarm networking |
| `macvlan` | Gives a container its own MAC address so it appears like a device on the physical network | Legacy/network appliances that expect direct L2 presence |
| `ipvlan` | Gives containers addresses on an external network without assigning a unique MAC to each one | Environments with MAC-address restrictions |

Important platform caveats:

- `host` networking support differs by platform. Check the Docker Desktop version/settings if using Windows or macOS; do not assume Linux behaviour is identical.
- `overlay` is associated with Docker Swarm and multi-host networking; it is not the normal driver for a simple local Compose application.
- `macvlan` has Linux-host and network-infrastructure requirements and is not supported in the same way on Docker Desktop for Windows/macOS.
- Most application developers should understand `bridge` first and learn the other drivers for specific operational needs.

## 12.4 Port publishing: `-p` vs `-P`

```bash
# Host port 8080 -> container port 80
docker run -d --name site -p 8080:80 nginx:stable-alpine

# Publish all ports declared with EXPOSE to dynamically assigned host ports
docker run -d --name site-auto -P nginx:stable-alpine

docker port site
docker port site-auto
```

`-p HOST_PORT:CONTAINER_PORT` publishes a specific mapping. `-P` publishes exposed container ports to dynamically allocated host ports. Neither changes the port on which the application itself listens inside the container.

For a service intended to be accessible only from the local machine, bind to loopback:

```bash
docker run -d --name local-api -p 127.0.0.1:8080:8080 my-api:1.0
```

Avoid publishing database/cache ports to every host interface unless there is an explicit requirement and a security plan.

## 12.5 Network commands to know

```bash
docker network ls
docker network inspect app-net
docker network create --driver bridge backend-net
docker network connect backend-net api-container
docker network disconnect backend-net api-container
docker network rm backend-net
docker network prune
```

`docker network prune` removes unused networks. Review what is unused before running cleanup commands on a shared machine.

## 12.6 Network troubleshooting checklist

When an API cannot reach a database:

1. Check that both containers are running: `docker ps`.
2. Check whether they share a network: `docker network inspect <network>`.
3. Use the Compose service name or network alias, not `localhost`, as the database hostname.
4. Verify the database's internal port (for example, 3306 for MySQL or 5432 for PostgreSQL).
5. Confirm the database process is healthy and listening.
6. Check credentials and database name separately from network connectivity.
7. Inspect logs: `docker logs <container>` or `docker compose logs <service>`.
8. Check whether the host port is published only when host-to-container access is required. Container-to-container access on a shared network does not require publishing the database port.

**Interview trap:** `localhost` inside a container refers to that same container. It does not mean the Docker host and does not mean another service container.

---

# 13. Docker Compose: complete working knowledge

Docker Compose is a declarative tool for defining and running a multi-container application. The YAML file describes the desired services and their relationships; Compose creates or updates the containers, networks, and volumes needed for that application.

## 13.1 Compose concepts

| Compose key/concept | Purpose |
|---|---|
| `services` | The containers that make up the application |
| `build` | How to build a local image from a Dockerfile/build context |
| `image` | Image to use or tag to assign to a built image |
| `ports` | Publish host ports to container ports |
| `environment` | Set environment variables inside a container |
| `env_file` | Load environment variables into a container from a file |
| `volumes` | Mount named volumes or host paths into services |
| `networks` | Define communication boundaries for services |
| `depends_on` | Define service startup/shutdown dependency ordering; health conditions can improve startup coordination |
| `healthcheck` | Define a command to determine whether a service is healthy |
| `restart` | Configure the container restart policy |
| `secrets` | Make secret material available to services using Compose's supported secret mechanism |
| `profiles` | Make optional services start only when a named profile is enabled |

## 13.2 Compose file structure

A minimal example:

```yaml
services:
  web:
    image: nginx:stable-alpine
    ports:
      - "8080:80"

  redis:
    image: redis:7-alpine
```

Run it:

```bash
docker compose up -d
docker compose ps
docker compose logs -f
docker compose down
```

Compose creates a default network for the project. The services can reach one another using their service names, such as `redis:6379`.

## 13.3 `depends_on` is not the same as readiness

A basic dependency tells Compose about startup order. It does not prove that the dependency is ready to accept application requests.

Use a health check for services that expose a reliable readiness command, and use the `service_healthy` condition when the application must wait for that condition before being started:

```yaml
services:
  api:
    build: .
    depends_on:
      db:
        condition: service_healthy

  db:
    image: postgres:16
    environment:
      POSTGRES_DB: appdb
      POSTGRES_USER: appuser
      POSTGRES_PASSWORD: local-dev-only
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U appuser -d appdb"]
      interval: 10s
      timeout: 5s
      retries: 5
```

This coordinates initial startup. It does not replace application-level connection retries, pool recovery, or handling a database that becomes unavailable later.

## 13.4 `.env` vs `env_file`

These are often confused:

- Compose's project `.env` file is commonly used to substitute `${VARIABLE}` expressions while Compose reads the YAML file.
- The `env_file:` service property passes variables from a file into the container environment.
- The `environment:` property explicitly sets container environment variables and can override values from `env_file`.

Example `.env` used for interpolation:

```dotenv
APP_PORT=8080
DB_NAME=uniqueverse
DB_USER=uniqueverse
DB_PASSWORD=replace-this-local-value
```

Example Compose usage:

```yaml
services:
  api:
    ports:
      - "${APP_PORT:-8080}:8080"
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://db:5432/${DB_NAME}
      SPRING_DATASOURCE_USERNAME: ${DB_USER}
      SPRING_DATASOURCE_PASSWORD: ${DB_PASSWORD:?Set DB_PASSWORD}
```

Do not commit a real `.env` file containing credentials. Commit an `.env.example` containing placeholder values instead. Environment variables are convenient configuration, but they are not a secret manager.

## 13.5 Networks and volumes in Compose

Services can be attached to named networks to separate traffic. A common design has a frontend-facing network and a backend-only network:

```yaml
services:
  proxy:
    image: nginx:stable-alpine
    networks: [frontend]

  api:
    image: example/api:1.0
    networks: [frontend, backend]

  db:
    image: postgres:16
    networks: [backend]
    volumes:
      - db_data:/var/lib/postgresql/data

networks:
  frontend:
  backend:
    internal: true

volumes:
  db_data:
```

The database is not published to the host and is only attached to the backend network. The API can talk to both the proxy and database.

## 13.6 Useful Compose commands

```bash
# Validate and render the fully interpolated configuration
docker compose config

# Build images
docker compose build

# Pull images
docker compose pull

# Create/recreate and start services
docker compose up -d

# Build images and start services
docker compose up --build -d

# List services/containers
docker compose ps

# Follow logs for one service
docker compose logs -f api

# Run a one-off command in a new container for a service
docker compose run --rm api sh

# Run a command in an existing running container
docker compose exec api sh

# Restart or stop services
docker compose restart api
docker compose stop
docker compose start

# Remove project containers and networks; named volumes are normally retained
docker compose down

# Also remove declared named volumes (destructive to persisted local data)
docker compose down -v
```

## 13.7 Scaling a Compose service

A service can sometimes be scaled for local testing:

```bash
docker compose up -d --scale api=3
```

Do not hard-code `container_name` when you expect to scale a service. Also be careful with a service that publishes the same fixed host port from every replica: multiple replicas cannot all claim the same host port. Put a reverse proxy/load balancer in front or use a deployment platform designed for service scaling.

Compose is excellent for local development, test environments, and simple single-host deployments. It is not a multi-host cluster scheduler and does not provide all the rollout, rescheduling, and control-plane features of Kubernetes.

## 13.8 Compose troubleshooting

- Run `docker compose config` to catch YAML and variable interpolation errors.
- Run `docker compose ps` to inspect service state and health.
- Run `docker compose logs -f <service>` to inspect startup failures.
- Check service DNS names and network membership.
- Check the `.env` file and required interpolation variables.
- Check whether the host port is already in use.
- Check volume ownership/permissions if the application cannot write files.
- Use `docker compose down` and recreate a service only after understanding what data is persisted in volumes.

---

# 14. Docker Registry: Docker Hub and private registries

A registry stores and distributes images. A repository is a named collection of images inside the registry, and a tag labels a particular image reference. The earlier architecture chapter explains these terms; this chapter shows the end-to-end workflow.

## 14.1 Push an image to Docker Hub

Assume your local image is `uniqueverse-api:1.0` and your Docker Hub username is `YOUR_DOCKERHUB_USERNAME`.

```bash
# Authenticate interactively
docker login

# Give the local image a Docker Hub repository name
docker tag uniqueverse-api:1.0 YOUR_DOCKERHUB_USERNAME/uniqueverse-api:1.0

# Upload the tagged image
docker push YOUR_DOCKERHUB_USERNAME/uniqueverse-api:1.0
```

The image must be tagged with the target registry/repository name before pushing. Docker Hub uses the `username/repository:tag` form for this common workflow.

## 14.2 Pull and run on another machine

On a second machine (or after removing the local copy):

```bash
docker pull YOUR_DOCKERHUB_USERNAME/uniqueverse-api:1.0
docker run -d --name uniqueverse-api -p 8080:8080 \
  YOUR_DOCKERHUB_USERNAME/uniqueverse-api:1.0
```

This is the key distribution model: the target environment pulls a pre-built image instead of needing the original source tree and build toolchain.

## 14.3 Understand the image naming pattern

```text
[REGISTRY_HOST/]NAMESPACE/REPOSITORY:TAG
```

Examples:

```text
docker.io/library/nginx:stable
YOUR_DOCKERHUB_USERNAME/uniqueverse-api:1.0
123456789012.dkr.ecr.ap-south-1.amazonaws.com/uniqueverse-api:1.0
```

The first is a Docker Hub official image reference, the second is a user repository, and the third illustrates a private cloud registry address. The exact authentication command for a private registry depends on the provider.

## 14.4 Tags, digests, and release discipline

- Tags are readable labels, but many registries allow tags to be moved to different image content.
- A digest identifies immutable content by its cryptographic content hash.
- Use versioned tags (for example, `1.0.3` or a commit SHA) rather than relying on `latest` for controlled deployments.
- Record the digest used for an environment so that the deployed artifact can be identified precisely.
- Do not rebuild separately for development, QA, and production if the intended release process is to promote the same tested image through environments.

## 14.5 Authentication and credential safety

```bash
docker login
docker logout
```

Use the registry's recommended token/device-code or credential-helper flow. For automated pipelines, pass credentials through the supported standard-input or CI secret mechanism; do not put passwords in source code, Dockerfiles, command-line arguments saved in shell history, or committed configuration files.

For Docker Hub, `docker login` can use a browser/device-code flow. For self-hosted registries, specify the registry host (and port if non-standard):

```bash
docker login registry.example.com
```

## 14.6 Multi-platform images (overview)

A machine may use `amd64` or `arm64`. A multi-platform image can publish platform-specific variants under a single image reference. Buildx can build and publish multiple platforms:

```bash
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t YOUR_DOCKERHUB_USERNAME/uniqueverse-api:1.0 \
  --push .
```

This requires a builder capable of building the requested platforms. Native compilation, emulation, and dependencies may affect the process; do not assume every build is automatically cross-architecture safe.

---

# 15. Monitoring and logging in Docker

Monitoring and logging answer different questions:

- **Logs:** What happened? Which request failed? What error was thrown?
- **Metrics:** How much CPU/memory is being used? What is latency or request throughput?
- **Traces:** Which services did a request pass through, and where was time spent?
- **Health status:** Is the container's configured health check succeeding?

A container can be running while its application is unhealthy. Container state, application health, and user-visible availability are related but not interchangeable.

## 15.1 Essential diagnostic commands

```bash
# Current container logs
docker logs my-app

# Follow logs continuously
docker logs -f my-app

# Last 100 lines
docker logs --tail 100 my-app

# Logs from a recent time window
docker logs --since 10m my-app

# Include timestamps
docker logs --timestamps my-app

# Live CPU, memory, network and block I/O usage
docker stats

docker stats my-app

# Processes inside a container
docker top my-app

# Full runtime configuration/state
docker inspect my-app

# Docker daemon/container lifecycle events
docker events

# Docker disk usage
docker system df
docker system df -v
```

`docker logs` generally reads the container's captured stdout/stderr through the configured logging mechanism. If an application writes only to a private file inside the container, those messages may not appear in `docker logs` unless the application or logging setup forwards them.

## 15.2 The stdout/stderr principle

For containerized applications, a common convention is to write application logs to standard output (`stdout`) and errors to standard error (`stderr`). Docker and the deployment platform can then capture, route, rotate, and aggregate the output.

For Spring Boot, ensure the logging configuration is not writing exclusively to a file inside the container. If file logging is needed for a specific reason, design the mount, rotation, collection, retention, and access model deliberately.

## 15.3 Docker logging drivers

A logging driver controls how Docker handles a container's stdout/stderr output. Common drivers include:

| Driver | Use/behaviour |
|---|---|
| `json-file` | Default Docker Engine logging driver; writes JSON-formatted logs |
| `local` | Docker's optimized local log storage; includes rotation/compression defaults |
| `journald` | Sends logs to systemd journal |
| `syslog` | Sends logs to syslog |
| `fluentd` | Forwards logs to Fluentd |
| `awslogs` | Sends logs to Amazon CloudWatch Logs |
| `gcplogs` | Sends logs to Google Cloud Logging |
| `splunk` | Sends logs to Splunk HTTP Event Collector |
| `none` | Disables log collection for the container |

**Important current behaviour:** Docker's default `json-file` driver does not automatically rotate logs unless you configure rotation options. Unbounded logs can consume host disk space. Docker's `local` driver performs rotation by default and is a sensible option to evaluate for local Docker Engine workloads. Follow your platform's logging standard in managed environments.

Configure a single container:

```bash
docker run -d --name api \
  --log-driver local \
  --log-opt max-size=10m \
  --log-opt max-file=3 \
  my-api:1.0
```

Or configure daemon defaults in `daemon.json` (Linux example):

```json
{
  "log-driver": "local",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}
```

Daemon logging defaults affect newly created containers. Existing containers retain the logging configuration they were created with; recreate them to apply changed settings. Do not edit Docker's internal log files directly with external tools.

## 15.4 Health checks

A Docker health check runs a command inside the container at configured intervals and marks the container as `starting`, `healthy`, or `unhealthy` based on the results.

Example Dockerfile instruction:

```dockerfile
HEALTHCHECK --interval=30s --timeout=5s --start-period=20s --retries=3 \
  CMD curl -fsS http://127.0.0.1:8080/actuator/health || exit 1
```

This example assumes that `curl` exists in the final image and that Spring Boot Actuator is installed and exposes the health endpoint. If either assumption is false, the check will fail. Avoid adding a large debugging toolchain to a production image solely for a health check; choose an available, minimal command or a platform-specific probe.

Inspect health:

```bash
docker ps
docker inspect --format='{{.State.Health.Status}}' my-app
```

A health check reports status; it does not by itself restart an unhealthy container. A restart policy responds to process exit, not every unhealthy state. Compose can use health status for startup dependencies, but the application still needs recovery logic.

## 15.5 CPU and memory resource constraints

Without explicit limits, a container may use resources up to what the host/kernel allows. Set limits based on measured load and operational requirements rather than guessing.

```bash
docker run -d --name api \
  --memory=512m \
  --cpus=1.5 \
  my-api:1.0
```

- `--memory` constrains memory usage.
- `--cpus` sets a CPU quota expressed as a number of CPUs.
- A container that exceeds its memory limit may be terminated by the kernel's OOM handling.
- Very low limits can cause slow requests, garbage collection pressure, or repeated failures.

Inspect runtime usage with `docker stats`. The configured limit is not the same as actual consumption.

## 15.6 Monitoring ecosystem (conceptual)

Docker itself provides basic inspection and resource commands. Larger environments commonly add external tools:

| Tool/category | Role |
|---|---|
| Prometheus | Scrapes and stores time-series metrics |
| Grafana | Dashboards and visualisation for metrics/logs/traces from supported data sources |
| cAdvisor | Collects container resource usage and performance data |
| Loki / ELK / OpenSearch | Centralised log storage and search (specific products differ) |
| OpenTelemetry | Instrumentation and collection standards for metrics, traces, and logs |
| Cloud monitoring | Provider-managed metrics, logs, alerts, and dashboards |

Conceptual data flow:

```text
Application / Containers
  |-- stdout/stderr ----------------> Logging driver / log collector ----> Log search
  |-- metrics endpoint ------------> Prometheus / metrics collector ----> Grafana dashboards
  |-- distributed traces ----------> OpenTelemetry collector -----------> Trace backend
  |-- health endpoint -------------> Docker/orchestrator health checks
```

Prometheus, Grafana, cAdvisor, Loki, and OpenTelemetry are not automatically bundled into Docker Engine. They are separate components that must be installed and configured.

## 15.7 Practical monitoring checklist

- [ ] Application logs are visible through `docker logs` or an approved central logging system.
- [ ] Log rotation/retention is configured so logs cannot fill the host disk.
- [ ] CPU and memory usage are observed under realistic load.
- [ ] Resource limits are set where required.
- [ ] Health checks test meaningful application readiness/health, not merely that a process exists.
- [ ] Alerts exist for repeated restarts, unhealthy status, resource pressure, and service errors.
- [ ] Database and application metrics are monitored separately.
- [ ] Logs do not expose credentials, access tokens, or sensitive personal data.

---

# 16. Kubernetes introduction: what comes after Docker?

This is an introductory module, not a full Kubernetes administrator course. The goal is to understand the objects and workflow well enough to explain how a Docker-built image is deployed and managed by Kubernetes.

## 16.1 Why Kubernetes exists

Running one or two containers on one machine is manageable with Docker commands or Compose. Larger deployments may involve many services, machines, replicas, health checks, rolling updates, service discovery, and failure recovery.

Kubernetes is a container orchestration platform. You describe the desired state (for example, three API replicas), and Kubernetes controllers continually work to make the actual cluster state match that desired state.

Typical capabilities include scheduling workloads onto nodes, restarting/replacing failed containers, scaling replicas, service discovery, rolling updates, and configuration/secret management.

## 16.2 Cluster, control plane, and nodes

A Kubernetes cluster contains a **control plane** and one or more **worker nodes**.

- **Cluster:** The complete Kubernetes environment.
- **Control plane:** Makes cluster-level decisions and manages the desired state.
- **Node:** A machine (physical or virtual) that runs Pods.
- **Pod:** The smallest deployable Kubernetes workload unit; it can contain one or more tightly coupled containers sharing network identity and declared storage.

Core components:

| Component | Responsibility |
|---|---|
| `kube-apiserver` | Exposes the Kubernetes API; clients and components communicate through it |
| `etcd` | Consistent key-value store holding Kubernetes cluster data |
| `kube-scheduler` | Assigns newly created Pods to suitable nodes |
| `kube-controller-manager` | Runs controllers that reconcile desired and actual state |
| `kubelet` | Node agent that ensures the Pod containers are running as specified |
| Container runtime | Runs containers on the node; examples include `containerd` and CRI-O |
| `kube-proxy` | Implements Service networking behaviour on many clusters; some network implementations provide equivalent functionality |

## 16.3 Important workload objects

### Pod

A Pod wraps one or more containers that are scheduled together. Containers in the same Pod share the Pod network namespace and can communicate over `localhost`. Most application workloads use one main application container per Pod; sidecars are used when a tightly coupled helper is needed.

### ReplicaSet

A ReplicaSet maintains a requested number of equivalent Pods. You usually create/manage ReplicaSets indirectly through a Deployment rather than writing a ReplicaSet directly.

### Deployment

A Deployment manages stateless application Pods through ReplicaSets. It supports declarative updates, scaling, and rollout/rollback operations.

### Service

Pods are replaceable and their IP addresses can change. A Service provides a stable network endpoint and routes traffic to matching ready Pods.

| Service type | Meaning |
|---|---|
| `ClusterIP` | Internal cluster address; default Service type |
| `NodePort` | Exposes the Service on a port on each node |
| `LoadBalancer` | Requests an external load balancer where the cluster/cloud integration supports it |
| `ExternalName` | Maps a Service name to an external DNS name |

An Ingress or Gateway API implementation can provide HTTP(S) routing into the cluster; it requires a suitable controller/implementation.

### ConfigMap and Secret

- **ConfigMap:** Stores non-confidential configuration separately from the image.
- **Secret:** Stores sensitive configuration such as tokens or passwords.

Kubernetes Secret values are base64-encoded in manifests/API representation; base64 is not encryption. Use RBAC restrictions and configure encryption at rest and an appropriate external secret-management strategy where required. Do not commit real secrets to Git.

### Namespace

A Namespace provides a logical scope for namespaced resources, often used to separate teams, applications, or environments within a cluster. It is not a strong security boundary by itself.

## 16.4 Probes and resource settings

Kubernetes has three important probe types:

- **Startup probe:** Gives a slow-starting application time to initialize before liveness/readiness checks take over.
- **Readiness probe:** Determines whether a Pod should receive Service traffic.
- **Liveness probe:** Determines whether a container should be restarted because it is stuck or unhealthy.

Resource settings:

- **Requests:** Amount of CPU/memory the scheduler uses when placing a Pod.
- **Limits:** Maximum CPU/memory the container is allowed to consume, subject to Kubernetes/runtime enforcement.

A readiness check failing normally removes the Pod from ready Service endpoints; a liveness failure can cause a container restart. Choose probes that reflect actual application behaviour and avoid making them so aggressive that normal startup or temporary load causes restart loops.

## 16.5 Docker vs Kubernetes — the correct relationship

| Docker | Kubernetes |
|---|---|
| Commonly used to build images and run containers locally/on a host | Orchestrates containerized workloads across a cluster |
| Dockerfile describes how to build an image | Kubernetes manifests describe desired workload/network/configuration state |
| `docker run` starts a container | A Deployment/Pod specification asks Kubernetes to run replicas |
| `docker compose` defines a multi-container application | Kubernetes uses Pods, Deployments, Services, ConfigMaps, Secrets, and other API objects |

**Important runtime clarification:** Kubernetes does not require Docker Engine to run containers on cluster nodes. Kubernetes uses the Container Runtime Interface (CRI); common runtimes include `containerd` and CRI-O. Kubernetes removed its built-in `dockershim` integration in version 1.24. You can still use Docker to build images; OCI-compatible images can be run by supported Kubernetes container runtimes.

## 16.6 Deploy a Spring Boot image to Kubernetes (minimal example)

First build and push an application image to a registry that the cluster can access:

```bash
docker build -t YOUR_DOCKERHUB_USERNAME/uniqueverse-api:1.0 .
docker push YOUR_DOCKERHUB_USERNAME/uniqueverse-api:1.0
```

Create `deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: uniqueverse-api
spec:
  replicas: 2
  selector:
    matchLabels:
      app: uniqueverse-api
  template:
    metadata:
      labels:
        app: uniqueverse-api
    spec:
      containers:
        - name: api
          image: YOUR_DOCKERHUB_USERNAME/uniqueverse-api:1.0
          ports:
            - name: http
              containerPort: 8080
          resources:
            requests:
              cpu: "100m"
              memory: "256Mi"
            limits:
              cpu: "500m"
              memory: "512Mi"
          readinessProbe:
            httpGet:
              path: /actuator/health/readiness
              port: http
            initialDelaySeconds: 10
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /actuator/health/liveness
              port: http
            initialDelaySeconds: 30
            periodSeconds: 10
```

The probe paths assume Spring Boot Actuator health probes are configured and exposed. Adjust them to match your application's health endpoints and security setup. The manifest is a learning example, not a complete production deployment; it omits external secret management, ingress, persistence, autoscaling, policy, and high-availability settings.

Create `service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: uniqueverse-api
spec:
  selector:
    app: uniqueverse-api
  ports:
    - name: http
      port: 80
      targetPort: http
  type: ClusterIP
```

Apply and inspect:

```bash
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml

kubectl get nodes
kubectl get deployments
kubectl get pods -o wide
kubectl get services
kubectl describe deployment uniqueverse-api
kubectl logs deployment/uniqueverse-api
```

For a local test, forward a local port to the Service:

```bash
kubectl port-forward service/uniqueverse-api 8080:80
```

Then test `http://localhost:8080` in a browser or with an HTTP client. Stop port-forwarding with `Ctrl+C`.

## 16.7 Essential `kubectl` commands

```bash
# Inspect cluster and resources
kubectl cluster-info
kubectl get nodes
kubectl get pods
kubectl get pods -o wide
kubectl get deployments
kubectl get services
kubectl get all

# Troubleshoot
kubectl describe pod <pod-name>
kubectl logs <pod-name>
kubectl logs <pod-name> --previous
kubectl exec -it <pod-name> -- sh
kubectl get events --sort-by=.metadata.creationTimestamp

# Change workload state
kubectl scale deployment/uniqueverse-api --replicas=3
kubectl rollout status deployment/uniqueverse-api
kubectl rollout history deployment/uniqueverse-api
kubectl rollout undo deployment/uniqueverse-api

# Test locally and clean up
kubectl port-forward service/uniqueverse-api 8080:80
kubectl delete -f service.yaml
kubectl delete -f deployment.yaml
```

Use `kubectl describe` and `kubectl get events` when a Pod is stuck. Common states include `Pending` (scheduling or resource issue), `ImagePullBackOff` (image name/auth/network issue), and `CrashLoopBackOff` (the container repeatedly starts and exits).

## 16.8 Kubernetes learning scope after this Docker course

For an introductory course, understand the objects above and be able to deploy, expose, scale, inspect, and update a simple application. A full Kubernetes learning path would additionally cover persistent volumes/claims, StatefulSets, DaemonSets, Jobs/CronJobs, Ingress/Gateway, RBAC, NetworkPolicies, Helm, autoscaling, cluster upgrades, and production operations.

---

# 17. Practical projects: apply the complete Docker workflow

These projects are designed as implementation exercises. Build them in order. They deliberately reuse the same concepts so that networking, storage, Compose, image building, registry workflows, and troubleshooting become connected rather than isolated facts.

## Project 1 — Three-tier Spring Boot application with Docker Compose

### Goal

Containerize a small three-tier application:

1. **Presentation/web tier:** Nginx serves a static frontend and reverse-proxies `/api` requests.
2. **Application tier:** Spring Boot exposes REST endpoints.
3. **Data tier:** MySQL stores persistent application data.

```mermaid
flowchart TD
    U[Browser] -->|localhost:8088| N[Nginx container]
    N -->|/api requests over frontend network| A[Spring Boot API container]
    A -->|JDBC over backend network| DB[(MySQL container)]
    DB --> V[(Named volume: mysql_data)]
```

### Suggested folder structure

```text
uniqueverse-docker/
├── backend/
│   ├── src/
│   ├── pom.xml
│   └── Dockerfile
├── frontend/
│   └── index.html
├── nginx/
│   └── default.conf
├── compose.yaml
├── .env.example
└── .dockerignore
```

### Step 1 — Backend Dockerfile

`backend/Dockerfile`:

```dockerfile
# Build stage
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /workspace
COPY pom.xml .
RUN mvn -B dependency:go-offline
COPY src ./src
RUN mvn -B -DskipTests package

# Runtime stage
FROM eclipse-temurin:21-jre
WORKDIR /app
RUN groupadd --system app && useradd --system --gid app app
COPY --from=build /workspace/target/*.jar /app/app.jar
EXPOSE 8080
USER app
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
```

The `-DskipTests` flag keeps this teaching build short; a real CI pipeline must run the tests before publishing/promoting the image. Ensure the Spring Boot project includes the MySQL JDBC driver and any required Spring Data dependencies.

### Step 2 — Spring Boot datasource configuration

`backend/src/main/resources/application.yml`:

```yaml
spring:
  datasource:
    url: ${SPRING_DATASOURCE_URL}
    username: ${SPRING_DATASOURCE_USERNAME}
    password: ${SPRING_DATASOURCE_PASSWORD}
  jpa:
    hibernate:
      ddl-auto: update # local learning only; use managed migrations in production

server:
  port: 8080
```

The database hostname is `mysql`, the Compose service name. Do not use `localhost` from inside the API container to reach the database.

For a quick smoke test, expose a simple API route such as `GET /api/health` that returns a small JSON response. Replace it with a real application endpoint when integrating your existing Spring Boot project.

Example controller (`backend/src/main/java/.../HealthController.java`; place it under your application's component-scan package):

```java
import java.util.Map;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/api")
public class HealthController {
    @GetMapping("/health")
    public Map<String, String> health() {
        return Map.of("status", "UP", "service", "uniqueverse-api");
    }
}
```

### Step 3 — Nginx reverse-proxy configuration

`nginx/default.conf`:

```nginx
server {
    listen 80;
    server_name _;

    root /usr/share/nginx/html;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    location /api/ {
        proxy_pass http://api:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

There is intentionally no trailing slash after `8080` in `proxy_pass`; this preserves the `/api/...` URI path. The backend's controller route should therefore include `/api`.

### Step 4 — Minimal frontend

`frontend/index.html`:

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>UniqueVerse Docker Lab</title>
</head>
<body>
  <h1>UniqueVerse Docker Lab</h1>
  <button id="check">Check API</button>
  <pre id="result">Click the button to call the API.</pre>
  <script>
    document.getElementById('check').addEventListener('click', async () => {
      const output = document.getElementById('result');
      try {
        const response = await fetch('/api/health');
        output.textContent = await response.text();
      } catch (error) {
        output.textContent = `Request failed: ${error}`;
      }
    });
  </script>
</body>
</html>
```

### Step 5 — Environment file

`.env.example`:

```dotenv
MYSQL_DATABASE=uniqueverse
MYSQL_USER=uniqueverse
MYSQL_PASSWORD=change-this-local-password
MYSQL_ROOT_PASSWORD=change-this-local-root-password
```

Copy it to `.env` and replace the placeholders. Do not commit `.env`.

### Step 6 — Compose file

`compose.yaml`:

```yaml
services:
  nginx:
    image: nginx:stable-alpine
    ports:
      - "8088:80"
    volumes:
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro
      - ./frontend:/usr/share/nginx/html:ro
    depends_on:
      - api
    networks:
      - frontend

  api:
    build:
      context: ./backend
    image: uniqueverse-api:local
    environment:
      SPRING_DATASOURCE_URL: jdbc:mysql://mysql:3306/${MYSQL_DATABASE:-uniqueverse}?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC
      SPRING_DATASOURCE_USERNAME: ${MYSQL_USER:-uniqueverse}
      SPRING_DATASOURCE_PASSWORD: ${MYSQL_PASSWORD:?Set MYSQL_PASSWORD in .env}
    depends_on:
      mysql:
        condition: service_healthy
    networks:
      - frontend
      - backend
    restart: unless-stopped

  mysql:
    image: mysql:8.4
    environment:
      MYSQL_DATABASE: ${MYSQL_DATABASE:-uniqueverse}
      MYSQL_USER: ${MYSQL_USER:-uniqueverse}
      MYSQL_PASSWORD: ${MYSQL_PASSWORD:?Set MYSQL_PASSWORD in .env}
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD:?Set MYSQL_ROOT_PASSWORD in .env}
    volumes:
      - mysql_data:/var/lib/mysql
    healthcheck:
      test: ["CMD-SHELL", "mysqladmin ping -h 127.0.0.1 -uroot -p\"$$MYSQL_ROOT_PASSWORD\" --silent"]
      interval: 10s
      timeout: 5s
      retries: 10
      start_period: 30s
    networks:
      - backend
    restart: unless-stopped

networks:
  frontend:
  backend:
    internal: true

volumes:
  mysql_data:
```

**Architecture observations:**

- The browser reaches Nginx at `localhost:8088`.
- Nginx reaches the API using the Compose service name `api` on the `frontend` network.
- The API reaches MySQL using `mysql:3306` on the `backend` network.
- MySQL is not published to the host and is not attached to the frontend network.
- MySQL data is stored in the named volume `mysql_data`.
- The API waits for MySQL's health check during initial startup; it still needs sensible retry behaviour if the database becomes unavailable later.

### Step 7 — Build, run, and verify

From the project root:

```bash
# Create local env file (PowerShell)
Copy-Item .env.example .env

# Validate the resolved Compose configuration
docker compose config

# Build and start the stack
docker compose up --build -d

# Check status and health
docker compose ps

# Inspect logs
docker compose logs -f mysql
docker compose logs -f api
docker compose logs -f nginx
```

Open `http://localhost:8088`. Click **Check API**. Then test the backend route directly through Nginx:

```bash
curl http://localhost:8088/api/health
```

If the backend route returns a response, the browser → Nginx → Spring Boot path is working. Test database persistence by writing a record through a real application endpoint, recreating the MySQL container, and confirming the record remains.

### Step 8 — Lifecycle and persistence tests

```bash
# Stop containers but retain the named volume
docker compose down

# Start again; MySQL data should remain
docker compose up -d

# Destructive: also deletes the declared named volume
docker compose down -v
```

Do not run `down -v` until you intentionally want to erase the local database data.

### What this project teaches

- Multi-stage Spring Boot image build.
- Nginx as a reverse proxy.
- Three-tier application architecture.
- Multiple Compose services.
- Custom network segmentation.
- Service-name DNS.
- Environment-variable configuration.
- Database health checks and startup dependencies.
- Named volume persistence.
- Container logs and troubleshooting.

---

## Project 2 — Deploy a PHP web application with Nginx and MySQL

This project isolates the web-server/database deployment concepts that commonly appear in Docker courses. PHP-FPM is the application runtime between Nginx and MySQL.

### Architecture

```mermaid
flowchart TD
    B[Browser] -->|localhost:8090| N[Nginx]
    N -->|FastCGI on app-net| P[PHP-FPM application]
    P -->|MySQL protocol| DB[(MySQL)]
    DB --> V[(mysql_data volume)]
```

### Folder structure

```text
nginx-mysql-lab/
├── app/
│   ├── Dockerfile
│   └── index.php
├── nginx/
│   └── default.conf
├── db/
│   └── init.sql
├── compose.yaml
└── .env
```

### Step 1 — PHP Dockerfile

`app/Dockerfile`:

```dockerfile
FROM php:8.3-fpm-alpine
RUN docker-php-ext-install pdo_mysql
WORKDIR /var/www/html
COPY index.php /var/www/html/index.php
```

### Step 2 — PHP application

`app/index.php`:

```php
<?php
$host = getenv('DB_HOST') ?: 'db';
$name = getenv('DB_NAME') ?: 'webapp';
$user = getenv('DB_USER') ?: 'webuser';
$password = getenv('DB_PASSWORD') ?: '';

try {
    $pdo = new PDO(
        "mysql:host={$host};dbname={$name};charset=utf8mb4",
        $user,
        $password,
        [PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION]
    );

    $pdo->exec(
        "INSERT INTO page_counter (id, views) VALUES (1, 1)
         ON DUPLICATE KEY UPDATE views = views + 1"
    );

    $views = $pdo->query(
        "SELECT views FROM page_counter WHERE id = 1"
    )->fetchColumn();

    echo '<h1>Nginx + PHP-FPM + MySQL</h1>';
    echo '<p>Database connection successful.</p>';
    echo '<p>Page views: ' . htmlspecialchars((string) $views) . '</p>';
} catch (Throwable $e) {
    http_response_code(500);
    echo 'Application error. Check the PHP container logs.';
    error_log($e->getMessage());
}
```

### Step 3 — Database initialisation script

`db/init.sql`:

```sql
CREATE TABLE IF NOT EXISTS page_counter (
    id INT PRIMARY KEY,
    views BIGINT NOT NULL DEFAULT 0
);

INSERT INTO page_counter (id, views)
VALUES (1, 0)
ON DUPLICATE KEY UPDATE id = id;
```

The official MySQL image runs scripts mounted under `/docker-entrypoint-initdb.d` when it initialises a new, empty data directory. These scripts do not rerun on every restart when the database volume already contains data.

### Step 4 — Nginx configuration

`nginx/default.conf`:

```nginx
server {
    listen 80;
    server_name _;
    root /var/www/html;
    index index.php index.html;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        try_files $uri =404;
        include fastcgi_params;
        fastcgi_pass app:9000;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    }

    location ~ /\. {
        deny all;
    }
}
```

### Step 5 — Environment variables

`.env`:

```dotenv
MYSQL_DATABASE=webapp
MYSQL_USER=webuser
MYSQL_PASSWORD=change-this-local-password
MYSQL_ROOT_PASSWORD=change-this-local-root-password
```

Use only local placeholder credentials. Do not commit this `.env` file.

### Step 6 — Compose file

`compose.yaml`:

```yaml
services:
  nginx:
    image: nginx:stable-alpine
    ports:
      - "8090:80"
    volumes:
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro
      - ./app/index.php:/var/www/html/index.php:ro
    depends_on:
      - app
    networks:
      - web

  app:
    build: ./app
    environment:
      DB_HOST: db
      DB_NAME: ${MYSQL_DATABASE:-webapp}
      DB_USER: ${MYSQL_USER:-webuser}
      DB_PASSWORD: ${MYSQL_PASSWORD:?Set MYSQL_PASSWORD in .env}
    depends_on:
      db:
        condition: service_healthy
    networks:
      - web
      - data

  db:
    image: mysql:8.4
    environment:
      MYSQL_DATABASE: ${MYSQL_DATABASE:-webapp}
      MYSQL_USER: ${MYSQL_USER:-webuser}
      MYSQL_PASSWORD: ${MYSQL_PASSWORD:?Set MYSQL_PASSWORD in .env}
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD:?Set MYSQL_ROOT_PASSWORD in .env}
    volumes:
      - mysql_data:/var/lib/mysql
      - ./db/init.sql:/docker-entrypoint-initdb.d/01-init.sql:ro
    healthcheck:
      test: ["CMD-SHELL", "mysqladmin ping -h 127.0.0.1 -uroot -p\"$$MYSQL_ROOT_PASSWORD\" --silent"]
      interval: 10s
      timeout: 5s
      retries: 10
      start_period: 30s
    networks:
      - data

networks:
  web:
  data:
    internal: true

volumes:
  mysql_data:
```

### Step 7 — Run and test

```bash
docker compose config
docker compose up --build -d
docker compose ps
docker compose logs -f db
docker compose logs -f app
```

Open `http://localhost:8090` and refresh the page. The page-view count should increment because PHP updates the MySQL record.

### Step 8 — Verify persistence

```bash
docker compose down
docker compose up -d
```

Refresh the page. The view count should continue from the previous value because `mysql_data` is retained.

To reset the lab database completely:

```bash
docker compose down -v
docker compose up --build -d
```

This removes the MySQL volume and causes the initialisation SQL to run again. It is destructive.

### Troubleshooting this project

| Symptom | What to inspect |
|---|---|
| Nginx returns `502 Bad Gateway` | PHP-FPM service name/port, `app` logs, Compose network membership |
| PHP says it cannot connect to MySQL | `DB_HOST=db`, database health, credentials, database name, `data` network |
| PHP reports `could not find driver` | Confirm `pdo_mysql` was installed in the PHP image; rebuild with `docker compose build --no-cache app` |
| Nginx returns 404 for PHP | Nginx root, mounted file path, `SCRIPT_FILENAME`, route handling |
| SQL init changes do not appear | The volume may already have been initialised; back up needed data, then deliberately reset the volume for a fresh lab |
| Changes to PHP source are not visible | Rebuild the app image or confirm the bind mount points to the intended folder |

### What this project teaches

- Nginx web-server configuration.
- FastCGI communication between Nginx and PHP-FPM.
- Application-to-database communication.
- Compose networks and service DNS.
- MySQL initialisation scripts.
- Database persistence with a named volume.
- Health checks and startup sequencing.
- Layered troubleshooting from browser → proxy → app → database.

---

## Project completion checklist

- [ ] I can explain every service in each Compose file.
- [ ] I can explain why service names are used instead of `localhost`.
- [ ] I can identify which ports are published to the host and which are internal only.
- [ ] I can explain why the database uses a named volume.
- [ ] I can stop and recreate containers without losing database data.
- [ ] I can read logs from each service and identify the failing layer.
- [ ] I can build an image locally and push it to a registry.
- [ ] I can explain how the same image could be deployed to a Kubernetes Deployment.

---

# 18. Interview Q&A

## Fundamentals

### Q1. What is Docker?

Docker is a platform for building, distributing and running applications in containers. It packages the application and its user-space dependencies into an image, then runs that image as an isolated process on a host.

### Q2. What problem does Docker solve?

It reduces environment inconsistency. Instead of relying on each machine having the same runtime and dependencies installed, teams build an image containing the required application environment and run that artifact across compatible environments.

### Q3. What is containerization?

Containerization is OS-level virtualization. Applications run in isolated environments while sharing the host kernel. Isolation is provided using kernel capabilities such as namespaces and control groups, along with filesystem and network configuration.

### Q4. Is a Docker container a lightweight VM?

That phrase is a rough analogy, not the correct technical definition. A container is an isolated process environment that shares the host kernel. A VM virtualizes hardware and runs its own guest OS kernel.

### Q5. What is the difference between an image and a container?

An image is the read-only template; a container is a runnable instance of that image with runtime configuration and a writable layer. One image can be used to create many containers.

### Q6. What happens when a container is stopped?

The container process is no longer running, but the container object still exists. It can be started again. Its image also remains a separate object.

### Q7. What happens to files when a container is removed?

Files stored only in the container writable layer are removed with the container. Files stored in a separately mounted named volume or bind-mounted host path can remain, subject to that storage's lifecycle and cleanup rules.

### Q8. What is a Docker registry?

A registry stores and distributes Docker images. Docker Hub is a public registry; organisations can also use private registries such as Amazon ECR or a company-hosted registry.

### Q9. What is the difference between a registry and a repository?

A registry is the service that stores images. A repository is a named collection of related images inside that registry. Tags identify versions or variants within a repository.

### Q10. What is a Docker tag? Is `latest` always the newest image?

A tag is a human-readable label that points to an image. `latest` is just a tag name; it is not a guarantee that the image is the newest or safest. Release pipelines should use controlled version tags and record the digest.

## Architecture

### Q11. Explain Docker architecture.

The Docker CLI sends API requests to the Docker daemon. The daemon manages images, containers, networks and volumes on the Docker host. Images are pulled from or pushed to a registry. Modern Engine internals use components such as containerd and an OCI runtime to start containers.

### Q12. What is the Docker daemon?

`dockerd` is the background service that listens for Docker API requests and manages Docker objects and operations such as image builds, container lifecycle, network and volume management.

### Q13. What is the Docker client?

The Docker CLI is the client used to issue commands. It sends requests to the daemon; it does not independently perform all container lifecycle operations.

### Q14. Can a Docker client communicate with a remote daemon?

Yes. The client and daemon do not have to run on the same machine. They communicate through the Docker API over supported local or network transports. Remote daemon access must be secured.

## Dockerfile and image building

### Q15. What is a Dockerfile?

A Dockerfile is a text file containing ordered instructions that Docker uses to build an image. It makes the image build repeatable and reviewable.

### Q16. What is the purpose of `FROM`?

`FROM` selects the base image for a build stage. It can appear multiple times to create multiple stages in a multi-stage build.

### Q17. What is the difference between `RUN` and `CMD`?

`RUN` executes during image build and its filesystem changes become part of an image layer. `CMD` defines the default command or arguments used when a container starts.

### Q18. What is the difference between `CMD` and `ENTRYPOINT`?

`ENTRYPOINT` defines the main executable. `CMD` provides a default command or default arguments. A common pattern is an exec-form `ENTRYPOINT` plus `CMD` for default arguments that an operator may override.

### Q19. What is the difference between `COPY` and `ADD`?

`COPY` performs straightforward file copying from the build context or another stage. `ADD` has additional behaviour such as local archive extraction and remote/Git sources. Use `COPY` by default unless the extra behaviour is required.

### Q20. What is `WORKDIR`?

It sets the working directory for subsequent Dockerfile instructions such as `RUN`, `COPY`, `CMD` and `ENTRYPOINT`. It avoids repeatedly writing absolute paths and makes the Dockerfile easier to read.

### Q21. What is the difference between `ARG` and `ENV`?

`ARG` is for build-time parameters. `ENV` defines environment variables that persist into the resulting image/container environment. Neither should be treated as a secure secret store.

### Q22. Does `EXPOSE` publish a port?

No. `EXPOSE` documents the port the application listens on inside the container. `-p` or `--publish` creates a host-to-container port mapping.

### Q23. What is a Docker image layer?

A layer is a filesystem change produced by an image build step. Layers can be cached and reused. A container adds its own writable layer above the image's read-only layers.

### Q24. Why use multi-stage builds?

They separate build tools from the runtime image. The final image can include only the application artifact and runtime dependencies, reducing image size and unnecessary attack surface.

### Q25. What is `.dockerignore`?

It excludes unnecessary files from the build context. It can reduce build time and prevent accidental copying of local files, build output and secrets into an image.

## Containers, storage and operations

### Q26. What is the difference between `docker run` and `docker start`?

`docker run` creates a new container from an image and starts it. `docker start` starts an existing stopped container.

### Q27. What is the difference between `docker exec` and `docker attach`?

`docker exec` starts a new process in a running container, such as a diagnostic shell. `docker attach` connects to the standard streams of the existing main process.

### Q28. What is a Docker volume?

A volume is Docker-managed storage that exists outside an individual container's writable-layer lifecycle. It is commonly used for data that must survive container replacement.

### Q29. What is the difference between a volume and a bind mount?

A volume is managed by Docker and is usually preferred for persistent container data. A bind mount maps a specific host path into the container and is useful when the host and container need to access the same files, especially during development.

### Q30. Can multiple containers use the same volume?

Yes. A volume can be mounted into multiple containers. But shared storage does not provide file locking or application-level consistency automatically; concurrent writers must be designed safely.

### Q31. Does deleting a container delete its named volume?

Not normally. A named volume exists separately and remains until explicitly removed or removed by an applicable cleanup operation. Be careful with Compose's `down -v` and volume prune commands.

### Q32. Does Docker provide database backups automatically?

No. Volumes provide persistence, not a backup strategy. Production systems need scheduled backups, retention, encryption, off-host copies and tested restores.

### Q33. What is `docker compose`?

Docker Compose is a tool for defining and managing multi-container applications in a YAML file. It is useful for local development and testing, for example starting an API, PostgreSQL and Redis together.

### Q34. How do containers communicate in Docker Compose?

Compose connects services to an application network. A service can usually reach another service by its Compose service name, such as `postgres:5432`. `localhost` inside one container refers to that same container.

### Q35. What is a restart policy?

A restart policy tells Docker when to restart a container after it exits. Common choices include `no`, `on-failure`, `always` and `unless-stopped`. It is not the same as high availability or multi-host orchestration.

## Production and scenario questions

### Q36. How would you Dockerize a Spring Boot application?

Create a Dockerfile, choose a JDK/build image, build the JAR, copy it into a smaller runtime image, create a non-root user, expose the application port as metadata, and use an exec-form Java `ENTRYPOINT`. Build and test the image, then run it with environment-specific configuration injected at runtime.

### Q37. Your Spring Boot container can’t connect to PostgreSQL. What would you check?

1. Confirm both services are on the same Docker network.
2. Use the Compose service name (`postgres`) rather than `localhost` in the JDBC URL.
3. Confirm PostgreSQL is healthy and listening on port 5432.
4. Check username, password, database name and environment-variable resolution.
5. Inspect logs with `docker compose logs api` and `docker compose logs postgres`.
6. Check application retry/connection-pool settings and ensure startup order is not being mistaken for permanent readiness.

### Q38. A container is running, but the API is unavailable. What would you investigate?

Check whether the application process is listening on the expected interface and container port; inspect logs; confirm the host-to-container `-p` mapping; check host firewall/security group rules; inspect the network; and verify that the application has completed startup. A running container only means its primary process is running, not that the API is healthy.

### Q39. How would you avoid losing PostgreSQL data when redeploying the container?

Mount the PostgreSQL data directory to persistent storage, typically a named volume for local Docker development. In production, prefer a managed database or a deliberately designed persistent-storage and backup solution. Never rely only on the container writable layer.

### Q40. How would you keep secrets out of a Docker image?

Do not hardcode credentials in the Dockerfile, source code or image environment. Inject them at runtime through a secret manager or platform-supported secret mechanism. For build-time secrets, use BuildKit secret mounts rather than `ARG` or `ENV`.

### Q41. How would you make a Docker image more production-ready?

Use a trusted and maintained base image, pin/update it deliberately, use multi-stage builds, keep the image minimal, add `.dockerignore`, run as non-root, avoid embedded secrets, scan for vulnerabilities, use exec-form `ENTRYPOINT`, and record image tags/digests.

### Q42. Why should logs normally go to stdout/stderr?

Container platforms can collect and aggregate standard output/error. Writing logs only to an internal container file makes collection, persistence, rotation and troubleshooting harder unless a deliberate log-volume/agent design exists.

### Q43. What happens if the application inside a container crashes?

The primary process exits and the container stops. Docker's configured restart policy may start it again. An orchestrator may additionally reschedule or replace the workload. The application should still log the failure and expose health/readiness signals.

### Q44. Can Docker containers use unlimited resources?

By default, a container may use resources up to what the host and kernel allow. Production deployments should set appropriate CPU/memory constraints at the Docker or orchestration layer and monitor actual usage.

### Q45. Is Docker the same as Kubernetes?

No. Docker is commonly used to build and run container images. Kubernetes is an orchestration platform for deploying and managing containerized workloads across a cluster. They solve related but different problems.

---

### Docker networking

### Q46. What is the difference between the default bridge and a user-defined bridge network?

Both connect containers on one Docker host. A user-defined bridge provides automatic DNS resolution by container name/alias and gives a cleaner isolation boundary for an application. The default bridge is mainly a legacy/default network and does not provide the same name-based discovery behaviour.

### Q47. Why should an API container connect to `mysql:3306` instead of `localhost:3306`?

Inside a container, `localhost` refers to that container's own network namespace. The API must use the database service/container name on a network shared by both containers. In Compose, the service name `mysql` is resolvable through the project network.

### Q48. What is the difference between `EXPOSE`, `-p`, and `-P`?

`EXPOSE` documents a port in image metadata. `-p HOST:CONTAINER` publishes a specific host-to-container port mapping. `-P` publishes ports declared as exposed to dynamically assigned host ports. `EXPOSE` alone does not publish a host port.

### Q49. When would you use the host or none network driver?

Host networking removes the normal network isolation between the container and host; it is useful only when the workload specifically needs host-network behaviour. The none driver gives the container no normal external network connectivity and is used for isolated workloads. Both are special cases; bridge is the normal starting point for local applications.

### Q50. What is an overlay network?

An overlay network connects containers/services across multiple Docker hosts. It is associated with Docker Swarm multi-host networking and is not normally needed for a simple single-host Compose stack.

### Docker Compose and registries

### Q51. What is the difference between `docker run` and `docker compose up`?

`docker run` starts an individual container with options supplied on the command line. `docker compose up` reads a Compose model and creates/updates the application's services, networks, and volumes together.

### Q52. Does `depends_on` guarantee that a dependency is ready?

A basic `depends_on` defines startup ordering, not application readiness. A health check plus a `service_healthy` dependency condition can coordinate initial startup. The application still needs retry/reconnection logic for failures that occur after startup.

### Q53. What is the difference between `.env`, `env_file`, and `environment` in Compose?

The project `.env` file is commonly used for variable substitution while Compose parses the YAML. `env_file` loads values into the container environment. `environment` sets container environment variables explicitly and takes precedence over values from `env_file` when the same variable is defined.

### Q54. Explain the Docker Hub push/pull workflow.

Build the image locally, authenticate with `docker login`, tag it using the target repository name (`docker tag local:tag username/repository:tag`), and push it (`docker push`). Another machine authenticates if needed, pulls the same reference (`docker pull`), and runs the downloaded image.

### Q55. Why should production deployments record an image digest?

A tag is a human-readable pointer and may be moved. A digest identifies the exact image manifest/content. Recording the digest improves release traceability, repeatability, and rollback confidence.

### Monitoring and logging

### Q56. What is the difference between logs, metrics, and traces?

Logs are event records, metrics are numerical measurements over time (for example CPU, memory, latency, and request rate), and traces show the path and timing of a request across services. Together they provide observability from different perspectives.

### Q57. Why can Docker logs fill the host disk?

The default `json-file` logging driver does not automatically rotate logs unless rotation options are configured. A noisy container can generate large log files. Configure rotation or evaluate the `local` driver, which provides rotation by default, and centralise logs where appropriate.

### Q58. Does a Docker health check restart an unhealthy container?

No. A health check reports `starting`, `healthy`, or `unhealthy` status. A Docker restart policy generally responds to the container process exiting; it does not automatically restart a process solely because the health status is unhealthy. Use health checks for detection and design an appropriate recovery mechanism.

### Q59. A container is running, but the application is unavailable. What would you inspect?

Check application logs, whether the process is listening on the expected interface/port, health status, port mappings, network membership, service DNS, firewall/security-group rules, dependencies, and startup completion. A running container is not proof that the application is ready to serve traffic.

### Kubernetes fundamentals

### Q60. What is Kubernetes?

Kubernetes is a platform for orchestrating containerized workloads. It schedules Pods onto nodes and reconciles the actual cluster state with the desired state declared through Kubernetes API objects.

### Q61. What is a Pod?

A Pod is the smallest deployable Kubernetes workload unit. It contains one or more tightly coupled containers that are scheduled together and share the Pod's network identity and declared storage.

### Q62. What is the difference between a Deployment and a ReplicaSet?

A ReplicaSet maintains a requested number of matching Pods. A Deployment manages ReplicaSets and provides declarative updates, scaling, rollout history, and rollback for stateless application workloads.

### Q63. Why does Kubernetes need a Service?

Pods are replaceable and their IP addresses can change. A Service provides a stable network endpoint and forwards traffic to matching ready Pods. `ClusterIP` is the default internal type; `NodePort` and `LoadBalancer` expose traffic more broadly.

### Q64. Does Kubernetes run Docker Engine on every node?

No. Kubernetes talks to container runtimes through the Container Runtime Interface (CRI). Common runtimes include containerd and CRI-O. Kubernetes removed its built-in dockershim integration in v1.24, but Docker remains useful for building and testing images that can run on compatible runtimes.

### Q65. What is the difference between ConfigMap and Secret?

A ConfigMap stores non-confidential configuration. A Secret is intended for sensitive values such as credentials or tokens. Base64 encoding in a Secret manifest is not encryption; access controls and encryption-at-rest configuration still matter.

### Q66. What do `ImagePullBackOff` and `CrashLoopBackOff` usually indicate?

`ImagePullBackOff` means Kubernetes repeatedly failed to pull an image; check the image reference, registry access, credentials, and network. `CrashLoopBackOff` means the container repeatedly starts and exits; inspect current/previous logs, events, command/arguments, configuration, dependencies, and resource limits.

# 19. Quick revision sheet

| Concept | One-line memory hook |
|---|---|
| Dockerfile | Recipe used to build an image |
| Image | Read-only, layered application package |
| Container | Runtime instance of an image, with a writable layer |
| Registry | Stores and distributes images |
| Repository | Named collection of related images in a registry |
| Tag | Human-readable image label; may be mutable |
| Digest | Content-addressed identifier for exact image content |
| Docker client | Sends Docker API requests |
| Docker daemon | Manages Docker objects and lifecycle |
| `RUN` | Build-time command |
| `CMD` | Default command/arguments at container start |
| `ENTRYPOINT` | Main executable for the container |
| `COPY` | Straightforward file copy |
| `ADD` | Copy with extra behaviours; use intentionally |
| `EXPOSE` | Documents a container port |
| `-p` | Publishes a host-to-container port mapping |
| `ARG` | Build-time variable |
| `ENV` | Runtime environment variable stored in image config |
| Volume | Docker-managed persistent storage |
| Bind mount | Host path mounted into a container |
| tmpfs | Temporary memory-backed mount |
| `docker exec` | Starts a new process in a running container |
| `docker attach` | Attaches to the main process streams |
| Compose | Defines and manages a multi-container app |
| Multi-stage build | Build in one stage; copy only runtime artifacts into the final stage |
| User-defined bridge | Single-host network with container-name DNS and application isolation |
| Overlay network | Multi-host Docker Swarm network |
| `docker network inspect` | Shows network membership and configuration |
| `docker compose config` | Validates/renders the resolved Compose configuration |
| Logging driver | Controls where/how Docker routes container stdout/stderr |
| `docker stats` | Live container resource usage |
| Health check | Reports whether a configured container check succeeds |
| Kubernetes Pod | Smallest deployable workload unit |
| Kubernetes Deployment | Manages stateless Pods/ReplicaSets and rollouts |
| Kubernetes Service | Stable network endpoint for a set of Pods |
| ConfigMap | Non-confidential Kubernetes configuration |
| Secret | Kubernetes object intended for sensitive configuration; base64 is not encryption |

## Commands to memorise

```bash
# Images
docker images
docker search nginx
docker pull nginx:stable
docker build -t my-app:1.0 .
docker push my-registry/my-app:1.0

# Containers
docker run -d --name my-app -p 8080:8080 my-app:1.0
docker ps
docker ps -a
docker logs -f my-app
docker exec -it my-app sh
docker inspect my-app
docker stop my-app
docker start my-app
docker rm my-app

# Volumes
docker volume create app-data
docker volume ls
docker volume inspect app-data
docker volume rm app-data
docker volume prune

# Networking
docker network ls
docker network create app-net
docker network inspect app-net
docker network connect app-net my-container
docker network disconnect app-net my-container

# Registry
docker login
docker tag my-app:1.0 YOUR_USERNAME/my-app:1.0
docker push YOUR_USERNAME/my-app:1.0
docker pull YOUR_USERNAME/my-app:1.0

# Monitoring / logging
docker logs --tail 100 -f my-app
docker stats
docker top my-app
docker events
docker system df

# Compose
docker compose config
docker compose up --build -d
docker compose ps
docker compose logs -f api
docker compose exec api sh
docker compose down

# Kubernetes
docker build -t YOUR_USERNAME/my-app:1.0 .
docker push YOUR_USERNAME/my-app:1.0
kubectl apply -f deployment.yaml
kubectl get pods,deployments,services
kubectl describe pod <pod-name>
kubectl logs <pod-name>
kubectl rollout status deployment/<deployment-name>
kubectl rollout undo deployment/<deployment-name>
```

## Course-completion self-assessment

Use this as the final test. Mark a topic complete only when you can explain it without reading and perform the relevant task on your machine.

- [ ] Explain containers vs virtual machines and the Docker client/daemon/runtime flow.
- [ ] Install Docker Desktop/Engine and verify Docker CLI, daemon, Compose, and Buildx.
- [ ] Pull, inspect, tag, build, run, stop, remove, and push images/containers.
- [ ] Explain Dockerfile instructions and the exact interaction between `RUN`, `CMD`, and `ENTRYPOINT`.
- [ ] Build a multi-stage Java image and explain why the runtime image is smaller.
- [ ] Explain image layers, cache, build context, and `.dockerignore`.
- [ ] Create a user-defined bridge network and prove service-name DNS works.
- [ ] Explain `bridge`, `host`, `none`, `overlay`, `macvlan`, and `ipvlan` at a high level.
- [ ] Explain `EXPOSE`, `-p`, and `-P` without confusing them.
- [ ] Create named volumes and bind mounts; prove data persists after container replacement.
- [ ] Build and operate a multi-service Compose stack using networks, health checks, and environment variables.
- [ ] Push an image to a registry and pull/run it on another machine or clean environment.
- [ ] Inspect logs, metrics, health, events, and resource limits; configure log rotation.
- [ ] Explain the Kubernetes cluster, Pod, Deployment, ReplicaSet, Service, ConfigMap, and Secret.
- [ ] Deploy a container image using a Kubernetes Deployment and Service manifest.
- [ ] Complete both projects and troubleshoot at least one intentional failure in each.

## Last-minute interview traps

- A stopped container is still a container, not an image.
- `EXPOSE` does not publish a host port.
- `RUN` is build time; `CMD`/`ENTRYPOINT` define runtime behaviour.
- `ENTRYPOINT` and `CMD` work together; one is not simply “higher priority.”
- `ARG` and `ENV` are not secret stores.
- A volume survives container removal only while the volume itself is retained.
- Volumes are not backups.
- Docker Compose startup order is not the same as application readiness.
- A running container is not necessarily a healthy service.
- Docker packaging does not remove the need for monitoring, security, resource limits and rollback.

---

# 20. References

## Uploaded source

- *Docker Short Notes* PDF, uploaded in this conversation: pp. 2–3 (basics, advantages/disadvantages); pp. 3–5 (architecture, components, images and containers); pp. 5–8 (CLI commands and `docker commit`); pp. 9–11 (Dockerfile); pp. 12–15 (volumes); p. 16 (`exec`/`attach`, `EXPOSE` and published ports).

## Official Docker documentation used for clarifications and production additions

- [What is Docker? / Docker architecture](https://docs.docker.com/get-started/docker-overview/)
- [What is a container?](https://docs.docker.com/learn/content/what-is-a-container/)
- [Dockerfile reference](https://docs.docker.com/reference/dockerfile/)
- [Dockerfile build concepts](https://docs.docker.com/build/concepts/dockerfile/)
- [Docker build best practices](https://docs.docker.com/build/building/best-practices/)
- [Multi-stage builds](https://docs.docker.com/build/building/multi-stage/)
- [Volumes](https://docs.docker.com/engine/storage/volumes/)
- [Storage overview](https://docs.docker.com/engine/storage/)
- [Port publishing and mapping](https://docs.docker.com/engine/network/port-publishing/)
- [Docker Compose: build and share an application](https://docs.docker.com/get-started/introduction/)
- [Container resource constraints](https://docs.docker.com/engine/containers/resource_constraints/)
- [Docker Engine security](https://docs.docker.com/engine/security/)
- [Rootless mode](https://docs.docker.com/engine/security/rootless/)
- [Automatically start containers / restart policies](https://docs.docker.com/engine/containers/start-containers-automatically/)
- [Multi-platform builds](https://docs.docker.com/build/building/multi-platform/)

- [Install Docker Desktop](https://docs.docker.com/get-docker/desktop/)
- [Install Docker Desktop on Windows](https://docs.docker.com/desktop/setup/install/windows-install/)
- [Install Docker Engine on Linux](https://docs.docker.com/engine/install/)
- [Docker networking overview](https://docs.docker.com/engine/network/)
- [Docker network drivers](https://docs.docker.com/engine/network/drivers/)
- [Docker network CLI reference](https://docs.docker.com/reference/cli/docker/network/)
- [Docker logging drivers](https://docs.docker.com/engine/logging/configure/)
- [JSON-file logging driver](https://docs.docker.com/engine/logging/drivers/json-file/)
- [Local logging driver](https://docs.docker.com/engine/logging/drivers/local/)
- [Docker resource constraints](https://docs.docker.com/engine/containers/resource_constraints/)
- [Docker login CLI reference](https://docs.docker.com/reference/cli/docker/login/)
- [Kubernetes overview](https://kubernetes.io/docs/concepts/overview/)
- [Kubernetes cluster architecture](https://kubernetes.io/docs/concepts/architecture/)
- [Kubernetes components](https://kubernetes.io/docs/concepts/overview/components/)
- [Kubernetes Services](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Kubernetes container runtimes and CRI](https://kubernetes.io/docs/setup/production-environment/container-runtimes/)
- [Kubernetes: Learn the Basics](https://kubernetes.io/docs/tutorials/kubernetes-basics/)

## Practitioner discussion (anecdotal, not normative)

- [Reddit: Java developers discussing production-ready Docker images](https://www.reddit.com/r/java/comments/1sevd46/whats_your_approach_to_building_productionready/)
- [Reddit: Dockerfile best practices discussion](https://www.reddit.com/r/programming/comments/kc0i5u/)

Community discussions are useful for trade-offs (base image choice, JDK/JRE/distroless, build tools, and debugging), but production standards should be checked against official documentation and the organisation's platform/security requirements.
