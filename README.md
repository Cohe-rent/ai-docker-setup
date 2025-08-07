# Docker Setup

This setup was AI-generated using OpenRouter and the meta-llama/llama-3-8b-instruct model.

```
Here is a Docker installation bash script for Ubuntu 22.04:

```bash
#!/bin/bash

# Update the package list
sudo apt update

# Install required packages
sudo apt install -y apt-transport-https ca-certificates curl software-properties-common

# Add Docker repository
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

# Add Docker repository to sources list
sudo add-apt-repository 'deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable'

# Update package list
sudo apt update

# Install Docker Engine, Docker CLI, and Docker Compose plugin
sudo apt install -y docker-ce docker-ce-cli docker-compose-plugin

# Start Docker service
sudo systemctl start docker

# Enable Docker service to start at boot
sudo systemctl enable docker

# Verify Docker installation
sudo docker --version

# Verify Docker Compose installation
sudo docker-compose --version
```

You can save this script to a file (e.g., `install_docker.sh`), make it executable with `chmod +x install_docker.sh`, and then run it with `./install_docker.sh`.
```
