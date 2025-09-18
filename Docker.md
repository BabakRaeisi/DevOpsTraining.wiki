# Docker Guide – Getting Started Todo App

## 📖 Overview
The **Getting Started Todo App** demonstrates how to run a multi-container application using Docker and Docker Compose.  
This guide walks you through cloning, running, building, stopping, and managing containers, as well as common Docker commands.

---

## 🚀 Getting Started

### 1️⃣ Clone the Repository
```sh
git clone https://github.com/docker/getting-started-todo-app
cd getting-started-todo-app
### 2️⃣ Start the Application
Run the app with Docker Compose:

sh
Copy code
docker compose watch
Verify running containers:

sh
Copy code
docker ps
### 3️⃣ Build and Push a Custom Image
Build your own Docker image and push it to Docker Hub:

sh
Copy code
docker build -t babakraeisi/babakraeisi-getting-started-todo-app .
docker push babakraeisi/babakraeisi-getting-started-todo-app
🛑 Stopping the Application
### 4️⃣ Stop the Application with Docker Compose
sh
Copy code
docker compose down
Include volumes if needed:

sh
Copy code
docker compose down --volumes
### 5️⃣ Stop All Running Containers
sh
Copy code
docker stop $(docker ps -q)
### 6️⃣ Stop and Remove All Containers
sh
Copy code
docker rm -f $(docker ps -aq)
### 7️⃣ Stop a Specific Container
sh
Copy code
docker stop <container_id_or_name>
Example:

sh
Copy code
docker stop getting-started-todo-app-backend-1
### 8️⃣ Kill Containers Immediately
sh
Copy code
docker kill $(docker ps -q)
### 9️⃣ Pause Containers
sh
Copy code
docker pause <container_id_or_name>
### 🔟 Unpause Containers
sh
Copy code
docker unpause <container_id_or_name>
🔹 Useful Docker Commands
List running containers:

sh
Copy code
docker ps
List all containers (including stopped):

sh
Copy code
docker ps -a
List images:

sh
Copy code
docker images
⚠️ Reminder:
docker ls is not valid. Use docker ps or docker images.