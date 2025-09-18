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
