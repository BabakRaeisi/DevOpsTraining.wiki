# AWS CLI Guide

## Overview
The **AWS Command Line Interface (CLI)** is a powerful tool that allows interaction with AWS services using terminal commands. It enables automation, scripting, and efficient cloud management without relying on the AWS Console.

## 🔹 Key Concepts
- **Installation & Configuration**: Setting up AWS CLI on different operating systems.
- **Authentication & Profiles**: Using IAM users and managing multiple AWS accounts.
- **Common AWS CLI Commands**: Interacting with AWS services like EC2, S3, IAM, and CloudFormation.
- **Scripting & Automation**: Writing scripts to automate AWS tasks.

## 🚀 Getting Started
### 1️⃣ Install AWS CLI
- On Linux/Mac:
  ```sh
  curl "https://awscli.amazonaws.com/AWSCLIV2.pkg" -o "AWSCLIV2.pkg"
  sudo installer -pkg AWSCLIV2.pkg -target /
  ```
- On Windows:
  Download the MSI installer from AWS and follow the setup instructions.

### 2️⃣ Configure AWS CLI
Run:
```sh
aws configure
```
You’ll be prompted to enter:
- **AWS Access Key ID**
- **AWS Secret Access Key**
- **Default Region**
- **Default Output Format** (json, text, table)

## 🔹 Essential AWS CLI Commands
### EC2 (Elastic Compute Cloud)
- List EC2 instances:
  ```sh
  aws ec2 describe-instances --query "Reservations[*].Instances[*].InstanceId"
  ```
- Start an EC2 instance:
  ```sh
  aws ec2 start-instances --instance-ids i-1234567890abcdef0
  ```

### S3 (Simple Storage Service)
- List S3 buckets:
  ```sh
  aws s3 ls
  ```
- Upload a file to S3:
  ```sh
  aws s3 cp myfile.txt s3://my-bucket-name/
  ```

## 🔹 Advanced Topics
- Using AWS CLI with **CloudFormation**.
- Writing **Bash/Python scripts** for automated AWS tasks.
- Managing **IAM Roles & Permissions** through CLI.

## 📌 Next Steps
- Explore more AWS CLI services like Lambda, RDS, and DynamoDB.
- Automate deployment workflows using shell scripts.
- Integrate AWS CLI into CI/CD pipelines for DevOps workflows.

---
This page will continue to be updated as I advance my AWS CLI knowledge. 🚀

