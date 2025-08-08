# Docker Setup

This setup was AI-generated using OpenRouter and the meta-llama/llama-3-8b-instruct model.

```
Here is the Docker installation bash script for Ubuntu 22.04:
```bash
#!/bin/bash

# Update the package list
sudo apt update

# Install Docker Engine
sudo apt install -y docker-ce

# Install Docker CLI
sudo apt install -y docker-ce-cli

# Install Docker Compose plugin
sudo apt install -y docker-compose

# Enable the Docker service
sudo systemctl enable docker

# Start the Docker service
sudo systemctl start docker

# Verify Docker installation
docker --version

# Verify Docker CLI installation
docker version

# Verify Docker Compose installation
docker-compose --version
```
Note: You may need to add `sudo` to the beginning of each command if you're running the script as a non-root user.
```
