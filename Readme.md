

# Docker Deep Dive

_A DevOps & SRE Perspective_

---

## 1. The Problem Docker Solves

Before Docker, we had a ritual of suffering.

You build an application on your machine. It works. You deploy it to a server. It breaks.

Why?

Because software does not run in isolation. It depends on:

- OS libraries
    
- Runtime versions (Node, Python, Java)
    
- System packages
    
- Environment variables
    
- Network configurations
    
- CPU architecture
    
- File paths
    

This leads to the infamous:

> “But it works on my machine.”

Docker solves this by packaging:

Application + Runtime + Dependencies + OS libraries  
into a **portable unit called a container image**.

That image runs the same way on:

- Developer laptop
    
- CI/CD pipeline
    
- QA server
    
- Production cluster
    

This dramatically reduces **environment drift**, which is a major reliability risk in SRE environments.

From an SRE viewpoint:  
Docker increases **determinism**.  
Deterministic systems are debuggable systems.

---

## 2. Virtual Machines vs Docker

Let’s clarify something important. Docker is NOT a lightweight VM.

### Virtual Machines

A VM virtualizes hardware.

Architecture:

Hardware  
→ Hypervisor (VMware, KVM, Hyper-V)  
→ Guest OS  
→ Application

Each VM includes:

- Full operating system
    
- Kernel
    
- Drivers
    
- System libraries
    

They are heavy (GBs), slow to boot, and consume significant RAM.

---

### Docker Containers

Docker virtualizes the OS layer using Linux kernel features:

- Namespaces (isolation)
    
- Cgroups (resource control)
    
- Union file systems (layered filesystems)
    

Architecture:

Hardware  
→ Host OS  
→ Docker Engine  
→ Containers (share host kernel)

Containers:

- Do NOT include a full OS
    
- Share the host kernel
    
- Are lightweight (MBs)
    
- Start in milliseconds
    

---

### Key Differences

VM:

- Strong isolation
    
- Heavy
    
- Slower startup
    
- Separate kernel
    

Docker:

- Process-level isolation
    
- Lightweight
    
- Fast startup
    
- Shared kernel
    

In DevOps practice:

- VMs = infrastructure isolation
    
- Containers = application isolation
    

In cloud-native systems:  
VMs often host Kubernetes.  
Kubernetes runs containers.  
Layered abstraction.

---

## 3. Docker Architecture

What Gets Installed When Docker Is Installed?

When you install Docker (Docker Engine), the following components are involved:

### 1. Docker Client (`docker` CLI)

Command-line tool.  
Sends API calls to Docker daemon.

Example:

```
docker run nginx
```

This command talks to the daemon.

---

### 2. Docker Daemon (`dockerd`)

Core engine.

Responsible for:

- Managing images
    
- Running containers
    
- Handling networking
    
- Managing volumes
    
- Communicating with registries
    

Runs as a background service.

---

### 3. Container Runtime (containerd + runc)

Modern Docker uses:

- containerd (manages lifecycle)
    
- runc (low-level container execution)
    

runc directly interacts with Linux kernel features like namespaces and cgroups.

---

### 4. Docker Images

Read-only templates used to create containers.

Stored in:  
`/var/lib/docker`

Images are layered.

---

### 5. Docker Registry

Where images are stored.

Default:  
Docker Hub

Can also use:

- Private registry
    
- ECR
    
- GCR
    
- ACR
    

---

From SRE perspective:

Docker architecture introduces:

- Control plane (daemon)
    
- Data plane (containers)
    
- Image distribution pipeline
    

Understanding failure domains here is critical.

If `dockerd` crashes → all container operations stop.  
If registry unavailable → deployments fail.

Reliability requires observability around Docker daemon.

---

## 4. Dockerfile Deep Dive

A Dockerfile defines how to build an image.

Example:

```
FROM node:18-alpine
WORKDIR /app
COPY package.json .
RUN npm install
COPY . .
EXPOSE 3000
CMD ["node", "server.js"]
```

Now let’s dissect it.

---

### FROM

Base image.

Defines starting point.

Example:

```
FROM node:18-alpine
```

This image contains:

- Alpine Linux
    
- Node 18
    
- Required libraries
    

Choice matters for:

- Security
    
- Image size
    
- Vulnerabilities
    

SRE principle:  
Use minimal base images (distroless, alpine).

---

### WORKDIR

Sets working directory inside container.

If not exists, it is created.

```
WORKDIR /app
```

All future instructions run from here.

---

### COPY

Copies files from host to image.

```
COPY package.json .
```

Triggers new layer creation.

Layer caching is important:  
If package.json doesn't change, npm install layer is cached.

---

### RUN

Executes command during build.

```
RUN npm install
```

Creates new image layer.

Each RUN = new immutable layer.

Best practice:  
Combine commands to reduce layers.

---

### EXPOSE

Documents which port app listens on.

```
EXPOSE 3000
```

Does NOT publish port.  
It is metadata.

---

### CMD

Defines default container start command.

```
CMD ["node", "server.js"]
```

Can be overridden at runtime.

Only one CMD allowed.

---

Important DevOps Insight:

Dockerfile builds a layered filesystem.

Each instruction:  
→ Creates a new immutable layer  
→ Affects cache  
→ Impacts image size

Bad Dockerfile design:

- Bloated images
    
- Slow builds
    
- Security risks
    
- Slow deployments
    

Good Dockerfile design:

- Deterministic
    
- Minimal
    
- Cached efficiently
    
- Non-root user
    

---

## 5. Key Docker Commands

### Build Image

```
docker build -t myapp:1.0 .
```

### Run Container

```
docker run -d -p 8080:3000 myapp:1.0
```

### List Containers

```
docker ps
```

### List Images

```
docker images
```

### Stop Container

```
docker stop <id>
```

### Remove Container

```
docker rm <id>
```

### Remove Image

```
docker rmi <image>
```

### Logs

```
docker logs <id>
```

### Exec into Container

```
docker exec -it <id> /bin/sh
```

From SRE angle:  
`docker logs` is not observability.  
You need centralized logging.  
Containers are ephemeral.

---

## 6. Docker Networking

Docker provides multiple network drivers.

### Bridge (Default)

Used for single-host communication.

Containers can talk using container names.

---

### Host

Container shares host network stack.

No isolation.  
High performance.  
Used in low-latency systems.

---

### None

No network.

---

### Overlay

Used in swarm/kubernetes multi-node clusters.

Allows cross-host container communication.

---

DevOps insight:

Networking complexity grows exponentially in distributed systems.

Common failure points:

- Port conflicts
    
- DNS resolution
    
- Firewall rules
    
- NAT misconfiguration
    

Understanding container DNS is crucial.  
Docker provides internal DNS server.

---

## 7. Volumes & Persistence

Containers are ephemeral.

If container is deleted:  
Filesystem inside container is deleted.

To persist data:  
Use volumes.

### Named Volume

```
docker volume create mydata
docker run -v mydata:/app/data myapp
```

### Bind Mount

```
docker run -v /host/path:/container/path myapp
```

Difference:

Named Volume:  
Managed by Docker.  
Stored in `/var/lib/docker/volumes`.

Bind Mount:  
Direct mapping to host filesystem.

---

SRE principle:

Stateful services (databases) need persistence.

Containers should be stateless.  
Data should be externalized.

Never store production DB data inside container layer.

---

## 8. Docker Compose

Docker Compose allows defining multi-container applications.

Example `docker-compose.yml`:

```
version: '3.8'
services:
  app:
    build: .
    ports:
      - "3000:3000"
    depends_on:
      - db

  db:
    image: postgres:15
    volumes:
      - dbdata:/var/lib/postgresql/data

volumes:
  dbdata:
```

---

Compose defines:

- Services
    
- Networks
    
- Volumes
    
- Dependencies
    

Run with:

```
docker compose up -d
```

---

DevOps Perspective:

Compose is useful for:

- Local development
    
- Integration testing
    
- Small deployments
    

For production scale:  
Use Kubernetes.

Compose helps simulate distributed architecture locally.

---

## 9. Docker in DevOps & SRE Ecosystem

Docker enables:

- CI/CD pipelines
    
- Immutable infrastructure
    
- Microservices
    
- Blue-Green deployments
    
- Canary releases
    

SRE Benefits:

- Fast rollback (image version)
    
- Predictable deployments
    
- Horizontal scaling
    
- Resource control via cgroups
    

Risks:

- Image vulnerabilities
    
- Unbounded resource usage
    
- Docker daemon single point of failure
    
- Misconfigured networking
    

Security best practices:

- Run as non-root
    
- Scan images
    
- Use minimal base images
    
- Limit capabilities
    
- Enable seccomp profiles
    

---

