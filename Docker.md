# 1. Cloning the Repository
git clone https://github.com/docker/getting-started-todo-app
cd getting-started-todo-app

# 2. Starting the Application
docker compose watch

# Verify running containers
docker ps

# 3. Building and Pushing a Custom Image
docker build -t babakraeisi/babakraeisi-getting-started-todo-app .
docker push babakraeisi/babakraeisi-getting-started-todo-app

# 4. Stopping the Application (Compose Method)
docker compose down
# Add --volumes if you want to remove volumes as well
docker compose down --volumes

# 5. Stop All Running Containers
docker stop $(docker ps -q)

# 6. Stop and Remove All Containers
docker rm -f $(docker ps -aq)

# 7. Stop a Specific Container
docker stop <container_id_or_name>
# Example:
docker stop getting-started-todo-app-backend-1

# 8. Kill Containers Immediately (Not Graceful)
docker kill $(docker ps -q)

# 9. Pause Containers
docker pause <container_id_or_name>

# 10. Unpause Containers
docker unpause <container_id_or_name>

# 11. Useful Docker Commands
# List running containers
docker ps

# List all containers (including stopped)
docker ps -a

# List images
docker images

# Reminder: `docker ls` is not valid. Use `docker ps` or `docker images`.
