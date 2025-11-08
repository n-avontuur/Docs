Got it 👍 — you want to include Docker registry setup, build, and push instructions (for both AMD and ARM) inside a clear **README.md**.

Here’s a clean, ready-to-use version:

---

# 🚀 Docker Registry & Build Instructions

## 1. 🧩 Add Private Registry Container

Create a local/private Docker registry accessible externally via **port 5002** (mapped to internal port 5000):

```bash
sudo docker run -d \
  -p 5002:5000 \
  --name registry \
  --restart=always \
  registry:2
```

This sets up a local Docker registry at:

```
http://<RegistryIP>:5002d
```

---

## 2. 🏗️ Build and Push Containers

### Build Command Format

```bash
sudo docker build -t <RegistryIP>:5002/<container_name> <build_location>
```

### Push Command Format

```bash
sudo docker image push <RegistryIP>:5002/<container_name>
```

---

## 3. 🧠 Example: `eftwelkombot`

Move into your project directory:

```bash
cd ~/Documents/GitHub/WelkomNewMembers
```

### 🔹 Build for AMD Architecture

```bash
sudo docker build \
  --platform linux/amd64 \
  -t 192.168.0.226:5002/eftwelkombot:AMD .
sudo docker push 192.168.0.226:5002/eftwelkombot:AMD
```

### 🔹 Build for ARM (Embedded)

```bash
docker build \
  --platform linux/arm64 \
  -t 192.168.0.226:5002/eftwelkombot:ARM:1.0.0 .
docker push 192.168.0.226:5002/eftwelkombot:ARM:1.0.0
```

---

## 4. 🧰 Example Automation Script

Create a helper script, e.g. `build_and_push.sh`:

```bash
#!/bin/bash

# Set variables
IMAGE_NAME="eftwelkombot"
IMAGE_TAG="AMD"
DOCKERFILE_PATH="~/Desktop/Github/WelkomNewMembers"
REGISTRY_IP="192.168.51."
REGISTRY_PORT="5002"

# Update project
git pull

# Build Docker image
docker build -t "${REGISTRY_IP}:${REGISTRY_PORT}/${IMAGE_NAME}:${IMAGE_TAG}" -f "$DOCKERFILE_PATH/Dockerfile" .

# Login (if required)
# docker login ${REGISTRY_IP}:${REGISTRY_PORT}

# Push image
docker push "${REGISTRY_IP}:${REGISTRY_PORT}/${IMAGE_NAME}:${IMAGE_TAG}"

echo "✅ Docker image pushed to ${REGISTRY_IP}:${REGISTRY_PORT}/${IMAGE_NAME}:${IMAGE_TAG}"
```

Make it executable:

```bash
chmod +x build_and_push.sh
```

Run it:

```bash
./build_and_push.sh
```

---

Would you like me to also include **steps for pulling and running** the image from the registry (e.g., on another VM or device)?
That would complete the README nicely.
