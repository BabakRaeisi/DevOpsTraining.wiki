# AWS CI/CD Pipeline with Elastic Beanstalk

## Overview
This page documents the implementation of a **CI/CD pipeline** using **AWS CodePipeline** and **Elastic Beanstalk** for automated deployment of the **My-NodeJS-app** project hosted on GitHub. The pipeline consists of three environments: **Test, Deployment, and DeployToProduction**, where the final production deployment requires **manual approval**.

Unlike webhook-based triggers, this pipeline uses **AWS CodeStar Connections** instead of GitHub webhooks. **CodeStar Connections** provides near-instantaneous detection of repository changes without the delay associated with polling.

## 🔹 Key Components
- **AWS CodePipeline:** Automates the CI/CD process.
- **AWS Elastic Beanstalk:** Manages the application environments.
- **AWS CodeStar Connections:** Enables near-real-time source repository monitoring.
- **Three Environments:**
  - **Test Environment:** Initial deployment for validation.
  - **Deployment Environment:** Staging area before production.
  - **DeployToProduction Environment:** Requires **manual approval** before final release.
- **Manual Approval Action Group:** Ensures controlled deployment before production.

## 🚀 Implementation Steps
### 1️⃣ Create an Elastic Beanstalk Application
- Navigate to **AWS Elastic Beanstalk**.
- Create an application named `[My-NodeJS-App](https://github.com/BabakRaeisi/My-NodeJS-app)`.
- Create three environments:
  - **Test Environment** (`test-env`)
  - **Deployment Environment** (`deployment-env`)
  - **DeployToProduction Environment** (`prod-env`)

### 2️⃣ Set Up AWS CodePipeline
- Navigate to **AWS CodePipeline**.
- Create a new pipeline and name it `MyNodeJSPipeline`.

### 3️⃣ Configure Source Stage
- Select **GitHub** as the source.
- Connect using **AWS CodeStar Connections** for near-instant detection of repository updates.
- Choose the main branch (`main` or `master`).

### 4️⃣ Deploy to Test Environment
- Add a deployment stage to **Elastic Beanstalk**.
- Select **test-env** as the deployment target.
- Modify CSS background color for test environment (e.g., different from production).
- **Ensure the test environment is running the updated source from the repository** by checking the application URL.

### 5️⃣ Deploy to Deployment Environment
- If the test deployment succeeds, the pipeline automatically proceeds to **deployment-env**.
- This serves as a staging area before the final production deployment.
- **Verify that the deployment environment is correctly running the test version before approving production deployment.**

### 6️⃣ Add a Manual Approval Step
- Before deploying to production, insert a **manual approval action group**.
- Approval is required before the pipeline proceeds to **DeployToProduction**.

### 7️⃣ Deploy to Production
- Once approved, the pipeline proceeds to deploy the app to **prod-env**.
- The production environment maintains the **final version** with the intended styling.
- **Confirm the production environment is running the correct deployment by checking the application address.**

## 🎯 Testing & Verification
- Commit code changes to GitHub → **AWS CodeStar Connections** detects changes immediately.
- CodePipeline is triggered automatically with **no delay**.
- Check the **test environment** to confirm changes.
- Validate the **deployment environment** before manual approval.
- Approve manually in **CodePipeline** for production deployment.
- Verify the final deployment in **prod-env** by ensuring it serves the correct application version.

## 📌 Next Steps
- Automate **testing** before approval.
- Add **CloudWatch monitoring** for logs and alerts.
- Implement **Blue-Green Deployment** for zero-downtime updates.

---
This page serves as a reference for implementing a **CI/CD pipeline** with **AWS Elastic Beanstalk**, **AWS CodeStar Connections**, and **manual approval control** for production releases. 🚀

