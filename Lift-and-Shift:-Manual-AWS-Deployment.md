# Lift and Shift: Manual AWS Deployment

## Overview
This documentation outlines the **manual Lift and Shift** migration strategy implemented using AWS services. The process involved manually setting up **EC2 instances**, configuring **Tomcat**, **RabbitMQ**, **Memcached**, **databases**, **Auto Scaling Groups**, and integrating everything with an **Application Load Balancer (ALB)** to ensure high availability and scalability. Additionally, **Route 53** was configured to handle DNS resolution for the deployed services.

## 🔹 Key Components Configured
- **EC2 Instances:** Manually launched with **CentOS 9** for application hosting.
- **Apache & Tomcat:** Installed and configured to serve web traffic.
- **RabbitMQ & Memcached:** Deployed for message queuing and caching.
- **Databases:** Configured to store application data securely.
- **Security Groups:** Created to control access between services.
- **Target Group:** Configured to register instances and manage traffic routing.
- **Application Load Balancer (ALB):** Ensured efficient traffic distribution.
- **Auto Scaling Group:**
  - Started with **two** instances.
  - Scaled up to **four** instances based on demand.
  - Ensured high availability and load distribution.
- **Route 53:** Configured to map domain names to the deployed infrastructure.

## 🚀 Manual Setup Process
#(Note : for this setup I used some commands that exist in this [Repo](https://github.com/hkhcoder/vprofile-project) for the lift and shift but I had to check if the commands have been executed correctly on each EC2 instance . Also I used different type of AMI for each instance ) 
### 1️⃣ Launch EC2 Instances

- Configured **key pairs** for SSH access.
- Launched **RabbitMQ**, **Memcached**, database, and application instances.
- Distributed instances across **multiple Availability Zones** for high availability.

### 2️⃣ Install and Configure Apache, Tomcat, RabbitMQ & Memcached
- SSH into instances and install services:
  ```sh
  sudo yum update -y
  sudo yum install httpd tomcat rabbitmq-server memcached -y
  sudo systemctl enable httpd tomcat rabbitmq-server memcached
  sudo systemctl start httpd tomcat rabbitmq-server memcached
  ```
- Verified services were running properly:
  ```sh
  systemctl status httpd
  systemctl status tomcat
  systemctl status rabbitmq-server
  systemctl status memcached
  ```

### 3️⃣ Setup Security Groups
- Created **ELB Security Group** allowing **HTTP (80)** and **HTTPS (443)** from anywhere.
- Created **EC2 Security Group** allowing only **ELB-to-EC2** communication.
- Created **Tomcat Security Group** allowing **port 8080** access from ELB.
- Created **Backend Security Group** allowing internal service communication for RabbitMQ, Memcached, and MySQL.
- Restricted **SSH (22) access** to trusted IPs.

### 4️⃣ Configure ALB, Target Group & Auto Scaling
- **Application Load Balancer (ALB):**
  - Created and attached to the **Target Group**.
  - Registered EC2 instances in the **Target Group**.
  - Configured a **health check path** `/index.html` to verify Apache uptime.

- **Auto Scaling Group:**
  - Configured to launch **two instances initially**.
  - Allowed scaling up to **four instances** based on CPU utilization.
  - Integrated with **CloudWatch alarms** to trigger scaling.

### 5️⃣ Configure Route 53
- Created a **Private Hosted Zone** in **Route 53**.
- Defined **DNS records** for each service (Database, RabbitMQ, Memcached, Tomcat, etc.).
- Mapped internal **Private IPs** to their corresponding service names.

### 6️⃣ Validation
- Accessed the **Load Balancer DNS Name** to verify the Apache welcome page was reachable.
- Verified Tomcat was serving application pages correctly.
- Monitored instance scaling events in the **Auto Scaling Group logs**.
- Used **CloudWatch** to check instance health and performance.

## 📌 Next Steps
- Automate this process using **CloudFormation** or **Terraform**.
- Implement a **CI/CD pipeline** to streamline deployments.
- Optimize **cost and performance** through monitoring and fine-tuning.

---
This documentation provides a reference for future **cloud migrations** and infrastructure setups. 🚀

