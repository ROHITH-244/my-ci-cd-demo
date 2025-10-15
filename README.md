# CI/CD Demo: Build → Push → Deploy to Kubernetes

This project demonstrates a complete CI/CD pipeline that:
1. Builds a Docker image from a simple Python application
2. Pushes the image to Docker Hub
3. Deploys the application to a Kubernetes cluster

## Project Structure

```
my-ci-cd-demo/
├─ app/
│  └─ main.py              # Simple Python HTTP server
├─ Dockerfile              # Docker configuration
├─ k8s/
│  ├─ deployment.yaml      # Kubernetes deployment manifest
│  └─ service.yaml         # Kubernetes service manifest
├─ .github/
│  └─ workflows/
│     └─ ci-cd.yml         # GitHub Actions workflow
├─ TOKEN_CREATION.md       # Guide for creating required tokens
├─ REPOSITORY_SETUP.md     # Guide for creating GitHub repository
└─ README.md               # This file
```

## Prerequisites

1. Docker Hub account (or GitHub account for GHCR)
2. Kubernetes cluster (local like minikube, or cloud provider)
3. GitHub account for repository hosting

## Setup Instructions

### 1. Create GitHub Repository

First, create a GitHub repository for this project by following the detailed instructions in [REPOSITORY_SETUP.md](REPOSITORY_SETUP.md):

1. Sign in to GitHub
2. Create a new repository
3. Connect your local repository to the GitHub repository
4. Push the code to GitHub

### 2. Local Testing

First, test the application locally:

```bash
# Build the Docker image
docker build -t my-demo:local .

# Run the container
docker run --rm -p 8080:8080 my-demo:local

# Visit http://localhost:8080 to verify it works
```

### 3. Configure GitHub Secrets

Follow the detailed instructions in [TOKEN_CREATION.md](TOKEN_CREATION.md) to create and configure the required secrets:

- `DOCKERHUB_USERNAME` - Your Docker Hub username
- `DOCKERHUB_TOKEN` - Access token for Docker Hub
- `KUBECONFIG` - Full content of your Kubernetes config file

### 4. Deploy to GitHub

If you haven't already pushed your code:

```bash
git add .
git commit -m "Initial CI/CD pipeline setup"
git branch -M main
git remote add origin git@github.com:YOUR_USERNAME/ci-cd-demo.git
git push -u origin main
```

## How It Works

The GitHub Actions workflow (`.github/workflows/ci-cd.yml`) automatically triggers on pushes to the `main` branch and performs these steps:

1. Checks out the code
2. Sets up Docker Buildx
3. Logs in to Docker Hub
4. Builds and pushes the Docker image with a tag based on the commit SHA
5. Installs kubectl
6. Configures Kubernetes access using the KUBECONFIG secret
7. Updates the deployment manifest with the correct image tag
8. Deploys to Kubernetes
9. Verifies the deployment

## Monitoring

Check the Actions tab in your GitHub repository to monitor the workflow execution and view logs.

## Verification

After successful deployment, verify your application is running:

```bash
# Check pods
kubectl get pods -l app=ci-cd-demo

# Check service
kubectl get svc ci-cd-demo -o wide

# Access the application (NodePort service)
# Visit http://<node-ip>:<nodePort>
```

## Best Practices Implemented

- Uses commit SHA for Docker image tags for traceability
- Sets `imagePullPolicy: Always` to ensure latest images
- Stores sensitive information in GitHub secrets
- Includes rollout status checking
- Provides comprehensive logging for verification

## Customization

To adapt this pipeline for your own projects:

1. Modify [app/main.py](file:///c%3A/Users/DELL/my-ci-cd-demo/app/main.py) with your application code
2. Update [Dockerfile](file:///c%3A/Users/DELL/my-ci-cd-demo/Dockerfile) as needed for your application
3. Adjust the Kubernetes manifests in [k8s/](file:///c%3A/Users/DELL/my-ci-cd-demo/k8s/) for your deployment needs
4. Update the workflow in [.github/workflows/ci-cd.yml](file:///c%3A/Users/DELL/my-ci-cd-demo/.github/workflows/ci-cd.yml) for different registries or deployment strategies