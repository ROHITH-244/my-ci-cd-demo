# Repository Setup Guide

This guide walks you through creating a GitHub repository and setting up the CI/CD pipeline.

## Step 1: Create a GitHub Repository

1. **Sign in to GitHub**
   - Go to [github.com](https://github.com) and sign in to your account
   - If you don't have an account, create one first

2. **Create a New Repository**
   - Click the "+" icon in the top right corner of the navigation bar
   - Select "New repository" from the dropdown menu

3. **Configure Repository Settings**
   - **Repository name**: Enter a name (e.g., `my-ci-cd-demo`)
   - **Description**: Optionally add a description (e.g., "Demo CI/CD pipeline with Docker and Kubernetes")
   - **Public/Private**: Choose Public (free) or Private
   - **Initialize**: Leave all checkboxes unchecked (we'll push our existing code)
   - Click "Create repository"

## Step 2: Connect Local Repository to GitHub

1. **Open Terminal/Command Prompt**
   - Navigate to your project directory:
   ```bash
   cd c:\Users\DELL\my-ci-cd-demo
   ```

2. **Initialize Git (if not already done)**
   ```bash
   git init
   ```

3. **Add Remote Origin**
   - Replace `YOUR_USERNAME` with your GitHub username
   - Replace `REPO_NAME` with your repository name
   ```bash
   git remote add origin https://github.com/YOUR_USERNAME/REPO_NAME.git
   ```

4. **Verify Remote**
   ```bash
   git remote -v
   ```
   You should see:
   ```
   origin  https://github.com/YOUR_USERNAME/REPO_NAME.git (fetch)
   origin  https://github.com/YOUR_USERNAME/REPO_NAME.git (push)
   ```

## Step 3: Push Code to GitHub

1. **Stage All Files**
   ```bash
   git add .
   ```

2. **Commit Changes**
   ```bash
   git commit -m "Initial CI/CD pipeline setup"
   ```

3. **Set Main Branch**
   ```bash
   git branch -M main
   ```

4. **Push to GitHub**
   ```bash
   git push -u origin main
   ```

## Step 4: Verify Repository Contents

After pushing, you can navigate to your repository on GitHub to verify all files are present:

1. **Go to Your Repository**
   - Open your browser and go to: `https://github.com/YOUR_USERNAME/REPO_NAME`

2. **Verify File Structure**
   You should see:
   ```
   my-ci-cd-demo/
   ├─ app/
   │  └─ main.py
   ├─ Dockerfile
   ├─ k8s/
   │  ├─ deployment.yaml
   │  └─ service.yaml
   ├─ .github/
   │  └─ workflows/
   │     └─ ci-cd.yml
   ├─ TOKEN_CREATION.md
   ├─ REPOSITORY_SETUP.md
   └─ README.md
   ```

## Step 5: Configure GitHub Secrets

As explained in [TOKEN_CREATION.md](TOKEN_CREATION.md):

1. **Navigate to Repository Settings**
   - On your repository page, click "Settings" tab

2. **Access Secrets**
   - In the left sidebar, click "Secrets and variables" → "Actions"

3. **Add Repository Secrets**
   - Click "New repository secret" and add:
     - `DOCKERHUB_USERNAME`: Your Docker Hub username
     - `DOCKERHUB_TOKEN`: Access token from Docker Hub
     - `KUBECONFIG`: Full content of your kubeconfig file

## Step 6: Trigger the CI/CD Pipeline

1. **Make a Test Commit**
   ```bash
   # Make a small change (optional)
   echo "# My CI/CD Demo" >> README.md
   
   # Stage and commit
   git add README.md
   git commit -m "Test CI/CD trigger"
   
   # Push to trigger pipeline
   git push origin main
   ```

2. **Monitor the Workflow**
   - Go to your GitHub repository
   - Click "Actions" tab
   - You should see the workflow running

## Troubleshooting

### Common Issues:

1. **Authentication Errors**
   - Ensure you're using the correct GitHub credentials
   - Check that your remote URL is correct

2. **Permission Denied**
   - Verify you have write access to the repository
   - Check that you're logged into the correct GitHub account

3. **Remote Already Exists**
   - If you see "remote origin already exists":
   ```bash
   git remote set-url origin https://github.com/YOUR_USERNAME/REPO_NAME.git
   ```

4. **Branch Name Issues**
   - If you get branch name conflicts:
   ```bash
   git branch -M main
   ```

### Repository Navigation Tips:

1. **Quick Access**
   - Bookmark your repository URL for easy access
   - The URL format is: `https://github.com/YOUR_USERNAME/REPO_NAME`

2. **Important Sections**
   - **Code**: View your files
   - **Actions**: Monitor CI/CD workflows
   - **Settings**: Configure repository options and secrets
   - **Insights**: View commit history and statistics

By following these steps, you'll have successfully created a GitHub repository and set up the complete CI/CD pipeline for your application.