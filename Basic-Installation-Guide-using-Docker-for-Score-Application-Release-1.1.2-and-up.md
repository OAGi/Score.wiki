This document is a deployment guide for connectCenter (Score) using [Docker](https://www.docker.com). It is targeted at novice users who need a basic deployment configuration.

## Prerequisites

* **A Docker Hub account with permission to access the [oagi1docker](https://hub.docker.com/u/oagi1docker) repositories.** If your account does not have the permission, the link will not show any repository when it is opened. Email member.services@oagi.org to request permission. Then sign in from a terminal before pulling the images:

  ```bash
  docker login
  ```

* **Docker with Docker Compose.** Install [Docker Desktop](https://docs.docker.com/get-started/get-docker/) (Windows, macOS, and Linux), which includes Compose. On a Linux server, you can install Docker Engine and the [Docker Compose plugin](https://docs.docker.com/compose/install/) instead.

## Deployment Structure

connectCenter runs as four containers that work together, as shown in the figure below.

![Structure of connectCenter deployed with Docker](images/score-deployment-structure.png)

| Service | Image | What it does | Port |
|---|---|---|---|
| `frontend` | `oagi1docker/srt-web` | The web user interface, served by NGINX. It forwards API requests to the backend. | `4200` |
| `backend` | `oagi1docker/srt-http-gateway` | The connectCenter application server (runs on Tomcat). | `8080` |
| `db` | `oagi1docker/srt-repo` | The MariaDB database, with the initial data. | `3306` |
| `redis` | `redis` | Redis, used for sessions and caching. | `6379` |

## Deployment

The simplest way to run several containers together is [Docker Compose](https://docs.docker.com/compose/). The following is an example compose file for deploying connectCenter.

```yaml
services:
  frontend:
    image: oagi1docker/srt-web:3.6.2
    ports:
      - 4200:4200
    environment:
      - GATEWAY_HOST=backend
      - GATEWAY_PORT=8080
    depends_on:
      - backend

  backend:
    image: oagi1docker/srt-http-gateway:3.6.2
    ports:
      - 8080:8080
    environment:
      - DB_HOST=db
      - DB_PORT=3306
      - DB_POOL_MAXIMUM_POOL_SIZE=50
      - DB_POOL_MINIMUM_IDLE=10
      - REDIS_HOST=redis
      - REDIS_PORT=6379
      - JAVA_OPTS="-Xmx4096m"
      - SCORE_WEB_BASE_URL=https://connectcenter.example.org
      - SCORE_APP_SECRET_KEY=<output of: openssl rand -base64 32>
      # Optional: passkey sign-in (on only when both of the next two are set)
      - SCORE_PASSKEY_RP_ID=connectcenter.example.org
      - SCORE_PASSKEY_ALLOWED_ORIGINS=https://connectcenter.example.org
    depends_on:
      - db
      - redis
    deploy:
      resources:
        limits:
          memory: 8192M
        reservations:
          memory: 8192M

  db:
    image: oagi1docker/srt-repo:3.6.2
    ports:
      - 3306:3306
    volumes:
      - db-volume:/var/lib/mysql

  redis:
    image: redis:7.4
    ports:
      - 6379:6379
    volumes:
      - redis-volume:/data

volumes:
  db-volume:
  redis-volume:
```

1. Create a file named `docker-compose.yml` with the content above, using a text editor. Replace `3.6.2` with the release you want to install (see the [release notes](https://github.com/OAGi/Score/wiki/Release-Detail)). Use the same tag for the `frontend`, `backend`, and `db` images.
2. Start Docker (start Docker Desktop, if you use it).
3. Open a terminal and change to the directory containing the file.
4. Start the application:

   ```bash
   docker compose up -d
   ```

The first start takes a while because the images must be downloaded, and the database loads its initial data. To follow the progress, run `docker compose logs -f`; press `Ctrl+C` to stop following (the containers keep running). To check that all four containers are up, run `docker compose ps`.

> **Ports:** the `ports` entries make a service reachable from the host. The `db` and `redis` entries are convenient for connecting a database client, but you can remove them if you do not need access from outside Docker, so that the database and Redis are not exposed on the host. The other containers still reach them through the compose network.

When the containers are running, open http://localhost:4200 in your browser. The default credentials are Username = "oagis" and Password = "oagis".

## Updating

To update connectCenter to a newer release:

1. Back up the database first. See [How to backup and restore Score data](https://github.com/OAGi/Score/wiki/How-to-backup-and-restore-Score-data).
2. Read the [release notes](https://github.com/OAGi/Score/wiki/Release-Detail) of the new release for any additional steps.
3. In `docker-compose.yml`, change the image tags listed in the **Docker environment** section of the new release's notes. These are normally `oagi1docker/srt-web` and `oagi1docker/srt-http-gateway`, and also `oagi1docker/srt-repo` and `redis` when the release notes list them. A release may mark the `srt-repo` tag as optional.
4. Pull the new images and restart:

   ```bash
   docker compose pull
   docker compose up -d
   ```

The data stays in the `db-volume` and `redis-volume` volumes, so it is kept across updates.

## Managing the containers

Run these commands in the directory containing `docker-compose.yml`.

| Task | Command |
|---|---|
| Stop the containers, keeping them and their data | `docker compose stop` |
| Start them again | `docker compose start` |
| Stop and remove the containers, keeping the data volumes | `docker compose down` |
| Remove the containers **and delete all data** | `docker compose down -v` |
| Show the logs of one service (for example the backend) | `docker compose logs -f backend` |

**Caveat:** Docker Compose names containers and volumes with a prefix taken from the directory name that contains the compose file. If you move or rename that directory, a new, empty set of volumes is created and your existing data is no longer used. If you are not familiar with managing volumes, do not change the location or name of that directory.
