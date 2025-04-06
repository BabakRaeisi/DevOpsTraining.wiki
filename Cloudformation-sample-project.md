AWS Elastic Beanstalk & RDS Manual Setup
Overview
This guide documents the manual setup of Elastic Beanstalk and RDS for deploying a web application with database connectivity. The steps include setting up Elastic Beanstalk, configuring RDS (Relational Database Service), and linking the two components to create a fully functional web application.

🔹 Key Components
Elastic Beanstalk (EB): A Platform-as-a-Service (PaaS) offering to deploy and manage web applications.

Amazon RDS: Managed relational database service for storing application data.

Elastic Load Balancer (ELB): Automatically distributes incoming traffic to healthy EC2 instances.

Auto Scaling: Automatically adjusts the number of EC2 instances based on traffic.

MySQL Database: Used as the backend for storing user data.

Environment Variables: Configurations to connect Elastic Beanstalk with the RDS instance.

🚀 Setup Steps
1️⃣ Setting Up Elastic Beanstalk Environment
Login to AWS Management Console

Go to the [AWS Management Console](https://aws.amazon.com/console/) and log in.

Create a New Elastic Beanstalk Application

Search for Elastic Beanstalk in the AWS Management Console.

Click on Create New Application and provide a name (e.g., WebApp).

Select the platform (e.g., Java if your application is Java-based).

Upload the WAR file of your application.

Create Elastic Beanstalk Environment

Choose Web Server Environment for the tier.

Configure the environment settings like Instance Type and VPC.

Elastic Beanstalk automatically creates an Elastic Load Balancer (ELB) and Auto Scaling.

Deploy the Application

After setting the configuration, click Create Environment.

Wait for the environment to be created and deployed.

2️⃣ Setting Up Amazon RDS (Relational Database Service)
Create a New RDS Instance

Go to RDS in the AWS Management Console.

Click on Create Database and choose the database engine (e.g., MySQL).

Configure the DB instance size, Master username, and Password.

In the Additional Configuration, set the Database Name (e.g., sample).

Launch the RDS instance and note down the Endpoint.

Configure Security Groups for RDS

Ensure that your RDS instance’s security group allows inbound traffic from Elastic Beanstalk’s security group.

Modify the security group to allow inbound traffic on port 3306 (MySQL default port).

3️⃣ Connecting Elastic Beanstalk to RDS
Retrieve RDS Endpoint

From the RDS dashboard, find your RDS instance endpoint (e.g., database-1.cbue6imwcnit.us-east-2.rds.amazonaws.com).

Configure Elastic Beanstalk Environment Variables

Go to the Elastic Beanstalk dashboard.

Under Configuration, select Software.

Add environment properties for connecting to the RDS instance:

DB_HOST: <RDS Endpoint>

DB_PORT: 3306

DB_USERNAME: <Your RDS Master Username>

DB_PASSWORD: <Your RDS Master Password>

DB_NAME: sample

Redeploy the Application

Redeploy your application on Elastic Beanstalk to ensure the environment variables are in effect.

4️⃣ Creating Tables in the Database
Access MySQL via RDS

Use a MySQL client (like MySQL Workbench) to connect to the RDS instance using the RDS endpoint, username, password, and port 3306.

Example command to connect:

bash
Copy
mysql -h database-1.cbue6imwcnit.us-east-2.rds.amazonaws.com -u admin -p
Create Database and Tables

If not already created, run the following SQL commands:

sql
Copy
CREATE DATABASE sample;
USE sample;
Create the necessary tables, for example, a USER table:

sql
Copy
CREATE TABLE USER (
    id INT AUTO_INCREMENT PRIMARY KEY,
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    email VARCHAR(100),
    username VARCHAR(50) UNIQUE,
    password VARCHAR(100),
    regdate DATE
);
Verify Table Creation

To verify, you can run:

sql
Copy
SHOW TABLES;
5️⃣ Testing the Connection
Test Database Connectivity from Elastic Beanstalk

Deploy the application and check the database integration by testing features like registration or login which interact with the database.

Verify the Web Application

Once deployed, you can access your application URL (e.g., http://mywebapp.elasticbeanstalk.com).

Test if users can register and login, ensuring that data is being stored in the RDS database.

📌 Cleanup
To delete the infrastructure and avoid unnecessary charges:

Delete RDS Instance
Go to RDS in the AWS Console.

Select your RDS instance and click Delete.

Delete Elastic Beanstalk Environment
In the Elastic Beanstalk dashboard, go to your application.

Click Actions > Terminate Environment.

Conclusion
This setup guide covers the manual process of configuring Elastic Beanstalk, RDS, and connecting them to run your web application. You’ve also learned how to create a database, manage tables, and test the connection between the two services.