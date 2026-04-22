# Deployment Plan: Docker → DockerHub → AWS ECR → EC2

## Overview
Build a Docker image locally, push it to DockerHub and AWS ECR using a GitHub Actions workflow, then pull and run it on an EC2 instance.

---

## Phase 1 — Docker Setup (Local)

### Step 1 — Create `Dockerfile`
At the project root, create `Dockerfile`:
```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt gunicorn

COPY . .
RUN python setup.py install

EXPOSE 8080

CMD ["gunicorn", "--bind", "0.0.0.0:8080", "app:application"]
```

### Step 2 — Create `.dockerignore`
Prevents unnecessary files from being copied into the image:
```
venv/
.git/
.github/
logs/
data/
__pycache__/
*.pyc
.DS_Store
CLAUDE.md
PLAN.md
PLAN_EC2.md
```

### Step 3 — Test the image locally
```bash
docker build -t mlops-student-performance .
docker run -p 8080:8080 mlops-student-performance
# Open http://localhost:8080/predict to verify
```

---

## Phase 2 — GitHub Actions Workflow

### Step 4 — Add GitHub Secrets
Go to your GitHub repo → **Settings** → **Secrets and variables** → **Actions** → **New repository secret**. Add:

| Secret name | Value |
|---|---|
| `DOCKERHUB_USERNAME` | Your DockerHub username |
| `DOCKERHUB_TOKEN` | DockerHub access token (DockerHub → Account Settings → Security) |
| `AWS_ACCESS_KEY_ID` | IAM user access key |
| `AWS_SECRET_ACCESS_KEY` | IAM user secret key |
| `AWS_REGION` | e.g. `us-east-1` |

### Step 5 — Create AWS ECR Repository
1. Go to **AWS Console** → **ECR** → **Create repository**
2. Name: `mlops-student-performance`
3. Keep it **Private**
4. Note the repository URI (you'll need it)

### Step 6 — Create `.github/workflows/docker.yml`
```yaml
name: Build and Push Docker Image

on:
  push:
    branches:
      - main

jobs:
  build-and-push:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      # ── DockerHub ──────────────────────────────────────────
      - name: Login to DockerHub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      - name: Build and push to DockerHub
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: ${{ secrets.DOCKERHUB_USERNAME }}/mlops-student-performance:latest

      # ── AWS ECR ────────────────────────────────────────────
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ secrets.AWS_REGION }}

      - name: Login to AWS ECR
        id: ecr-login
        uses: aws-actions/amazon-ecr-login@v2

      - name: Build and push to AWS ECR
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: ${{ steps.ecr-login.outputs.registry }}/mlops-student-performance:latest
```

### Step 7 — Commit and push
```bash
git add Dockerfile .dockerignore .github/workflows/docker.yml
git commit -m "add Dockerfile and GitHub Actions workflow"
git push
```
GitHub Actions will automatically trigger and push the image to both DockerHub and ECR.

---

## Phase 3 — Deploy on EC2

### Step 8 — Launch EC2 Instance
1. Go to **EC2** → **Launch instance**
   - AMI: **Ubuntu 22.04 LTS**
   - Instance type: `t2.micro`
   - Key pair: create/download `.pem` file
   - Security group inbound rules:
     | Port | Source |
     |---|---|
     | 22 (SSH) | My IP |
     | 80 (HTTP) | Anywhere |
     | 8080 | Anywhere (for testing) |

### Step 9 — Install Docker on EC2
```bash
ssh -i mlops-key.pem ubuntu@<PUBLIC_IP>

sudo apt update && sudo apt upgrade -y
sudo apt install docker.io -y
sudo systemctl start docker
sudo systemctl enable docker
sudo usermod -aG docker ubuntu
# Log out and back in for group change to take effect
```

### Step 10 — Authenticate and Pull Image

**From DockerHub:**
```bash
docker pull <DOCKERHUB_USERNAME>/mlops-student-performance:latest
```

**From AWS ECR:**
```bash
aws configure   # enter access key, secret, region
aws ecr get-login-password --region us-east-1 | \
  docker login --username AWS --password-stdin <ECR_URI>
docker pull <ECR_URI>/mlops-student-performance:latest
```

### Step 11 — Run the Container
```bash
docker run -d -p 8080:8080 --name mlops \
  --restart unless-stopped \
  <IMAGE_URI>/mlops-student-performance:latest
```
Open `http://<PUBLIC_IP>:8080/predict` to verify.

---

## Ongoing Deployments
When you push new code to `main`, GitHub Actions rebuilds and pushes the image. To update EC2:
```bash
docker pull <IMAGE_URI>/mlops-student-performance:latest
docker stop mlops && docker rm mlops
docker run -d -p 8080:8080 --name mlops --restart unless-stopped <IMAGE_URI>/mlops-student-performance:latest
```

---

## Summary
```
git push → GitHub Actions → build image → DockerHub + ECR
                                                  ↓
                                          EC2: docker pull + run
```
