# 🐳 Docker Commands & Workflow Guide

A quick reference guide for managing Docker containers, images, and system cleanup — along with steps for building and deploying Docker images.

---

## 🧹 Clean Up Docker & Free C Drive Space

Efficiently remove unused data and reclaim disk space.

```bash
# View Docker disk usage
docker system df

# Remove all unused data (containers, networks, images, build cache)
docker system prune -a

# Check WSL distributions and versions
wsl --list --verbose
```

## 🏗️  Create a docker image

```bash
# Build a Docker image from Dockerfile
docker build -t user_name/project_name .

# Check Docker disk usage
docker system df

# List all Docker images
docker images
```

##🔐 Log In & Run a Container
```bash
# Log in to Docker Hub
docker login

# Run the container
# Example: expose container port 5000 to host port 8888
docker run -p 8888:5000 user_name/project_name

```

## 🏷️ Tag & Push an Image
```bash
# Tag the image properly
docker tag sadmanulhouqe/demo sadmanulhoque/demo

# Push the image to Docker Hub
docker push sadmanulhoque/demo
```

| Task               | Command                                          |
| ------------------ | ------------------------------------------------ |
| Check disk usage   | `docker system df`                               |
| Clean up space     | `docker system prune -a`                         |
| List WSL instances | `wsl --list --verbose`                           |
| Build image        | `docker build -t user_name/project_name .`       |
| Run container      | `docker run -p 8888:5000 user_name/project_name` |
| Tag image          | `docker tag old_name new_name`                   |
| Push image         | `docker push user_name/project_name`             |


---

## 📫 Connect with Me
📧 **Email:** sadmnulhoque21@gmail.com  
🌐 **LinkedIn:** [linkedin.com/in/sadmanul-hoque](https://www.linkedin.com/in/sadmanul-hoque/)  
💾 **GitHub:** [github.com/masterArnob](https://github.com/masterArnob)

---

⭐ *If you like my work, consider giving a star to your favorite repositories!*
