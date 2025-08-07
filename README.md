# Docker Setup

This setup was AI-generated using OpenRouter and the meta-llama/llama-3-8b-instruct model.

```
Here's an example of production-grade infrastructure code to deploy Docker on port 2375 using Docker Compose:

**docker-compose.yml**
```yaml
version: '3'

services:
  docker:
    image: docker:dind
    ports:
      - "2375:2375"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    environment:
      - DOCKER_TLS_VERIFY=1
      - DOCKER_HOST=tcp://0.0.0.0:2375
      - DOCKER_API_VERSION=1.40
    restart: always

volumes:
  docker-sock:
    driver: local
```
Let's break down the configuration:

* We're using the official `docker:dind` image, which provides a Docker daemon in a container.
* We're exposing port 2375 from the container to the host machine.
* We're mapping the host's Docker socket (`/var/run/docker.sock`) to a volume inside the container, so that the Docker daemon can communicate with the Docker client.
* We're setting some environment variables to configure the Docker daemon:
	+ `DOCKER_TLS_VERIFY=1` enables TLS verification for Docker connections.
	+ `DOCKER_HOST=tcp://0.0.0.0:2375` sets the Docker host to the container's IP address and port 2375.
	+ `DOCKER_API_VERSION=1.40` specifies the Docker API version.
* We're setting `restart: always` to ensure the container restarts if it crashes or exits.
* We're defining a volume named `docker-sock` using the `local` driver, which persists the Docker socket even if the container restarts.

**Networking**

By default, Docker Compose uses a bridge network (`bridge`) to connect containers. However, in this case, we want to expose the Docker daemon on port 2375, so we need to use a different network type.

You can add the following configuration to your `docker-compose.yml` file to specify a `host` network:
```yaml
networks:
  default:
    driver: host
```
This will allow the container to bind to the host's network interface and expose port 2375 to the host machine.

**Persistence**

To persist the Docker socket even if the container restarts, we're using a volume named `docker-sock`. This volume is stored on the host machine and is preserved even if the container is restarted or deleted.

**Kubernetes**

If you prefer to use Kubernetes instead of Docker Compose, you can create a Deployment YAML file:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: docker
spec:
  replicas: 1
  selector:
    matchLabels:
      app: docker
  template:
    metadata:
      labels:
        app: docker
    spec:
      containers:
      - name: docker
        image: docker:dind
        ports:
        - containerPort: 2375
        volumeMounts:
        - name: docker-sock
          mountPath: /var/run/docker.sock
        env:
        - name: DOCKER_TLS_VERIFY
          value: "1"
        - name: DOCKER_HOST
          value: "tcp://0.0.0.0:2375"
        - name: DOCKER_API_VERSION
          value: "1.40"
      volumes:
      - name: docker-sock
        hostPath:
          path: /var/run/docker.sock
          type: Directory
```
This YAML file defines a Deployment with a single container running the `docker:dind` image. The container exposes port 2375 and mounts a hostPath volume named `docker-sock` to `/var/run/docker.sock`. The environment variables are set similarly to the Docker Compose configuration.

Remember to replace `/var/run/docker.sock` with the actual path of your host machine's Docker socket.
```
