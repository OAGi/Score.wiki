This is a step-by-step guide to running connectCenter (Score) on your own machine for development. You will run the database and Redis in Docker, the backend (`score-http`) with a JDK and Maven, and the frontend (`score-web`) with Node.js.

## Overview

| Component | Directory | What it needs | Port | Started with |
|---|---|---|---|---|
| Database | - | MariaDB, provided as the Docker image `oagi1docker/srt-repo` with initial data | `3306` | `docker run` |
| Redis | - | Redis, provided as the Docker image `redis` | `6379` | `docker run` |
| Backend | `score-http` | JDK 21, Maven (included as `mvnw`) | `9000` | `./mvnw spring-boot:run` |
| Frontend | `score-web` | Node.js 22 and npm | `4200` | `npm start` |

The frontend development server forwards requests for `/api` and `/ws` to the backend on `127.0.0.1:9000`, so you open connectCenter in the browser at `http://localhost:4200`.

> Versions change between connectCenter releases. The required versions are defined in the project files, so check them if something does not match: the JDK in `score-http/pom.xml` (`maven.compiler.release`), and Node.js in `score-web/package.json` (`engines`) and `score-web/.nvmrc`.

## 1. Prerequisites

| Tool | Version | Notes |
|---|---|---|
| Git | any recent | To get the source code. |
| Docker | Docker Desktop, or Docker Engine | For the database and Redis. |
| JDK | 21 | Any distribution of JDK 21 works (for example Eclipse Temurin, Oracle JDK, Amazon Corretto, or Microsoft Build of OpenJDK). Check with `java -version`. |
| Node.js | 22 | The exact version used by the project is in `score-web/.nvmrc`. Using [nvm](https://github.com/nvm-sh/nvm) is the easiest way to get it: run `nvm install` in `score-web`. Check with `node -v`. |

You do not need to install Maven; the `score-http` directory contains the Maven wrapper (`mvnw`, or `mvnw.cmd` on Windows).

## 2. Get the source code

```bash
git clone https://github.com/OAGi/Score.git
cd Score
```

If you are contributing, clone your own fork instead, as described in the [contributing guideline](https://github.com/OAGi/Score/blob/master/docs/CONTRIBUTING.md).

## 3. Start the database and Redis

Pulling the `oagi1docker/srt-repo` image may require you to be logged in to Docker Hub with an account that has access to the `oagi1docker` repositories:

```bash
docker login
```

Then start the two containers:

```bash
docker run --name srt-repo -d -p 3306:3306 oagi1docker/srt-repo:latest
docker run --name redis    -d -p 6379:6379 redis:7
```

The first start of `srt-repo` loads the initial data and can take several minutes. Wait until the database is ready:

```bash
docker logs -f srt-repo
```

The database accepts connections once the log shows that the server is ready for connections. Press `Ctrl+C` to stop following the log.

> **Tag of `srt-repo`:** `latest` is used here. If you work on a specific release, use the image tag of that release instead, so that the database schema matches the code.

## 4. Start the backend

```bash
cd score-http
./mvnw spring-boot:run          # Windows: mvnw.cmd spring-boot:run
```

The backend listens on port `9000`. `spring-boot:run` activates the `dev` profile, which turns on automatic restart when you change code, more detailed logging, and the CORS setting for the frontend on `localhost:4200`.

By default, the backend connects to the database and Redis on `localhost`. To use a different location, set these environment variables before starting it:

| Variable | Meaning | Default |
|---|---|---|
| `DB_HOST` | Database host | `localhost` |
| `DB_PORT` | Database port | `3306` |
| `DB_DATABASE` | Database name | `oagi` |
| `DB_USERNAME` | Database user | `oagi` |
| `DB_PASSWORD` | Database password | (the password of the `srt-repo` image) |
| `REDIS_HOST` | Redis host | `localhost` |
| `REDIS_PORT` | Redis port | `6379` |

## 5. Start the frontend

In another terminal:

```bash
cd score-web
nvm use                          # if you use nvm
npm install
npm start
```

When the build finishes, open [http://localhost:4200](http://localhost:4200). The page reloads automatically when you change the code.

## 6. Stop and clean up

Stop the backend and frontend with `Ctrl+C` in their terminals. To stop the containers and keep their data:

```bash
docker stop srt-repo redis
```

Start them again later with `docker start srt-repo redis`. To remove them completely, including the database data:

```bash
docker rm -f srt-repo redis
```

## Troubleshooting

| Symptom | What to check |
|---|---|
| The backend fails to start with a database connection error | The `srt-repo` container may still be loading its initial data. Check `docker logs srt-repo`, and confirm that the host port and the `DB_PORT` value match. |
| `Port already in use` for `3306`, `6379`, `9000`, or `4200` | Another program uses the port. Stop it, or publish the container on another port (`-p 3307:3306`) and set `DB_PORT` / `REDIS_PORT` accordingly. |
| `npm install` or `npm start` fails with an engine error | The Node.js version does not match `score-web/package.json`. Use the version in `score-web/.nvmrc`. |
| The Maven wrapper reports an unsupported Java version | `java -version` must report 21. Set `JAVA_HOME` to a JDK 21 installation. |
| The browser shows the page but requests to `/api` fail | The backend is not running on port `9000`. Check the backend terminal for errors. |
