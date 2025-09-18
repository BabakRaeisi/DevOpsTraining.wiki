Perfect 👍 — here’s the **complete `README.md` markdown file** in one piece, no breaking out, so you can copy-paste straight into GitHub and it will render exactly like a professional guide.

---

````markdown
# Container Registries Guide (GitHub, AWS, Azure, Google)

## 📖 Overview
This guide explains how to build, push, and pull Docker images using different container registries:
- **GitHub Container Registry (GHCR)**
- **AWS Elastic Container Registry (ECR)**
- **Azure Container Registry (ACR)**
- **Google Artifact Registry (GAR)**  

It also covers **cost considerations** and gives you working command examples.

---

## 💰 Costs at a Glance
- **GitHub Container Registry (GHCR)**  
  Public images are **free**. Private images consume storage/egress quotas from your GitHub plan; overages are billed.  
- **AWS ECR**  
  You pay for **storage** and **data transfer**. Same-region pulls to ECS/EC2 are usually free.  
- **Azure ACR**  
  Tiers (Basic, Standard, Premium) include a quota of storage; extra usage is billed.  
- **Google Artifact Registry (GAR)**  
  You pay for **storage**, **network egress**, and optional **scanning**. (Old GCR is deprecated; use GAR.)  

---

## 🐙 GitHub Container Registry (GHCR)

### 1️⃣ Log in
```sh
echo $GHCR_TOKEN | docker login ghcr.io -u <your_github_username> --password-stdin
````

> Your **PAT (Personal Access Token)** must have `write:packages` to push and `read:packages` to pull.

### 2️⃣ Tag & Push

```sh
IMAGE=todo-app:latest
OWNER=<your_github_username_or_org>
docker tag $IMAGE ghcr.io/$OWNER/todo-app:latest
docker push ghcr.io/$OWNER/todo-app:latest
```

### 3️⃣ Pull

```sh
docker pull ghcr.io/$OWNER/todo-app:latest
```

---

## ☁️ AWS Elastic Container Registry (ECR)

### 1️⃣ Create/Get a Repository

```sh
AWS_REGION=us-east-1
REPO=todo-app
aws ecr create-repository --repository-name $REPO --region $AWS_REGION || true
```

### 2️⃣ Authenticate Docker to ECR

```sh
aws ecr get-login-password --region $AWS_REGION \
| docker login --username AWS --password-stdin \
  $(aws sts get-caller-identity --query Account --output text).dkr.ecr.$AWS_REGION.amazonaws.com
```

### 3️⃣ Tag & Push

```sh
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
REGISTRY=$ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com
docker tag todo-app:latest $REGISTRY/$REPO:latest
docker push $REGISTRY/$REPO:latest
```

### 4️⃣ Pull

```sh
docker pull $REGISTRY/$REPO:latest
```

---

## 🔷 Azure Container Registry (ACR)

### 1️⃣ Create a Registry

```sh
AZ_GROUP=rg-containers
AZ_LOCATION=eastus
ACR_NAME=<unique_acr_name>

az group create -n $AZ_GROUP -l $AZ_LOCATION
az acr create -g $AZ_GROUP -n $ACR_NAME --sku Basic
```

### 2️⃣ Log in

```sh
az acr login --name $ACR_NAME
```

### 3️⃣ Tag & Push

```sh
docker tag todo-app:latest $ACR_NAME.azurecr.io/todo-app:latest
docker push $ACR_NAME.azurecr.io/todo-app:latest
```

### 4️⃣ Pull

```sh
docker pull $ACR_NAME.azurecr.io/todo-app:latest
```

---

## 🟨 Google Artifact Registry (GAR)

### 1️⃣ Enable & Create Repository

```sh
GCP_PROJECT=<your_project_id>
GCP_REGION=us-central1
REPO=todo-app

gcloud services enable artifactregistry.googleapis.com --project $GCP_PROJECT
gcloud artifacts repositories create $REPO \
  --repository-format=docker \
  --location=$GCP_REGION \
  --project=$GCP_PROJECT
```

### 2️⃣ Authenticate Docker

```sh
gcloud auth configure-docker $GCP_REGION-docker.pkg.dev
```

### 3️⃣ Tag & Push

```sh
docker tag todo-app:latest $GCP_REGION-docker.pkg.dev/$GCP_PROJECT/$REPO/todo-app:latest
docker push $GCP_REGION-docker.pkg.dev/$GCP_PROJECT/$REPO/todo-app:latest
```

### 4️⃣ Pull

```sh
docker pull $GCP_REGION-docker.pkg.dev/$GCP_PROJECT/$REPO/todo-app:latest
```

---

## 📌 Next Steps

* Use CI/CD (GitHub Actions, GitLab, Jenkins, etc.) to automate builds and pushes.
* Enable security scanning in ECR/ACR/GAR to detect vulnerabilities.
* Choose registry based on your cloud environment (GHCR for GitHub projects, ECR for AWS workloads, ACR for Azure, GAR for Google Cloud).

```

---

✅ This is one **single markdown file** — paste into `README.md` and GitHub will render all headings, code blocks, and notes correctly.  

Do you want me to also add a **Table of Contents** at the top with anchor links to each registry section?
```
