
# 🐳 Docker Advanced – Single-Stage vs Multi-Stage Builds

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![DevOps](https://img.shields.io/badge/DevOps-90Days-orange?style=for-the-badge)

## 📌 Project Overview

This project is part of my **#90DaysOfDevOps** learning journey, where I explored advanced Docker concepts through practical implementation.

I used the existing DevBoard application and created my single-stage and multi-stage Dockerfiles to understand containerization, dependency management, build stages, and Docker image optimization.

The main objective of this project is to understand how multi-stage Docker builds help reduce image size by separating the build environment from the runtime environment.

---

## 🎯 Learning Objectives

- Understand single-stage and multi-stage Docker builds.
- Containerize an existing application.
- Understand the difference between development and production builds.
- Learn how to use `COPY --from` in Docker.
- Explore lightweight Alpine-based Docker images.
- Reduce Docker image size and unnecessary dependencies.
- Compare actual Docker image sizes.

---

## 🛠️ Technologies Used

- Docker
- Node.js
- npm
- Vite
- Git and GitHub
- Alpine Linux

---

## 📂 Project Setup

Clone the repository:

```bash
git clone https://github.com/Aniket7293a/90DaysOfDevOps-Docker-advance-.git
```

Navigate to the project directory:

```bash
cd 90DaysOfDevOps-Docker-advance-
```

Make sure Docker is installed and running on your system.

---

## 1️⃣ Single-Stage Docker Build

A single-stage Dockerfile uses one base image to install dependencies and run the application.

All application files, dependencies, and development tools remain inside the final Docker image.

### Dockerfile

```dockerfile
# Step 1: Base image
FROM node:23

# Step 2: Set working directory
WORKDIR /app

# Step 3: Copy application files
COPY . .

# Step 4: Install dependencies
RUN npm install

# Step 5: Expose port
EXPOSE 5173

# Step 6: Start the application
CMD ["npm", "run", "dev", "--", "--host", "0.0.0.0", "--port", "5173"]
```

### Dockerfile Explanation

| Instruction | Description |
|---|---|
| `FROM node:23` | Uses Node.js 23 as the base image. |
| `WORKDIR /app` | Creates and sets the working directory. |
| `COPY . .` | Copies application files into the image. |
| `RUN npm install` | Installs project dependencies. |
| `EXPOSE 5173` | Documents the application port. |
| `CMD` | Starts the Vite development server. |

### Build the Docker Image

```bash
docker build -t devboard-singlestage .
```

### Run the Docker Container

```bash
docker run -d -p 5173:5173 devboard-singlestage 
```

Access the application:

http://localhost:5173

### Limitations

- Larger Docker image size.
- Includes development dependencies.
- Contains original application source files.
- Runs a development server instead of an optimized production deployment.

---

## 2️⃣ Multi-Stage Docker Build

A multi-stage Dockerfile uses multiple `FROM` instructions to separate the application build process from the runtime environment.

In this implementation, I used two stages:

- **Builder Stage:** Installs dependencies and builds the application.
- **Runner Stage:** Copies and serves the optimized application files using a lightweight base image.

### Multi-Stage Dockerfile

```dockerfile
# Stage 1: Builder stage
FROM node:23 AS builder

#This will create a folder and make it as pwd 
WORKDIR /app

#This will copy all the code 
COPY . .

#This will install all the packages.
RUN npm install 

#This will create a folder called dist 
RUN npm run build

# Stage 2: Runner stage
FROM node:22-alpine AS runner

WORKDIR /app

COPY package.json .

RUN npm install -g vite

COPY --from=builder /app/dist ./dist

EXPOSE 4173

CMD ["npm", "run", "preview", "--", "--host", "0.0.0.0", "--port", "4173"]
```

### Stage 1: Builder Stage

The builder stage is responsible for preparing and building the application.

| Instruction | Description |
|---|---|
| `FROM node:23 AS builder` | Creates a named build stage using Node.js. |
| `WORKDIR /app` | Sets the working directory. |
| `COPY . .` | Copies application source files. |
| `RUN npm install` | Installs project dependencies. |
| `RUN npm run build` | Builds the optimized application into the `dist` directory. |

### Stage 2: Runner Stage

The runner stage uses a lightweight Node.js Alpine image and receives the built application from the previous stage.

| Instruction | Description |
|---|---|
| `FROM node:22-alpine AS runner` | Uses a lightweight Alpine-based Node.js image. |
| `WORKDIR /app` | Sets the working directory. |
| `COPY package.json .` | Copies the npm script configuration. |
| `RUN npm install -g vite` | Installs Vite globally in the runner stage. |
| `COPY --from=builder /app/dist ./dist` | Copies the built application from the builder stage. |
| `EXPOSE 4173` | Documents the Vite preview port. |
| `CMD` | Starts the Vite preview server. |

### Understanding the Build Command

```dockerfile
RUN npm run build
```

This command executes the build script defined in `package.json`.

Vite processes and optimizes the application and generates static files inside the `dist` directory.

### Understanding COPY --from

```dockerfile
COPY --from=builder /app/dist ./dist
```

This instruction copies the generated build files from the builder stage into the runner stage without copying the entire build environment.

### Build the Docker Image

```bash
docker build -t devboard-multistage -f Dockerfile.multistage .
```

### Run the Docker Container

```bash
docker run -d -p 4173:4173 devboard-multistage
```

Access the application:

http://localhost:4173

---

## 📊 Docker Image Size Comparison

To compare the image sizes, I used:

```bash
docker images
```

### Actual Results

| Docker Image | Disk Usage | Content Size |
|---|---:|---:|
| devboard-singlestage:latest | 1.97 GB | 464 MB |
| devboard-multistage:latest | 396 MB | 98.6 MB |

### Image Optimization Results

| Metric | Result |
|---|---:|
| Original disk usage | 1.97 GB |
| Optimized disk usage | 396 MB |
| Approximate disk usage saved | 1.574 GB |
| Disk usage reduction | 79.9% |
| Content size reduction | 78.8% |

```text
Single-stage  | ████████████████████ | 1.97 GB
Multi-stage   | ████                 | 396 MB
```

By combining a multi-stage build with a lightweight Alpine-based runtime image, I achieved approximately **80% reduction in Docker image disk usage**.

---

## ⚖️ Single-Stage vs Multi-Stage

| Feature | Single-Stage | Multi-Stage |
|---|---|---|
| Base image | node:23 | node:23 and node:22-alpine |
| Number of stages | 1 | 2 |
| Disk usage | 1.97 GB | 396 MB |
| Development dependencies | Included | Builder dependencies left behind |
| Original source code | Included | Not directly copied |
| Server | Vite development server | Vite preview server |
| Port | 5173 | 4173 |
| Image optimization | Limited | Improved |

---

## 🧹 Useful Docker Commands

### List Docker Images

```bash
docker images
```

### List Running Containers

```bash
docker ps
```

### View Container Logs

```bash
docker logs devboard-single
docker logs devboard-multi
```

### Stop Containers

```bash
docker stop devboard-single devboard-multi
```

### Remove Containers

```bash
docker rm devboard-single devboard-multi
```

### Remove Images

```bash
docker rmi devboard-singlestage devboard-multistage
```

---

## 💡 Key Learnings

Through this project, I learned:

- How to containerize an existing application.
- How Docker multi-stage builds work.
- How to transfer files between build stages.
- The difference between `npm install`, `npm run build`, and `npm run preview`.
- How lightweight base images contribute to image optimization.
- Why separating build and runtime environments is important.
- How Docker image optimization can reduce storage and bandwidth requirements.

This practical implementation helped me understand that building a working Docker image is not enough. Optimizing the image is also an important part of DevOps.

---

## 🙏 Credits and Acknowledgements

The original DevBoard application belongs to **Shubham Londhe** and its respective contributors.

- [Original DevBoard Repository](https://github.com/LondheShubham153/devboard)
- [Original Source Commit Used](https://github.com/LondheShubham153/devboard/tree/4d5b5b87abc11b4c3a149f7b03efab3cf302c2a7)

My contributions to this project focus on writing custom Dockerfiles, containerization, multi-stage builds, image optimization, and documenting my practical learnings.

Special thanks to Shubham Londhe for providing learning resources and practical DevOps exercises.

---

## 👨‍💻 About Me

I am currently exploring DevOps through the **#90DaysOfDevOps** challenge, focusing on practical learning and hands-on implementation.

- [GitHub Profile](https://github.com/Aniket7293a)
- [90DaysOfDevOps Learning Journey](https://github.com/Aniket7293a/90DaysOfDevOps)

---

**Learning by doing, one container at a time. 🐳**

#DevOps #Docker #MultiStageBuild #Containerization #90DaysOfDevOps
