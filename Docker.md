 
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
````

### 2️⃣ Start the Application

Run the app with Docker Compose:

```sh
docker compose watch
```

Verify running containers:

```sh
docker ps
```

### 3️⃣ Build and Push a Custom Image

Build your own Docker image and push it to Docker Hub:

```sh
docker build -t babakraeisi/babakraeisi-getting-started-todo-app .
docker push babakraeisi/babakraeisi-getting-started-todo-app
```

---

## 🛑 Stopping the Application

### 4️⃣ Stop the Application with Docker Compose

```sh
docker compose down
```

Include volumes if needed:

```sh
docker compose down --volumes
```

### 5️⃣ Stop All Running Containers

```sh
docker stop $(docker ps -q)
```

### 6️⃣ Stop and Remove All Containers

```sh
docker rm -f $(docker ps -aq)
```

### 7️⃣ Stop a Specific Container

```sh
docker stop <container_id_or_name>
```

Example:

```sh
docker stop getting-started-todo-app-backend-1
```

### 8️⃣ Kill Containers Immediately

```sh
docker kill $(docker ps -q)
```

### 9️⃣ Pause Containers

```sh
docker pause <container_id_or_name>
```

### 🔟 Unpause Containers

```sh
docker unpause <container_id_or_name>
```

---

## 🔹 Useful Docker Commands

* List running containers:

  ```sh
  docker ps
  ```
* List all containers (including stopped):

  ```sh
  docker ps -a
  ```
* List images:

  ```sh
  docker images
  ```

⚠️ Reminder:
`docker ls` is **not valid**. Use `docker ps` or `docker images`.

---

## 📌 Next Steps

* Explore Docker volumes and networks for persistent data and communication.
* Extend the project with new services or databases.
* Practice stopping, restarting, and cleaning up containers to master Docker lifecycle management.

---

This guide will continue to be updated as Docker workflows evolve. 🚀

```

---

✅ Paste this into `README.md` in your repo and GitHub will render all headings, code blocks, and sections properly.  

Do you also want me to add a **Table of Contents** at the top with clickable links to each step (like many popular READMEs)?
```
