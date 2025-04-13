
## Overview
This document outlines the complete infrastructure setup and deployment of a recipe-sharing web application using AWS services, based on Chapter 3 of the book. The solution implements a fully functional production-ready environment using EC2, ALB, S3, CloudFront, DynamoDB, Route 53, ACM, and CloudFormation. HTTPS is enabled with a custom domain and SSL certificate.
[Interface](https://github.com/BabakRaeisi/DevOpsTraining/issues/3#issue-2991114848)
---
##[Diagram](https://github.com/BabakRaeisi/DevOpsTraining/issues/5#issue-2991115150)
## Part 1 – Domain and DNS Configuration

### 1.1 Domain Purchase
- Primary domain: `babakraeisi.dev` (purchased via Namecheap)

### 1.2 DNS Management Setup in Route 53
- A **Public Hosted Zone** for `babakraeisi.dev` was created in Route 53.
- AWS provided 4 nameservers (NS) which were copied to Namecheap to delegate DNS control to Route 53.

### 1.3 Subdomain Configuration for Backend API
- Created a record in Route 53:
  - **Name**: `api`
  - **Type**: `A – IPv4 address`
  - **Alias**: Yes
  - **Target**: Application Load Balancer provisioned by CloudFormation

---

## Part 2 – SSL Certificate (ACM) Setup

### 2.1 Certificate Creation
- Requested a **Public SSL certificate** in **ACM (us-east-1)**
- Domains added:
  - `babakraeisi.dev`
  - `*.babakraeisi.dev`

### 2.2 DNS Validation
- Used "Create records in Route 53" to automatically add CNAME records
- Status: **Issued**

---

## Part 3 – Infrastructure Deployment via CloudFormation

### 3.1 Template Used
- File: `ch3-https-complete.yaml`
- Deployment option: **Option 1 (HTTPS enabled)**

### 3.2 Services Created
- VPC with 2 public and 2 private subnets
- NAT Gateway for outbound internet access
- EC2 instance in private subnet (API host)
- Application Load Balancer in public subnet
- IAM Role for EC2 with access to DynamoDB
- DynamoDB table: `recipes`
- S3 bucket for frontend assets: `frontend-chapter-3-xxxxx`
- CloudFront distribution pointing to S3 bucket

### 3.3 Parameters Supplied
- `InstanceType`: `t3.micro`
- `LatestAmiId`: Default
- `GitRepoURL`: Application repo URL (e.g., https://github.com/packtpublishing/aws-cloud-projects)
- `ALBCertificateArn`: SSL certificate ARN from ACM

---

## Part 4 – Frontend Build and Upload

### 4.1 Configuration
- File modified: `/frontend/src/configs/configs.tsx`
- Set:
```tsx
API_URL = "https://api.babakraeisi.dev"
```

### 4.2 Build Commands (Run Locally)
```bash
npm install
npm run build
```

### 4.3 Upload to S3
- Built assets in `/dist` folder uploaded to S3 bucket `frontend-chapter-3-xxxxx`
- Used AWS Console → S3 → Upload

---

## Part 5 – Testing and Validation

### 5.1 Backend API Test
Command:
```bash
curl -i https://api.babakraeisi.dev/recipes
```
Expected Response:
```http
HTTP/2 200
[]
```

### 5.2 Frontend Test
- CloudFront URL used to access frontend
- Successfully created and listed recipes using the Admin/User UI

### 5.3 DynamoDB
- Verified saved items in `recipes` table via DynamoDB → Explore Items

---

## Part 6 – Cleanup (Optional if moving to Chapter 4)

### 6.1 Empty S3 Bucket
- Emptied contents of `frontend-chapter-3-xxxxx`

### 6.2 Delete CloudFormation Stack
- Deleted full infrastructure via AWS CloudFormation console

### 6.3 Remove SSL Certificates (Optional)
- Deleted certificate from ACM (if no longer needed)

### 6.4 DNS Cleanup (Optional)
- Deleted subdomain `api.babakraeisi.dev` record
- Optionally deleted entire hosted zone if moving DNS away from Route 53

---

## Final Notes
This chapter provided a fully deployable, production-ready infrastructure using AWS best practices such as IaC, ALB, SSL, and DNS management. It forms a strong foundation for moving to serverless architectures in Chapter 4.

