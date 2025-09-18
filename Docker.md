Running and Stopping the Getting Started Todo App with Docker
Steps Performed

Cloned the repository

git clone https://github.com/docker/getting-started-todo-app
cd getting-started-todo-app


Started the application with Docker Compose

docker compose watch


This pulled required images (mysql, phpmyadmin, traefik, client, backend), built the app, and started multiple containers.

Built and pushed a custom image

docker build -t babakraeisi/babakraeisi-getting-started-todo-app .
docker push babakraeisi/babakraeisi-getting-started-todo-app


Checked running containers

docker ps


Output showed containers for backend, client, MySQL, phpMyAdmin, and Traefik running.

Stopped and removed containers using Compose

docker compose down


This stopped all containers for the project and removed the associated network.

Other Ways to Stop Running Containers
1. Stop All Containers (without removing)
docker stop $(docker ps -q)


Stops every running container.

Containers remain on the system and can be restarted with docker start <container_id>.

2. Stop and Remove All Containers
docker rm -f $(docker ps -aq)


Forces stop (-f) and removes all containers.

Useful for cleaning up quickly.

3. Stop a Specific Container
docker stop <container_id or name>


Example:

docker stop getting-started-todo-app-backend-1

4. Kill Containers Immediately
docker kill $(docker ps -q)


Unlike docker stop, which sends a graceful shutdown signal, docker kill stops containers instantly.

5. Pause/Unpause Containers
docker pause <container_id>
docker unpause <container_id>


Freezes and resumes processes inside containers without shutting them down.

✅ Recommendation:
For Compose-based apps like this one, the cleanest way is:

docker compose down


because it stops containers and also cleans up networks created by the project.