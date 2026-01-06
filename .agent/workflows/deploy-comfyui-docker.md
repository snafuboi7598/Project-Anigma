---
description: Deploy ComfyUI Docker image to Docker Hub
---

# Deploy ComfyUI to Docker Hub

This workflow guides you through building and deploying the ComfyUI Docker image to Docker Hub.

## Prerequisites

1. Ensure Docker Desktop is installed and running
2. Have a Docker Hub account ready
3. Make sure you're in the ComfyUI directory

## Steps

### 1. Verify Docker Installation

```bash
docker --version
docker info
```

### 2. Login to Docker Hub

```bash
docker login
```

Enter your Docker Hub username and password when prompted.

### 3. Set Your Docker Hub Username

**Windows (PowerShell):**
```powershell
$env:DOCKER_USERNAME = "your-dockerhub-username"
```

**Linux/Mac:**
```bash
export DOCKER_USERNAME=your-dockerhub-username
```

### 4. Build the Docker Image

// turbo
```bash
cd ComfyUI
docker build -t comfyui:latest .
```

This will take several minutes as it downloads dependencies and builds the image.

### 5. Tag the Image

```bash
docker tag comfyui:latest $env:DOCKER_USERNAME/comfyui:latest
```

### 6. Push to Docker Hub

```bash
docker push $env:DOCKER_USERNAME/comfyui:latest
```

### 7. Verify the Upload

Visit `https://hub.docker.com/r/your-username/comfyui` to verify the image was uploaded successfully.

## Alternative: Use the Deployment Script

**Windows:**
```powershell
.\deploy-docker.ps1
```

**Linux/Mac:**
```bash
chmod +x deploy-docker.sh
./deploy-docker.sh
```

## Running the Deployed Image

Once deployed, you or anyone else can run the image:

```bash
docker pull your-username/comfyui:latest
docker run -d --name comfyui --gpus all -p 8188:8188 your-username/comfyui:latest
```

Access ComfyUI at: http://localhost:8188

## Troubleshooting

- **Docker not running**: Start Docker Desktop
- **Permission denied**: Run PowerShell as Administrator
- **GPU not detected**: Install NVIDIA Container Toolkit
- **Build fails**: Check your internet connection and Docker disk space
