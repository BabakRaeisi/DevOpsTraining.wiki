# AWS CloudFormation: Auto Scaling & ELB Setup

## Overview

This page documents a **CloudFormation-based infrastructure deployment** that automates the provisioning of an **Elastic Load Balancer (ELB)**, an **Auto Scaling Group (ASG)**, and two **Ubuntu EC2 instances** running Apache2.

_the YAML file is in Cloudformation folder in this repo._

## 🔹 Key Components

- **Elastic Load Balancer (ELB):** Distributes traffic across EC2 instances.
- **Auto Scaling Group (ASG):** Ensures high availability and scalability.
- **Launch Template:** Defines the EC2 instance configuration.
- **Security Groups:** Controls access between services.
- **Target Group:** Routes traffic to healthy instances.
- **User Data Script:** Automatically installs and starts Apache2.

## 🚀 Deployment Steps

### 1️⃣ Retrieve Ubuntu 22.04 AMI ID

Run the following AWS CLI command to get the latest AMI ID:

```sh
aws ec2 describe-images \
--owners 099720109477 \
--filters "Name=name,Values=ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-server-*" \
--query "sort_by(Images, &CreationDate)[-1].ImageId" \
--output text --region <your-region>
```

Replace `<your-region>` with your AWS region.

### 2️⃣ Identify Your VPC & Subnets

Retrieve your **VPC ID**:

```sh
aws ec2 describe-vpcs --query "Vpcs[*].VpcId" --output table --region <your-region>
```

Retrieve your **Subnet IDs**:

```sh
aws ec2 describe-subnets --query "Subnets[*].{SubnetId:SubnetId,AZ:AvailabilityZone}" --output table --region <your-region>
```

Use two **public subnets** for the ELB.

### 3️⃣ Modify `autoscale-elb-template.yaml`

Replace placeholders with your **AMI ID, VPC ID, and Subnet IDs** in the YAML file.

### 4️⃣ Deploy CloudFormation Stack

```sh
aws cloudformation create-stack --stack-name MyELBWebStack \
--template-body file://autoscale-elb-template.yaml \
--capabilities CAPABILITY_NAMED_IAM
```

### 5️⃣ Monitor Stack Deployment

Check the deployment status:

```sh
aws cloudformation describe-stacks --stack-name MyELBWebStack --query "Stacks[0].StackStatus"
```

### 6️⃣ Retrieve Load Balancer DNS

- Go to **EC2 → Load Balancers** in AWS Console.
- Copy the **DNS name** of the ELB.
- Paste it in a browser to verify Apache2 is running.

## 📌 Cleanup

To delete the infrastructure and avoid unnecessary charges:

```sh
aws cloudformation delete-stack --stack-name MyELBWebStack
```

##

---

This page serves as a reference for deploying infrastructure with **CloudFormation**. 🚀

