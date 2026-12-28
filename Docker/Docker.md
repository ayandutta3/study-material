## 1. Introduction to Docker

### What is Docker?

Docker is an open-source platform designed to simplify the development, deployment, and execution of applications using containers.

A container packages an application along with all its necessary dependencies, such as:
- Application code.
- Libraries.
- Runtime environments.
- Configuration files.
- Required system dependencies.

This ensures that applications run consistently across different environments, including developer machines, testing environments, and production servers.

**In simple terms:** Docker allows developers to build an application once and run it consistently across different environments.

### Problem Statement: Why Docker?

Without containerization, developers often face the problem known as:

**"It works on my machine!"**

For example:
- Developer uses Node.js 20, but production has Node.js 18.
- Application works on Windows but fails on Linux.
- Different database versions create compatibility issues.
- New team members must manually configure the entire development environment.
- Deployment becomes difficult due to environment inconsistencies.

Docker solves these problems by packaging applications and their dependencies into portable containers.

### Benefits of Docker

1. **Portability:** Run applications consistently across environments.
2. **Lightweight:** Containers share the host OS kernel.
3. **Scalability:** Quickly create multiple container instances.
4. **Isolation:** Applications run in isolated environments.
5. **Faster Deployment:** Containers start much faster than traditional VMs.
6. **Resource Efficiency:** Requires fewer resources compared to virtual machines.
7. **Consistency:** Reduces environment-related deployment issues.

---

## 2. Docker vs Virtual Machines (VMs)

Both Docker and Virtual Machines provide isolation, but they use different approaches.

### Virtual Machine Architecture

A Virtual Machine includes:
- Host Operating System.
- Hypervisor.
- Guest Operating System.
- Application and dependencies.

Each VM runs its own complete operating system.

### Docker Container Architecture

Docker containers share the host operating system kernel.

Each container contains:
- Application.
- Application dependencies.
- Required libraries and runtime.

### Comparison

| Feature | Docker Container | Virtual Machine |
|---|---|---|
| Architecture | Shares host OS kernel | Runs separate guest OS |
| Size | Lightweight | Heavyweight |
| Startup Time | Usually seconds or less | Usually slower |
| Resource Usage | Lower | Higher |
| Isolation | Process-level isolation | Hardware-level virtualization |
| Portability | Highly portable | Portable, but larger |
| OS Kernel | Shares host kernel | Has its own guest kernel |
| Use Case | Microservices and application deployment | Running different operating systems |

### Architecture Overview

**Virtual Machine:**

Host Hardware → Hypervisor → Guest OS → Application

**Docker:**

Host Hardware → Host OS → Container Runtime → Containers

**Important interview point:** Docker containers share the host kernel, whereas VMs run their own guest operating systems.

Note: Containers provide process and resource isolation, but they are not equivalent to the stronger isolation boundary typically provided by a hypervisor-based VM.

---

## 3. Core Docker Components

### 3.1 Docker Image

A Docker Image is a read-only template or blueprint used to create containers.

It contains:
- Application code.
- Dependencies.
- Runtime environment.
- Required libraries.
- Configuration and metadata.

Important characteristics:
- Images are built using a Dockerfile.
- Images consist of multiple layers.
- Images are immutable once built.
- Images can be stored in registries such as Docker Hub.
- Multiple containers can be created from the same image.

Example:

```bash
docker pull nginx
```

This downloads the Nginx image from Docker Hub.

### 3.2 Docker Container

A Docker Container is a runnable instance of a Docker image.

It provides an isolated environment where an application executes.

Important characteristics:
- Containers are created from images.
- Containers have isolated filesystems and processes.
- Containers can be started, stopped, restarted, and removed.
- Multiple containers can use the same image.
- Container writable-layer changes are generally lost when the container is removed.

Example:

```bash
docker run nginx
```

This creates and starts a container using the Nginx image.

### Image vs Container

| Docker Image | Docker Container |
|---|---|
| Blueprint or template | Running instance |
| Read-only | Has a writable layer |
| Used to create containers | Created from an image |
| Can be shared through registries | Runs on a Docker host |
| Immutable | Has a lifecycle |

### 3.3 Docker Engine

Docker Engine is the core technology responsible for building and running containers.

Its main components include:

1. **Docker Daemon (dockerd):** Manages images, containers, networks, and volumes.
2. **Docker CLI:** Command-line interface used by developers to interact with Docker.
3. **Docker REST API:** Allows communication between the CLI, daemon, and other tools.

### 3.4 Docker Registry

A Docker Registry is a storage and distribution system for Docker images.

Examples:
- Docker Hub.
- Amazon Elastic Container Registry (ECR).
- Azure Container Registry (ACR).
- Google Artifact Registry.

---

## 4. Docker Architecture

Docker follows a client-server architecture.

### Main Components

**Docker Client:**
- Accepts commands from users.
- Communicates with the Docker Daemon through REST API.

**Docker Daemon:**
- Builds images.
- Creates containers.
- Manages networks and volumes.
- Handles container lifecycle operations.

**Docker Registry:**
- Stores Docker images.
- Allows users to push and pull images.

### Docker Architecture Flow

1. Developer executes a Docker command.
2. Docker CLI sends a request to Docker Daemon.
3. Docker Daemon processes the request.
4. If required, it downloads an image from a registry.
5. Docker creates and starts the container.

---

## 5. Installing Docker

### Docker Desktop

For Windows and macOS, developers can install Docker Desktop.

Docker Desktop provides:
- Docker Engine integration.
- Docker CLI.
- Graphical interface.
- Container management.
- Image management.
- Volume and network management.

Official website:

https://www.docker.com/products/docker-desktop/

On Windows, Docker Desktop commonly uses WSL 2 as its Linux backend.

### Verify Installation

Check Docker version:

```bash
docker --version
```

Check Docker information:

```bash
docker info
```

Verify Docker installation:

```bash
docker run hello-world
```

This downloads and executes the hello-world image if it is not available locally.

---

## 6. Important Docker Commands

### 6.1 Image Management Commands

| Command | Description |
|---|---|
| docker images | Lists locally available images |
| docker pull nginx | Downloads an image |
| docker build -t myapp . | Builds an image |
| docker rmi image_name | Removes an image |
| docker image inspect nginx | Displays image details |
| docker tag myapp myapp:v1 | Tags an image |
| docker push username/myapp:v1 | Pushes image to a registry |

Examples:

Pull an image:

```bash
docker pull nginx
```

List images:

```bash
docker images
```

Remove an image:

```bash
docker rmi nginx
```

### 6.2 Container Management Commands

| Command | Description |
|---|---|
| docker run nginx | Creates and starts a container |
| docker ps | Lists running containers |
| docker ps -a | Lists all containers |
| docker start container_id | Starts a stopped container |
| docker stop container_id | Stops a running container |
| docker restart container_id | Restarts a container |
| docker rm container_id | Removes a stopped container |
| docker logs container_id | Displays container logs |
| docker exec -it container_id bash | Opens an interactive shell |
| docker inspect container_id | Displays container details |

Examples:

Run a container:

```bash
docker run nginx
```

Run in detached mode:

```bash
docker run -d nginx
```

Assign a name:

```bash
docker run -d --name my-nginx nginx
```

List running containers:

```bash
docker ps
```

Stop a container:

```bash
docker stop my-nginx
```

Remove a container:

```bash
docker rm my-nginx
```

View logs:

```bash
docker logs my-nginx
```

Execute commands inside a container:

```bash
docker exec -it my-nginx bash
```

### 6.3 Docker Cleanup Commands

Remove stopped containers:

```bash
docker container prune
```

Remove unused images:

```bash
docker image prune
```

Remove unused networks:

```bash
docker network prune
```

Remove unused Docker resources:

```bash
docker system prune
```

Check Docker disk usage:

```bash
docker system df
```

**Important:** Cleanup commands can permanently remove resources. Review what will be deleted before confirming.

---

## 7. Important Docker Run Options

The docker run command supports several useful options.

| Option | Description |
|---|---|
| -d | Runs container in detached mode |
| -it | Interactive terminal |
| --name | Assigns a container name |
| -p | Maps host port to container port |
| -v | Mounts a volume |
| --network | Connects container to a network |
| -e | Sets environment variables |
| --rm | Automatically removes container after it exits |
| --restart | Configures restart policy |

### Examples

Run in background:

```bash
docker run -d nginx
```

Port mapping:

```bash
docker run -d -p 8080:80 nginx
```

Here:
- 8080 = Host port.
- 80 = Container port.

Access the application using:

http://localhost:8080

Run with environment variables:

```bash
docker run -d \
  -e SPRING_PROFILES_ACTIVE=prod \
  my-spring-app
```

Configure restart policy:

```bash
docker run -d \
  --restart unless-stopped \
  nginx
```

---

## 8. Dockerizing Applications

Dockerizing means packaging an application and its dependencies into a Docker image.

### 8.1 What is a Dockerfile?

A Dockerfile is a plain text file containing instructions used to build a Docker image.

It defines:
- Base image.
- Working directory.
- Application files.
- Dependencies.
- Environment configuration.
- Startup command.

### 8.2 Common Dockerfile Instructions

| Instruction | Description |
|---|---|
| FROM | Specifies the base image |
| WORKDIR | Sets the working directory |
| COPY | Copies files from host to image |
| ADD | Copies files and supports additional features such as archive extraction |
| RUN | Executes commands during image build |
| CMD | Defines the default command when a container starts |
| ENTRYPOINT | Defines the main executable for a container |
| EXPOSE | Documents the port the application listens on |
| ENV | Sets environment variables |
| ARG | Defines build-time variables |
| USER | Sets the user for subsequent instructions and runtime |
| VOLUME | Declares a mount point |
| HEALTHCHECK | Defines a container health check |

### 8.3 Dockerfile Example – Node.js Application

```dockerfile
FROM node:20

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

EXPOSE 3000

CMD ["npm", "start"]
```

### Explanation

**FROM node:20**
- Uses Node.js 20 as the base image.

**WORKDIR /app**
- Creates and sets the working directory.

**COPY package*.json ./**
- Copies package configuration files.

**RUN npm install**
- Installs application dependencies during image build.

**COPY . .**
- Copies the remaining application files.

**EXPOSE 3000**
- Documents that the application listens on port 3000.

**CMD ["npm", "start"]**
- Starts the application when the container runs.

### 8.4 Building a Docker Image

Command:

```bash
docker build -t my-node-app .
```

Explanation:
- docker build: Builds a Docker image.
- -t: Assigns a name/tag.
- my-node-app: Image name.
- .: Current directory is the build context.

### 8.5 Running the Application

```bash
docker run -d -p 3000:3000 my-node-app
```

The application can now be accessed using:

http://localhost:3000

---

## 9. CMD vs ENTRYPOINT

This is a frequently asked Docker interview question.

### CMD

CMD specifies the default command or arguments executed when a container starts.

It can be overridden by arguments supplied to docker run.

Example:

```dockerfile
FROM ubuntu
CMD ["echo", "Hello Docker"]
```

### ENTRYPOINT

ENTRYPOINT specifies the main executable for the container.

It is generally used when the container is designed to run a specific application or process.

Example:

```dockerfile
FROM ubuntu
ENTRYPOINT ["echo", "Hello"]
```

### Comparison

| Feature | CMD | ENTRYPOINT |
|---|---|---|
| Purpose | Default command/arguments | Main executable |
| Overriding | Easily overridden by docker run arguments | Arguments are normally passed to the executable |
| Usage | Default behavior | Fixed application execution |
| Combination | Can provide default arguments to ENTRYPOINT | Can work together with CMD |

Example combining both:

```dockerfile
FROM ubuntu

ENTRYPOINT ["echo"]

CMD ["Hello Docker"]
```

Run:

```bash
docker run my-image
```

Output:

```
Hello Docker
```

Override CMD:

```bash
docker run my-image Hello World
```

Output:

```
Hello World
```

**Interview tip:** ENTRYPOINT defines what should execute; CMD provides default command arguments or a default command.

---

## 10. Docker Image Layers and Caching

Docker images are built using multiple layers.

Each Dockerfile instruction that changes the image filesystem can create a new layer.

Example:

```dockerfile
FROM node:20

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

CMD ["npm", "start"]
```

Each filesystem-changing instruction contributes to the image layers.

### Benefits of Layers

1. Reusability.
2. Faster builds.
3. Reduced storage requirements.
4. Efficient image distribution.
5. Build caching.

### Docker Layer Caching

Docker reuses previously built layers if the corresponding instruction and its dependencies have not changed.

For example:

If only application source code changes, Docker can reuse the dependency installation layer when package configuration files remain unchanged.

**Best practice:** Copy dependency files first, install dependencies, and then copy application source code.

---

## 11. Docker Volumes

### What is a Docker Volume?

Docker containers are generally ephemeral. When a container is removed, its writable-layer data is also removed.

Docker Volumes provide persistent storage outside the container's writable layer.

They allow data to survive container deletion and recreation.

### Example: Database Persistence

Consider a MongoDB container.

Without a volume:
- Database stores data inside the container filesystem.
- Removing the container can result in loss of that data.

With a volume:
- Database stores data in a persistent Docker-managed volume.
- Container can be removed and recreated.
- Data remains available as long as the volume is retained.

### Types of Storage Mounts

**1. Volume**
- Managed by Docker.
- Stored in Docker-managed storage.
- Recommended for persistent application data.

**2. Bind Mount**
- Maps a specific host directory or file into the container.
- Useful for local development.

**3. tmpfs Mount**
- Stores data in host memory.
- Data does not persist after the container stops.
- Useful for temporary sensitive data.

### Create a Volume

```bash
docker volume create mongo-data
```

List volumes:

```bash
docker volume ls
```

Inspect a volume:

```bash
docker volume inspect mongo-data
```

Run MongoDB with a volume:

```bash
docker run -d \
  --name mongodb \
  -v mongo-data:/data/db \
  mongo
```

Remove a volume:

```bash
docker volume rm mongo-data
```

**Important:** Removing a container does not automatically remove its named volumes. Volume removal requires a separate operation.

---

## 12. Docker Networking

Docker Networking allows containers to communicate with each other and with external systems.

### 12.1 Bridge Network

- Default network driver for standalone containers.
- Containers connected to the same user-defined bridge network can communicate.
- Provides network isolation from other networks.

Example:

```bash
docker network create my-network
```

Run containers:

```bash
docker run -d \
  --name app \
  --network my-network \
  nginx
```

```bash
docker run -d \
  --name database \
  --network my-network \
  mongo
```

The application container can access MongoDB using the hostname:

```
database
```

### 12.2 Host Network

- Removes normal network isolation between the container and the host.
- Container uses the host network stack directly.
- Port publishing is generally unnecessary and ignored.

Example:

```bash
docker run --network host nginx
```

Host networking behaves differently across operating systems. On Docker Desktop, it requires supported configuration and is not identical to native Linux host networking.

### 12.3 None Network

- Disables external network connectivity for the container.
- Provides network isolation.
- Useful for workloads that do not require networking.

Example:

```bash
docker run --network none nginx
```

### Network Comparison

| Network | Description |
|---|---|
| Bridge | Isolated network for container communication |
| Host | Uses host network stack |
| None | Disables normal external networking |

### Useful Networking Commands

List networks:

```bash
docker network ls
```

Create network:

```bash
docker network create my-network
```

Inspect network:

```bash
docker network inspect my-network
```

Remove network:

```bash
docker network rm my-network
```

---

## 13. Docker Compose

### What is Docker Compose?

Docker Compose is a tool used to define and manage multi-container Docker applications using a YAML configuration file.

It is particularly useful when an application consists of multiple services.

Example:
- Spring Boot application.
- MongoDB database.
- Mongo Express administration interface.

Without Docker Compose, each container must be configured and started separately.

Docker Compose allows all services to be defined in a single configuration file.

### Benefits

1. Simplifies multi-container management.
2. Centralized configuration.
3. Easy service communication.
4. Persistent volume management.
5. Simplified application startup and shutdown.
6. Consistent development environments.

### 13.1 Docker Compose YAML Example

Create a file named docker-compose.yml.

```yaml
services:

  mongodb:
    image: mongo:7
    container_name: mongodb
    restart: unless-stopped
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: password
    ports:
      - "27017:27017"
    volumes:
      - mongo-data:/data/db

  mongo-express:
    image: mongo-express:1
    container_name: mongo-express
    restart: unless-stopped
    ports:
      - "8081:8081"
    environment:
      ME_CONFIG_MONGODB_URL: mongodb://admin:password@mongodb:27017/
      ME_CONFIG_BASICAUTH: "false"
    depends_on:
      - mongodb

volumes:
  mongo-data:
```

Note: This is a learning example. Use secure secrets, appropriate authentication settings, and health checks for production deployments.

### 13.2 Important Docker Compose Commands

Start all services:

```bash
docker compose up
```

Start in detached mode:

```bash
docker compose up -d
```

Stop and remove containers and networks:

```bash
docker compose down
```

View running services:

```bash
docker compose ps
```

View logs:

```bash
docker compose logs
```

Rebuild images:

```bash
docker compose build
```

Restart services:

```bash
docker compose restart
```

Remove containers, networks, and named volumes declared in the Compose file:

```bash
docker compose down -v
```

**Important:** docker compose down -v removes the declared named volumes and can delete persistent database data.

### 13.3 depends_on

The depends_on property controls service startup order.

Example:

```yaml
services:
  app:
    depends_on:
      - mongodb
```

It does not necessarily guarantee that MongoDB is ready to accept connections.

For readiness-based startup, configure health checks and use the appropriate dependency condition.

---

## 14. Docker Hub

Docker Hub is a cloud-based container image registry.

It acts as a central repository where developers can:
- Download public images.
- Upload custom images.
- Share application images.
- Maintain versioned images.

### Common Docker Hub Operations

Login:

```bash
docker login
```

Pull an image:

```bash
docker pull nginx
```

Tag an image:

```bash
docker tag myapp username/myapp:v1
```

Push an image:

```bash
docker push username/myapp:v1
```

Search images:

```bash
docker search nginx
```

### Image Tagging

Example:

```
myapp:latest
myapp:v1
myapp:v2
```

Tags help maintain multiple application versions.

**Best practice:** Avoid relying on the latest tag for production deployments. Prefer explicit, immutable version tags or image digests.

---

## 15. Multi-Stage Docker Builds

### What is a Multi-Stage Build?

Multi-stage builds allow developers to use multiple FROM instructions in a Dockerfile.

The application is built in one stage, and only the required runtime artifacts are copied into the final image.

### Why use Multi-Stage Builds?

- Reduces final image size.
- Avoids unnecessary build dependencies.
- Improves security.
- Keeps production images clean.
- Separates build-time and runtime environments.

### Example: Java Spring Boot Application

```dockerfile
# Build Stage
FROM maven:3.9-eclipse-temurin-21 AS build

WORKDIR /app

COPY pom.xml .

COPY src ./src

RUN mvn clean package -DskipTests

# Runtime Stage
FROM eclipse-temurin:21-jre

WORKDIR /app

COPY --from=build /app/target/*.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

### Explanation

**Stage 1 – Build**
- Uses Maven and JDK.
- Copies application source code.
- Builds the Spring Boot executable JAR.

**Stage 2 – Runtime**
- Uses a smaller Java runtime image.
- Copies only the generated JAR.
- Starts the application.

This avoids including Maven and source code in the final runtime image.

---

## 16. Docker Security Best Practices

Security is an important topic for DevOps and production deployments.

1. Use trusted base images.
2. Prefer minimal images.
3. Avoid running containers as root.
4. Scan images for vulnerabilities.
5. Do not hardcode passwords or secrets in Dockerfiles.
6. Keep Docker images and dependencies updated.
7. Use specific image versions instead of latest.
8. Limit container privileges.
9. Configure resource limits.
10. Use secure networking and access controls.

### Run Container as Non-Root User

Example:

```dockerfile
FROM eclipse-temurin:21-jre

WORKDIR /app

COPY app.jar app.jar

RUN useradd -r appuser

USER appuser

ENTRYPOINT ["java", "-jar", "app.jar"]
```

### Image Scanning

Docker Scout and other container security tools can identify vulnerabilities in container images.

Example:

```bash
docker scout quickview myapp:latest
```

---

## 17. Docker Resource Management

Docker allows resource constraints to prevent containers from consuming excessive host resources.

### CPU Limit

```bash
docker run -d \
  --cpus="1.5" \
  nginx
```

Limits the container to approximately 1.5 CPU cores of processing capacity.

### Memory Limit

```bash
docker run -d \
  --memory="512m" \
  nginx
```

Limits memory usage to 512 MB.

### Check Container Resource Usage

```bash
docker stats
```

Displays:
- CPU usage.
- Memory usage.
- Network I/O.
- Block I/O.
- Process information.

---

## 18. Docker Troubleshooting Commands

These commands are particularly useful for DevOps engineers.

| Command | Purpose |
|---|---|
| docker ps -a | Check container status |
| docker logs container_id | View application logs |
| docker inspect container_id | Inspect container configuration |
| docker exec -it container_id sh | Access container shell |
| docker stats | Check resource consumption |
| docker events | Monitor Docker events |
| docker system df | Check disk usage |
| docker network inspect | Troubleshoot networking |
| docker image inspect | Inspect image configuration |

### Common Problems

**1. Container exits immediately**

Possible reasons:
- Application process crashes.
- Incorrect CMD or ENTRYPOINT.
- Missing configuration.
- Application startup error.

Solution:

```bash
docker logs container_id
```

**2. Port already allocated**

Occurs when another process or container is already using the host port.

Solution:
- Stop the conflicting service.
- Choose another host port.

Example:

```bash
docker run -d -p 8082:80 nginx
```

**3. Container cannot connect to database**

Possible reasons:
- Incorrect hostname.
- Different Docker networks.
- Incorrect credentials.
- Database not ready.
- Incorrect port configuration.

**4. Container runs out of memory**

Check:

```bash
docker stats
```

Review memory usage and configure appropriate resource limits.

**5. Image build is slow**

Possible solutions:
- Optimize Dockerfile instruction order.
- Use layer caching.
- Add a .dockerignore file.
- Use multi-stage builds.
- Reduce unnecessary dependencies.

---

## 19. Docker and Kubernetes

Docker and Kubernetes are related technologies, but they serve different purposes.

### Docker

Docker is primarily used to:
- Build container images.
- Run containers.
- Package applications.
- Manage container networking and storage.

### Kubernetes

Kubernetes is a container orchestration platform.

It manages:
- Container deployment.
- Scaling.
- Load balancing.
- Service discovery.
- Self-healing.
- Rolling updates.
- Container scheduling.

### Comparison

| Feature | Docker | Kubernetes |
|---|---|---|
| Primary Purpose | Containerization | Container orchestration |
| Image Building | Yes | Not its primary responsibility |
| Container Management | Yes | Yes, through container runtimes |
| Scaling | Manual or external tooling | Built-in orchestration |
| Load Balancing | Basic networking options | Service-based load balancing |
| Self-Healing | Restart policies | Reconciliation and restart mechanisms |
| Deployment | Container-based | Declarative workload management |

**Important interview point:** Docker builds and runs containers, whereas Kubernetes orchestrates containerized workloads across a cluster.

Also, Kubernetes does not require Docker Engine specifically. It commonly uses containerd or CRI-O through the Container Runtime Interface.

---

## 20. Docker in CI/CD Pipeline

Docker is widely used in DevOps and CI/CD pipelines.

### Typical CI/CD Workflow

1. Developer commits application code.
2. CI pipeline starts.
3. Application is compiled and tested.
4. Docker image is built.
5. Image is scanned for vulnerabilities.
6. Image is tagged with a version.
7. Image is pushed to a container registry.
8. CD pipeline deploys the image to the target environment.
9. Application runs inside containers.

### Example: Azure DevOps Pipeline

```yaml
trigger:
- main

pool:
  vmImage: ubuntu-latest

steps:

- task: Docker@2
  displayName: Build Docker Image
  inputs:
    command: build
    repository: my-spring-app
    Dockerfile: '**/Dockerfile'
    tags: |
      $(Build.BuildId)

- task: Docker@2
  displayName: Push Docker Image
  inputs:
    command: push
    repository: my-spring-app
    Dockerfile: '**/Dockerfile'
    tags: |
      $(Build.BuildId)
    containerRegistry: my-docker-registry
```

The Docker registry service connection must be configured in Azure DevOps.

### Business Benefits

- Consistent deployment environments.
- Faster release cycles.
- Easier rollback using image versions.
- Improved application portability.
- Simplified deployment automation.
- Better integration with Kubernetes.

---

## 21. Docker vs Docker Compose vs Kubernetes

| Feature | Docker | Docker Compose | Kubernetes |
|---|---|---|---|
| Purpose | Containerization | Multi-container application management | Container orchestration |
| Configuration | Docker CLI / Dockerfile | YAML | YAML manifests |
| Container Deployment | Single host | Primarily single-host workflows | Cluster-based |
| Scaling | Manual | Limited/manual | Automated options |
| Networking | Container networking | Service networking | Cluster networking |
| Production Orchestration | Not its primary role | Limited | Designed for this |

---

## 22. Frequently Asked Docker Interview Questions

### Q1. What is Docker?

Docker is a containerization platform that packages applications and dependencies into portable containers to ensure consistent execution across environments.

### Q2. What is the difference between an image and a container?

An image is a read-only template used to create containers. A container is a runnable instance of an image with an additional writable layer.

### Q3. What is a Dockerfile?

A Dockerfile is a text file containing instructions to build a Docker image.

### Q4. What is the difference between CMD and ENTRYPOINT?

CMD defines default commands or arguments, whereas ENTRYPOINT defines the main executable of the container.

### Q5. What is Docker Compose?

Docker Compose is a tool used to define and manage multi-container applications through a YAML configuration file.

### Q6. What is the difference between Docker and a Virtual Machine?

Docker containers share the host OS kernel, whereas virtual machines run separate guest operating systems.

### Q7. What are Docker volumes?

Docker volumes provide persistent storage that exists independently of a container's writable layer.

### Q8. What is Docker Hub?

Docker Hub is a cloud-based registry used to store and distribute Docker images.

### Q9. What is port mapping in Docker?

Port mapping connects a port on the host machine to a port inside a container.

Example:

```bash
docker run -p 8080:80 nginx
```

### Q10. What is the difference between COPY and ADD?

COPY copies files and directories from the build context into the image. ADD provides additional capabilities such as local archive extraction and remote URL support.

COPY is generally preferred for straightforward file copying.

### Q11. What is the difference between RUN and CMD?

RUN executes commands during image building. CMD defines the default command or arguments executed when a container starts.

### Q12. What is a Docker bridge network?

A bridge network allows containers on the same Docker host and network to communicate with each other.

### Q13. What happens when a Docker container is deleted?

The container and its writable layer are removed. Data stored in separately managed named volumes generally remains unless those volumes are also deleted.

### Q14. What is a multi-stage build?

A multi-stage build uses multiple FROM instructions to separate application building from runtime packaging, reducing final image size and unnecessary dependencies.

### Q15. What is the purpose of .dockerignore?

It excludes unnecessary files from the Docker build context.

Example:

```
node_modules
.git
.env
target
*.log
```

### Q16. How do you troubleshoot a container that keeps restarting?

Check container status, logs, exit codes, configuration, environment variables, resource usage, and health checks.

Useful commands:

```bash
docker ps -a
docker logs container_id
docker inspect container_id
docker stats
```

### Q17. How do you persist database data in Docker?

Use named volumes or bind mounts to store database files outside the container's writable layer.

### Q18. What is the difference between docker stop and docker kill?

docker stop requests graceful termination and waits for a configured timeout before forcefully killing the process. docker kill sends SIGKILL by default.

### Q19. What is the difference between docker run and docker start?

docker run creates and starts a new container from an image. docker start starts an existing stopped container.

### Q20. How is Docker used in CI/CD?

Docker images are built, tested, scanned, tagged, pushed to a registry, and deployed through automated pipelines.

---

## 23. Important Docker Configuration and Commands – Quick Revision

| Command / Term | Remember |
|---|---|
| docker pull | Download image |
| docker build | Build image |
| docker run | Create and start container |
| docker ps | List running containers |
| docker ps -a | List all containers |
| docker stop | Gracefully stop container |
| docker kill | Forcefully terminate container |
| docker rm | Remove container |
| docker rmi | Remove image |
| docker logs | View container logs |
| docker exec | Execute command inside container |
| docker inspect | Inspect Docker resource |
| docker volume | Manage persistent storage |
| docker network | Manage networking |
| docker compose | Manage multi-container applications |
| Dockerfile | Image build instructions |
| Image | Read-only template |
| Container | Running image instance |
| Docker Hub | Image registry |
| CMD | Default command or arguments |
| ENTRYPOINT | Main executable |
| RUN | Execute command during image build |
| COPY | Copy files into image |
| FROM | Base image |
| WORKDIR | Set working directory |
| EXPOSE | Document container port |
| Multi-stage build | Separate build and runtime stages |
