Objective: In this guide, we will explain how to manually set up an Elastic Beanstalk environment, configure an RDS instance, and create necessary tables for your web application. We will also walk through the steps for connecting the Elastic Beanstalk application with the RDS instance to make sure everything is integrated for smooth operations.

Step 1: Setting Up Elastic Beanstalk (EB)
Login to AWS Management Console:

Go to the [AWS Management Console](https://aws.amazon.com/console/), and log in with your credentials.

Create Elastic Beanstalk Environment:

In the AWS Management Console, search for Elastic Beanstalk in the service search bar and select it.

Click on Create New Application.

Provide a name for the application (e.g., WebApp), and select the platform for your application (e.g., Java for a Java-based web application).

In the Application Version section, upload your WAR file (the packaged application for deployment).

Configure Environment:

In the Environment Tier section, select Web Server Environment.

Choose the environment settings based on your need, including the Instance Type, VPC, and Security Groups. For basic configurations, you can use default options or create new ones.

Select Create Environment to start the environment setup.

Elastic Load Balancer and Auto Scaling:

Elastic Beanstalk automatically creates an Elastic Load Balancer (ELB) and configures Auto Scaling for you. This ensures that the incoming traffic is distributed evenly across your instances and that the environment can scale automatically as traffic increases or decreases.

Step 2: Setting Up Amazon RDS (Relational Database Service)
Launch RDS Instance:

In the AWS Management Console, search for RDS and select RDS under the Database section.

Click Create Database.

Choose the Database Engine (e.g., MySQL).

Select the DB instance size based on your application's needs (for example, db.t3.micro for testing or smaller applications).

In the Settings section, configure the DB instance identifier, Master username, and Master password. These credentials will be used later to connect to your RDS instance.

Choose the VPC, Subnet, and Security Group to ensure your RDS instance is accessible by your Elastic Beanstalk application.

Configure Database Options:

Under Additional Configuration, select the Database Name (e.g., sample).

Optionally, enable automated backups and configure maintenance windows based on your preference.

Once everything is configured, click on Create Database.

Security Groups and Permissions:

Ensure that your RDS instance’s security group allows inbound traffic from your Elastic Beanstalk environment.

Go to Security Groups in the AWS Console, find the group associated with your RDS instance, and add a rule to allow inbound traffic on port 3306 (for MySQL) from the Elastic Beanstalk Security Group.

Step 3: Connecting Elastic Beanstalk to RDS
Get RDS Endpoint:

Go to the RDS Dashboard and select the database instance you created.

Under Connectivity & Security, find the Endpoint of the RDS instance (e.g., database-1.cbue6imwcnit.us-east-2.rds.amazonaws.com).

Configure Elastic Beanstalk Environment Variables:

In the Elastic Beanstalk Dashboard, select your environment.

Go to Configuration > Software.

Under Environment Properties, add the following properties:

DB_HOST: <RDS Endpoint>

DB_PORT: 3306 (or the port you configured for MySQL)

DB_USERNAME: <Your RDS master username>

DB_PASSWORD: <Your RDS master password>

DB_NAME: sample (or the name of your database)

Deploy Application:

After configuring the environment variables, redeploy your Elastic Beanstalk application to use the RDS instance.

Make sure your application’s code is using these environment variables to connect to the database (typically in the connection string of the application).

Step 4: Creating Tables in the Database
Access MySQL via RDS:

Use a MySQL client or a service like MySQL Workbench to connect to your RDS instance.

Connect using the RDS endpoint, username, password, and port 3306.

Example connection string:

bash
Copy
mysql -h database-1.cbue6imwcnit.us-east-2.rds.amazonaws.com -u admin -p
Create Database and Tables:

If you haven’t already created a database, run the following SQL query to create a database:

sql
Copy
CREATE DATABASE sample;
Switch to the new database:

sql
Copy
USE sample;
Create the Necessary Tables:

For example, create a USER table for storing user information with SQL:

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
If you have other tables, follow similar steps and run the required SQL statements to create them.

Confirm Table Creation:

To verify the tables have been created, you can use the following query:

sql
Copy
SHOW TABLES;
Also, confirm the structure of the USER table by running:

sql
Copy
DESCRIBE USER;
Step 5: Testing the Connection and Application Deployment
Test Database Connection from Elastic Beanstalk:

Ensure that your application on Elastic Beanstalk can connect to the RDS instance by accessing the login or registration functionality that requires the database.

If there are any connection issues, check the security group configurations and environment variables for any misconfigurations.

Access the Web Application:

After successfully deploying the application, access the URL provided by Elastic Beanstalk (e.g., http://mywebapp.elasticbeanstalk.com).

Try registering a user or performing any database-related operation to ensure everything is connected properly.

Conclusion:
You have successfully set up an Elastic Beanstalk environment, created an RDS instance, connected them, and created the necessary tables. The system is now running with a fully integrated web application that interacts with the database, and all resources are configured to scale automatically using Elastic Load Balancer (ELB) and Auto Scaling.

This guide covers the essential steps to manually set up the necessary resources and connect them for a functioning web application. You can now monitor the performance and scale your application based on the incoming traffic and database usage.