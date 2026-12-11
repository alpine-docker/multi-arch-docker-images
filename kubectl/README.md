# alpine/kubectl

[If enjoy, please consider buying me a coffee.](https://www.buymeacoffee.com/ozbillwang)

Alpine-based image with kubectl

This image provides a minimal Alpine Linux container with kubectl installed, supporting multiple architectures.

## Repository

The source for this image is available on GitHub:
https://github.com/alpine-docker/multi-arch-docker-images/blob/master/kubectl/Dockerfile

## Usage

* with `docker run`
```console
$ docker run --rm alpine/kubectl version --client
```

Or use it as alias command

```console
$ alias kubectl='docker run --rm -v ~/.kube:/root/.kube -v $(pwd):/workspace -w /workspace alpine/kubectl'
$ kubectl get pods
```

* With `docker-compose.yml`

```yaml
version: '3'
services:
  kubectl:
    image: alpine/kubectl
    volumes:
      - ~/.kube:/root/.kube
      - .:/workspace
    working_dir: /workspace
    command: get pods
```

## Features

- Multi-architecture support (amd64, arm64, arm, s390x, ppc64le)
- Latest stable kubectl version (overridable with the `KUBECTL_VERSION` build argument)
- Minimal Alpine Linux base image, with all packages upgraded at build time
- kubectl binary verified against the official SHA-256 checksum
- Kubectl configuration volume mounting support

## Common Commands

```console
# Get cluster info
$ docker run --rm -v ~/.kube:/root/.kube alpine/kubectl cluster-info

# Get all pods
$ docker run --rm -v ~/.kube:/root/.kube alpine/kubectl get pods --all-namespaces

# Apply a configuration
$ docker run --rm -v ~/.kube:/root/.kube -v $(pwd):/workspace -w /workspace alpine/kubectl apply -f deployment.yaml

# Get nodes
$ docker run --rm -v ~/.kube:/root/.kube alpine/kubectl get nodes

# Describe a pod
$ docker run --rm -v ~/.kube:/root/.kube alpine/kubectl describe pod <pod-name>
```

## Configuration

To use kubectl with your Kubernetes cluster, you need to mount your kubeconfig file:

```console
$ docker run --rm -v ~/.kube:/root/.kube alpine/kubectl get nodes
```

Or if your kubeconfig is in a different location:

```console
$ docker run --rm -v /path/to/your/kubeconfig:/root/.kube/config alpine/kubectl get nodes
```

## Build a specific kubectl version

By default the image is built with the latest stable kubectl from https://dl.k8s.io/release/stable.txt.
Set `KUBECTL_VERSION` to build another release, for example to refresh an older minor series:

```console
$ docker buildx build --pull --no-cache \
    --platform linux/amd64,linux/arm64 \
    --build-arg KUBECTL_VERSION=v1.36.8 \
    -t alpine/kubectl:1.36.8 kubectl/
```
