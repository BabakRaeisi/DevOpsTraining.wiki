# Container Registries: Costs & How-To (GHCR, ECR, ACR, Artifact Registry)

## 💰 Costs at a Glance
- **GitHub Container Registry (GHCR)** – **Public images are free**. Private images consume storage/data-transfer quotas based on your GitHub plan; overages are billed. :contentReference[oaicite:0]{index=0}  
- **AWS Elastic Container Registry (ECR)** – Pay for **storage** and **data transfer** (same-region pulls to EC2/ECS are typically free); check the live calculator for your region. :contentReference[oaicite:1]{index=1}  
- **Azure Container Registry (ACR)** – **Basic/Standard/Premium** tiers; each includes some storage, with overage billed. :contentReference[oaicite:2]{index=2}  
- **Google Artifact Registry (GAR)** – Pay for **storage**, **egress**, and optional **vulnerability scanning**. (GCR is deprecated in favor of Artifact Registry.) :contentReference[oaicite:3]{index=3}

> **Answering your question directly:**  
> **Publishing to GHCR:** Public images = **$0**. Private images use your plan’s included storage & data transfer; **overages are billed**. :contentReference[oaicite:4]{index=4}

---

## 🗂 Prerequisites
- Docker installed and you can `docker login`.
- You have permissions on the target registry (account/org).
- Example image name used below: `todo-app:latest`.

---

## 🐙 GitHub Container Registry (GHCR)

### 1) Log in
```sh
echo $GHCR_TOKEN | docker login ghcr.io -u <your_github_username> --password-stdin
# GHCR_TOKEN needs `write:packages` (and `read:packages` to pull)
2) Tag & Push
sh
Copy code
IMAGE=todo-app:latest
OWNER=<your_github_username_or_org>
docker tag "$IMAGE" ghcr.io/$OWNER/todo-app:latest
docker push ghcr.io/$OWNER/todo-app:latest
3) Pull
sh
Copy code
docker pull ghcr.io/$OWNER/todo-app:latest
Notes (Cost/Policy): Public packages free; private packages consume plan quota for storage/egress. 
GitHub Docs

☁️ AWS Elastic Container Registry (ECR)
1) Create/Get a Repository
sh
Copy code
AWS_REGION=us-east-1
REPO=todo-app
aws ecr create-repository --repository-name $REPO --region $AWS_REGION || true
2) Authenticate Docker to ECR
sh
Copy code
aws ecr get-login-password --region $AWS_REGION \
| docker login --username AWS --password-stdin \
  $(aws ecr describe-registry --query 'registryId' --output text).dkr.ecr.$AWS_REGION.amazonaws.com
# Or: $(aws sts get-caller-identity --query Account --output text).dkr.ecr.$AWS_REGION.amazonaws.com
3) Tag & Push
sh
Copy code
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
REGISTRY=$ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com
docker tag todo-app:latest $REGISTRY/$REPO:latest
docker push $REGISTRY/$REPO:latest
4) Pull (e.g., on EC2/ECS)
sh
Copy code
docker pull $REGISTRY/$REPO:latest
Notes (Cost/Policy): You pay for image storage and data transfer; pricing varies by region. 
Amazon Web Services, Inc.

🔷 Azure Container Registry (ACR)
1) Create a Registry (or use existing)
sh
Copy code
AZ_GROUP=rg-containers
AZ_LOCATION=eastus
ACR_NAME=<unique_acr_name>   # must be globally unique

az group create -n $AZ_GROUP -l $AZ_LOCATION
az acr create -g $AZ_GROUP -n $ACR_NAME --sku Basic
2) Log in
sh
Copy code
az acr login --name $ACR_NAME
3) Tag & Push
sh
Copy code
docker tag todo-app:latest $ACR_NAME.azurecr.io/todo-app:latest
docker push $ACR_NAME.azurecr.io/todo-app:latest
4) Pull
sh
Copy code
docker pull $ACR_NAME.azurecr.io/todo-app:latest
Notes (Cost/Policy): Choose Basic/Standard/Premium; each includes storage, with overage billed. 
Microsoft Azure

🟨 Google Artifact Registry (GAR)
1) Enable & Create Repository
sh
Copy code
GCP_PROJECT=<your_project_id>
GCP_REGION=us-central1
REPO=todo-app
gcloud services enable artifactregistry.googleapis.com --project $GCP_PROJECT
gcloud artifacts repositories create $REPO \
  --repository-format=docker --location=$GCP_REGION \
  --project=$GCP_PROJECT
2) Authenticate Docker
sh
Copy code
gcloud auth configure-docker $GCP_REGION-docker.pkg.dev
3) Tag & Push
sh
Copy code
docker tag todo-app:latest $GCP_REGION-docker.pkg.dev/$GCP_PROJECT/$REPO/todo-app:latest
docker push $GCP_REGION-docker.pkg.dev/$GCP_PROJECT/$REPO/todo-app:latest
4) Pull
sh
Copy code
docker pull $GCP_REGION-docker.pkg.dev/$GCP_PROJECT/$REPO/todo-app:latest
Notes (Cost/Policy): Billed for storage, egress, and optional vulnerability scanning; GCR is deprecated—use Artifact Registry. 
Google Cloud
+2
Google Cloud
+2

🧭 Choosing a Registry (Quick Tips)
GHCR: Great if your code is already on GitHub; public images are free; private billed past quota. 
GitHub Docs

ECR: Best with ECS/EKS on AWS; same-region pulls integrate well and pricing is predictable. 
Amazon Web Services, Inc.

ACR: Best with AKS/ACIs on Azure; pick SKU tier for features/perf. 
Microsoft Azure

GAR: Best with GKE/Cloud Run; scanning available; GCR → GAR migration required. 
Google Cloud
+1

pgsql
Copy code

If you want, I can add a **Table of Contents** or a **“Login via PAT/IAM roles”** appendix for each provider.
::contentReference[oaicite:13]{index=13}