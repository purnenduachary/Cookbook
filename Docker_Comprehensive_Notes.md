# Docker: Comprehensive Study Notes + Interview Q&A

> **Purpose:** A complete, interview-ready Docker reference based on the uploaded *Docker Short Notes* PDF, expanded with current Docker documentation and a realistic Spring Boot production-style example.
>
> **How to use this document:** Read sections 1–8 to understand the mental model, then build the Spring Boot example, then use the command sheet and Q&A for revision.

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

![Docker architecture](images/docker-architecture.png)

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

![Image and container lifecycle](images/image-container-lifecycle.png)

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

![Docker storage types](images/docker-storage-types.png)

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

![Production delivery flow](images/docker-production-flow.png)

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

# 11. Interview Q&A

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

# 12. Quick revision sheet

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

# Compose
docker compose up --build -d
docker compose ps
docker compose logs -f api
docker compose exec api sh
docker compose down
```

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

# 13. References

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

## Practitioner discussion (anecdotal, not normative)

- [Reddit: Java developers discussing production-ready Docker images](https://www.reddit.com/r/java/comments/1sevd46/whats_your_approach_to_building_productionready/)
- [Reddit: Dockerfile best practices discussion](https://www.reddit.com/r/programming/comments/kc0i5u/)

Community discussions are useful for trade-offs (base image choice, JDK/JRE/distroless, build tools, and debugging), but production standards should be checked against official documentation and the organisation's platform/security requirements.
