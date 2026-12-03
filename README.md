# 🐳 Docker Crash Course: Zero to Advanced

Notes for the Docker crash course video. Every topic follows the same pattern: **Intuition → Commands → Code → Takeaway**.

> Diagrams are written in [Mermaid](https://mermaid.js.org/), which GitHub renders automatically.

---

## 📚 Table of Contents

### Part 1
1. [Problem Statement](#1-problem-statement)
2. [Installation of Docker CLI and Desktop](#2-installation-of-docker-cli-and-desktop)
3. [Images vs Containers](#3-images-vs-containers)
4. [Running Ubuntu Image in a Container](#4-running-ubuntu-image-in-a-container)
5. [Multiple Containers](#5-multiple-containers)
6. [Port Mappings](#6-port-mappings)
7. [Environment Variables](#7-environment-variables)
8. [Dockerization of a Node.js Application](#8-dockerization-of-a-nodejs-application)
   - [8.1 Dockerfile](#81-dockerfile)
   - [8.2 Caching Layers](#82-caching-layers)
   - [8.3 Publishing to Docker Hub](#83-publishing-to-docker-hub)
9. [Docker Compose](#9-docker-compose)
   - [9.1 Services](#91-services)
   - [9.2 Port Mapping](#92-port-mapping)
   - [9.3 Environment Variables](#93-environment-variables)

### Part 2
10. [Docker Networking](#10-docker-networking)
    - [10.1 Bridge](#101-bridge-network)
    - [10.2 Host](#102-host-network)
11. [Volume Mounting](#11-volume-mounting)
12. [Efficient Caching in Layers](#12-efficient-caching-in-layers)
13. [Docker Multi-Stage Builds](#13-docker-multi-stage-builds)

### Bonus
14. [Amazon ECS and ECR](#14-bonus-amazon-elastic-container-service-ecs-and-ecr)

[Cheat Sheet](#-docker-cheat-sheet) · [Summary](#-final-summary)

---

# PART 1

## 1. Problem Statement

### Core intuition
You write a program on your laptop and it works. You send it to a friend and it crashes. Why?
Because your laptop has a specific Node version, specific libraries, a specific OS. Your friend's machine has different ones. This is the famous **"it works on my machine"** problem.

**Analogy:** Imagine shipping a cake. Instead of sending only the recipe (code) and hoping the receiver has the same oven and ingredients, you ship the **entire sealed kitchen** with the cake inside. That sealed kitchen is a **container**.

```mermaid
flowchart LR
    subgraph Without Docker
    A[Dev laptop<br/>Node 20, Linux] -->|code only| B[Server<br/>Node 14, Windows]
    B --> C[❌ Crashes]
    end
    subgraph With Docker
    D[Dev laptop] -->|code + Node + libs<br/>packed together| E[Any machine<br/>with Docker]
    E --> F[✅ Works identically]
    end
```

### What Docker gives you
- **Consistency:** same behaviour on every machine.
- **Isolation:** apps do not interfere with each other.
- **Portability:** build once, run anywhere.
- **Fast onboarding:** a new teammate runs one command instead of a 20-step setup guide.

### Takeaway
Docker packages your **code + dependencies + runtime** into one portable unit.

---

## 2. Installation of Docker CLI and Desktop

### Core intuition
- **Docker Engine / CLI** is the actual program that builds and runs containers (the command `docker`).
- **Docker Desktop** is a friendly GUI bundle for Windows and macOS. It includes the Engine, the CLI, and a dashboard.

### Install
| OS | How |
|----|-----|
| Windows / macOS | Download **Docker Desktop** from <https://www.docker.com/products/docker-desktop/> |
| Ubuntu / Linux | Install Docker Engine (commands below) |

```bash
# Ubuntu quick install (convenience script)
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh

# Run docker without sudo (log out and in afterwards)
sudo usermod -aG docker $USER
```

### Verify the installation
```bash
docker --version          # prints the installed version
docker run hello-world    # downloads a tiny image and runs it
```

If you see *"Hello from Docker!"*, everything works.

### Takeaway
Install Docker Desktop (Win/Mac) or Docker Engine (Linux), then confirm with `docker run hello-world`.

---

## 3. Images vs Containers

### Core intuition
| Concept | Analogy in C | Analogy in OOP | Real-life analogy |
|---------|--------------|----------------|-------------------|
| **Image** | The compiled `a.out` file sitting on disk | A *class* | A recipe / blueprint |
| **Container** | The *running process* of that program | An *object* (instance) | The actual cake baked from the recipe |

- An **image** is a **read-only template**. It contains the OS files, your code, and dependencies.
- A **container** is a **running instance** of an image. You can create many containers from one image.

```mermaid
flowchart TD
    I[(Image: ubuntu)] --> C1[Container 1]
    I --> C2[Container 2]
    I --> C3[Container 3]
```

### Commands
```bash
docker images            # list images stored locally
docker pull ubuntu       # download an image from Docker Hub
docker ps                # list RUNNING containers
docker ps -a             # list ALL containers (including stopped)
```

### Takeaway
**Image = blueprint (static). Container = running copy (alive).** One image can spawn many containers.

---

## 4. Running Ubuntu Image in a Container

### Core intuition
You can get a full Ubuntu Linux terminal inside your terminal in about two seconds, with no virtual machine to install. A container is *lightweight* because it shares your computer's kernel instead of booting a whole new OS.

### Command
```bash
docker run -it ubuntu
```

| Part | Meaning |
|------|---------|
| `docker run` | Create and start a container |
| `-i` | **Interactive**: keep input open so you can type |
| `-t` | Allocate a **TTY** (a terminal) |
| `ubuntu` | The image name (downloaded automatically if missing) |

### Try it inside the container
```bash
cat /etc/os-release     # shows Ubuntu version
apt update && apt install -y curl
ls /
exit                    # leave and stop the container
```

### Run a single command and exit
```bash
docker run ubuntu echo "Hello from container"
```

> **Note:** Anything you install inside a container vanishes when the container is deleted. Containers are **ephemeral** (short-lived by design). Section 11 (Volumes) shows how to keep data.

### Takeaway
`docker run -it <image>` gives you a live terminal inside an isolated environment.

---

## 5. Multiple Containers

### Core intuition
Each container is an independent mini-computer. You can start many at once from the same image, and they will not disturb each other.

### Commands
```bash
# Start containers in the background (-d = detached)
docker run -d --name web1 nginx
docker run -d --name web2 nginx

docker ps                  # see both running
docker logs web1           # view output of a container
docker stop web1           # gracefully stop
docker start web1          # start again
docker rm web1             # delete a stopped container
docker rm -f web2          # force-delete a running one

docker exec -it web2 bash  # open a shell INSIDE a running container
```

```mermaid
flowchart LR
    Host[Your Machine] --> W1[web1: nginx]
    Host --> W2[web2: nginx]
    Host --> U1[dev: ubuntu]
```

### Takeaway
Use `-d` to run in the background, `--name` to label, and `docker exec` to enter a running container.

---

## 6. Port Mappings

### Core intuition
A container has its own private network. If nginx listens on port 80 *inside* the container, your browser cannot reach it from outside, as it is sealed in.
**Port mapping** is like cutting a door in the wall: *"Anyone knocking on my laptop's port 8080, forward them to the container's port 80."*

```mermaid
flowchart LR
    Browser[Browser<br/>localhost:8080] -->|host port 8080| Docker{{Docker}}
    Docker -->|container port 80| N[nginx container]
```

### Command
```bash
docker run -d -p 8080:80 --name myweb nginx
#                 ^    ^
#           host port  container port   (HOST:CONTAINER)
```

Now open <http://localhost:8080> and you will see the nginx welcome page.

```bash
# Map to a random free host port
docker run -d -P nginx

# Check the mapping
docker port myweb
```

### Takeaway
`-p HOST:CONTAINER` exposes a container's port to your machine. Remember the order: **outside:inside**.

---

## 7. Environment Variables

### Core intuition
Environment variables are **settings passed from outside** (passwords, ports, modes) so the same image behaves differently in dev, test, and production, without editing code.

**Analogy in C:** like passing arguments to `main(int argc, char *argv[])`, but through the environment instead.

### Commands
```bash
# Pass one variable with -e
docker run -e MY_NAME=Snow ubuntu printenv MY_NAME

# Real example: PostgreSQL needs a password
docker run -d \
  --name mydb \
  -e POSTGRES_USER=admin \
  -e POSTGRES_PASSWORD=secret123 \
  -e POSTGRES_DB=shop \
  -p 5432:5432 \
  postgres

# Pass many variables from a file
docker run --env-file .env ubuntu printenv
```

`.env` file:
```env
PORT=3000
NODE_ENV=production
```

### Reading it in code
```js
// Node.js
const port = process.env.PORT || 3000;
```
```python
# Python
import os
port = os.environ.get("PORT", "3000")
```
```c
// C
#include <stdlib.h>
char *port = getenv("PORT");
```

> ⚠️ Never hard-code secrets in a Dockerfile or commit `.env` to Git.

### Takeaway
`-e KEY=value` or `--env-file` configures a container at run time.

---

## 8. Dockerization of a Node.js Application

### Core intuition
"Dockerizing" means writing a **Dockerfile**, a recipe that tells Docker how to build an image of your app.

### Sample project

```
my-node-app/
├── Dockerfile
├── .dockerignore
├── package.json
└── index.js
```

**`index.js`**
```js
const express = require("express");
const app = express();
const PORT = process.env.PORT || 3000;

app.get("/", (req, res) => {
  res.send("Hello from Dockerized Node.js! 🐳");
});

app.listen(PORT, () => console.log(`Server running on port ${PORT}`));
```

**`package.json`**
```json
{
  "name": "my-node-app",
  "version": "1.0.0",
  "main": "index.js",
  "scripts": { "start": "node index.js" },
  "dependencies": { "express": "^4.19.0" }
}
```

### 8.1 Dockerfile

```dockerfile
# 1. Start from an existing image that already has Node installed
FROM node:20-alpine

# 2. Create and move into a working folder inside the image
WORKDIR /app

# 3. Copy dependency files first (important for caching, see 8.2)
COPY package*.json ./

# 4. Install dependencies
RUN npm install

# 5. Copy the rest of the source code
COPY . .

# 6. Document the port the app uses
EXPOSE 3000

# 7. Command to run when the container starts
CMD ["npm", "start"]
```

| Instruction | Purpose |
|-------------|---------|
| `FROM` | Base image to build on |
| `WORKDIR` | Sets the current directory inside the image |
| `COPY` | Copies files from your machine into the image |
| `RUN` | Runs a command **during build** (e.g., install packages) |
| `EXPOSE` | Documents the port (does not publish it) |
| `CMD` | Command run **when the container starts** |

**`.dockerignore`** (keeps junk out of the image)
```
node_modules
npm-debug.log
.git
.env
```

**Build and run**
```bash
docker build -t my-node-app .          # -t = tag (name) the image
docker run -d -p 3000:3000 my-node-app
```
Visit <http://localhost:3000>.

```mermaid
flowchart LR
    DF[Dockerfile] -->|docker build| IMG[(Image)]
    IMG -->|docker run| CON[Container]
```

### 8.2 Caching Layers

#### Core intuition
Every instruction in a Dockerfile creates a **layer**, like a stack of transparent sheets. Docker **caches** each layer. If nothing changed in a step (and all steps above it), Docker reuses the saved result instead of redoing it, which makes rebuilds very fast.

**The catch:** once one layer changes, **every layer after it is rebuilt**.

```mermaid
flowchart TD
    L1[FROM node:20-alpine] --> L2[WORKDIR /app]
    L2 --> L3[COPY package*.json]
    L3 --> L4[RUN npm install]
    L4 --> L5[COPY . .]
    L5 --> L6[CMD npm start]
```

#### ❌ Bad ordering (slow)
```dockerfile
COPY . .            # any code change invalidates the cache here...
RUN npm install     # ...so packages reinstall EVERY time
```

#### ✅ Good ordering (fast)
```dockerfile
COPY package*.json ./   # changes rarely
RUN npm install         # cached unless package.json changes
COPY . .                # changes often, placed LAST
```

> **Rule of thumb:** put things that change **least** at the top and things that change **most** at the bottom.

### 8.3 Publishing to Docker Hub

**Docker Hub** is like GitHub, but for images.

```bash
# 1. Create a free account at https://hub.docker.com
# 2. Log in from the terminal
docker login

# 3. Tag your image as <username>/<repo>:<version>
docker tag my-node-app yourusername/my-node-app:1.0

# 4. Push it
docker push yourusername/my-node-app:1.0
```

Anyone in the world can now run your app:
```bash
docker pull yourusername/my-node-app:1.0
docker run -p 3000:3000 yourusername/my-node-app:1.0
```

### Takeaway
Dockerfile → `docker build` → Image → `docker push` → Hub. Order layers from least to most frequently changed.

---

## 9. Docker Compose

### Core intuition
Real apps have several parts: a Node server, a database, a cache. Starting each with a long `docker run ...` command is tedious and error-prone.
**Docker Compose** lets you describe the **entire multi-container app in one YAML file** and start it with one command.

**Analogy:** `docker run` is playing one instrument. `docker compose` is the conductor leading the whole orchestra.

### 9.1 Services

A **service** is one container definition (for example `app`, `db`).

**`docker-compose.yml`**
```yaml
services:
  app:
    build: .                 # build from the Dockerfile in this folder
    ports:
      - "3000:3000"          # 9.2 Port mapping
    environment:             # 9.3 Environment variables
      - PORT=3000
      - DB_HOST=db
      - DB_USER=admin
      - DB_PASSWORD=secret123
    depends_on:
      - db                   # start db before app

  db:
    image: postgres:16       # use a ready-made image
    environment:
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: secret123
      POSTGRES_DB: shop
    ports:
      - "5432:5432"
```

```mermaid
flowchart LR
    U[Browser] -->|3000| A[app service]
    A -->|db:5432| D[(db service)]
```

> Inside Compose, services reach each other **by service name**. The app connects to host `db`, not `localhost`.

### 9.2 Port Mapping
Same `HOST:CONTAINER` rule as before, written as a list under `ports:`.
```yaml
ports:
  - "8080:80"
```

### 9.3 Environment Variables
Three ways:
```yaml
# a) inline list
environment:
  - NODE_ENV=production

# b) key-value map
environment:
  NODE_ENV: production

# c) from a file
env_file:
  - .env
```

### Commands
```bash
docker compose up            # build (if needed) and start everything
docker compose up -d         # same, in background
docker compose up --build    # force rebuild images
docker compose ps            # list services
docker compose logs -f app   # follow logs of one service
docker compose down          # stop and remove containers + network
docker compose down -v       # ...also delete volumes (data!)
```

### Takeaway
One `docker-compose.yml` + `docker compose up` = your whole stack running.

---
