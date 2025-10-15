# Token Creation Guide for CI/CD Pipeline

This guide explains how to create the necessary tokens for your CI/CD pipeline to work with Docker Hub and Kubernetes.

## Docker Hub Token Creation

1. **Log in to Docker Hub**
   - Go to [hub.docker.com](https://hub.docker.com) and log in to your account

2. **Navigate to Account Settings**
   - Click on your profile icon in the top right corner
   - Select "Account Settings" from the dropdown menu

3. **Access Security Settings**
   - In the left sidebar, click on "Security"

4. **Create Access Token**
   - Click the "New Access Token" button
   - Give your token a descriptive name (e.g., "CI/CD Pipeline")
   - Select the appropriate permissions:
     - For this demo, "Read & Write" is sufficient
   - Click "Generate"

5. **Save Your Token**
   - Copy the generated token immediately (it won't be shown again)
   - Store it securely as `DOCKERHUB_TOKEN` in your GitHub repository secrets

## GitHub Personal Access Token (Optional)

If you're using GitHub Container Registry (GHCR) instead of Docker Hub:

1. **Go to GitHub Settings**
   - Click on your profile photo in the top right
   - Select "Settings"

2. **Developer Settings**
   - In the left sidebar, scroll down and click "Developer settings"
   - Click "Personal access tokens"
   - Click "Tokens (classic)" or "Fine-grained tokens"

3. **Generate New Token**
   - Click "Generate new token" (for classic) or "Generate new token (classic)"
   - Give your token a descriptive name (e.g., "CI/CD Pipeline")
   - Set expiration period according to your security policy

4. **Select Scopes**
   - For Docker image operations, select:
     - `write:packages` - Upload packages to GitHub Packages
     - `read:packages` - Download packages from GitHub Packages
     - `delete:packages` - Delete packages (optional)
     - `repo` - Full control of private repositories (needed for GitHub Actions)

5. **Generate and Save**
   - Click "Generate token"
   - Copy the token immediately and store it securely

## Kubernetes KUBECONFIG

For the Kubernetes configuration:

1. **Locate Your Kubeconfig File**
   - Usually located at `~/.kube/config` on your local machine
   - May be provided by your cloud provider (AWS, GCP, Azure, etc.)

2. **Prepare for GitHub Secrets**
   - The entire kubeconfig file content needs to be stored as `KUBECONFIG` secret
   - Ensure it contains the correct cluster credentials and certificates

3. **Security Considerations**
   - Create a dedicated service account for CI/CD operations
   - Limit permissions to only what's needed for deployment
   - Consider using temporary credentials when possible

## Adding Secrets to GitHub Repository

1. **Navigate to Repository Settings**
   - Go to your GitHub repository
   - Click "Settings" tab

2. **Access Secrets**
   - In the left sidebar, click "Secrets and variables"
   - Click "Actions"

3. **Add Repository Secrets**
   - Click "New repository secret"
   - Add each secret with the following names:
     - `DOCKERHUB_USERNAME` - Your Docker Hub username
     - `DOCKERHUB_TOKEN` - Token generated from Docker Hub
     - `KUBECONFIG` - Full content of your kubeconfig file

4. **Verify Secrets**
   - Ensure all three secrets appear in the list
   - Confirm they have green checkmarks indicating they're properly configured

## Testing Your Setup

After adding the secrets, you can test your setup by pushing a new commit to the main branch. The GitHub Actions workflow will automatically trigger and attempt to:

1. Build your Docker image
2. Push it to Docker Hub
3. Deploy to your Kubernetes cluster

Check the Actions tab in your repository to monitor the workflow progress and troubleshoot any issues.