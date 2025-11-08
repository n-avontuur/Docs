# Quick WSL + Docker Setup

## 1. Install WSL & Ubuntu

Open **PowerShell** as Admin:

```powershell
wsl --install
```

* Restart if needed.
* Launch Ubuntu and set your Linux username/password.
* Check WSL version:

```bash
wsl --list --verbose
```

---

## 2. Update Ubuntu

```bash
sudo apt update && sudo apt upgrade -y
```

---

## 3. Install Docker

```bash
sudo apt install -y apt-transport-https ca-certificates curl software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io
sudo service docker start
sudo usermod -aG docker $USER
```

> Log out/in or restart Ubuntu for Docker group changes.

---

## 4. Test Docker

```bash
docker run hello-world
```

---

## 5. Docker registry
The registry on the NAS is not HTTPS, but HTTP there for you need to add the IP to the unsecure list.

### synology
```bash
# open file
    vi /etc/docker/daemon.json
# Add the following lines to the file:
    {
    "insecure-registries": ["192.168.51.10:5002"]
    }
# restart service
    sudo synosystemctl restart pkgctl-ContainerManager
```

### normal
```bash
# open file
    sudo nano /etc/docker/daemon.json

# Add the following lines to the file:
    {
    "insecure-registries": ["192.168.51.10:5002"]
    }
    
# restart service
    sudo service docker restart
```
And restart 

## 5. Optional: Docker Desktop Integration

* Install [Docker Desktop](https://www.docker.com/products/docker-desktop) on Windows.
* Enable **WSL 2 integration** in settings.
* Use `docker` directly in Ubuntu terminal.

---

✅ Docker is ready to use inside WSL!

---


## 6. One-liner install script

One-liner script you can copy-paste into PowerShell (Admin) to set up WSL, Ubuntu, and Docker in one go. This assumes Windows 10/11 with WSL 2 support:

```bash
wsl --install -d Ubuntu && wsl -d Ubuntu -- bash -c "sudo apt update && sudo apt upgrade -y && sudo apt install -y apt-transport-https ca-certificates curl software-properties-common && curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg && echo 'deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable' | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null && sudo apt update && sudo apt install -y docker-ce docker-ce-cli containerd.io && sudo service docker start && sudo usermod -aG docker \$USER && echo 'Setup complete! Please restart Ubuntu for Docker group changes to take effect.'"
```