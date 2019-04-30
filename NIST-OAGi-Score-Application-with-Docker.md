This document provides a deployment guide of NIST/OAGi Score Application using [Docker](https://www.docker.com).
 
Note that the following items are designed for novice users who do not much care about Docker and its environment. If the reader has experiences to set up the application using Docker images, this can be skipped.

## Prerequisites
* [Docker Hub](https://hub.docker.com) Account granted to access [oagi1docker](https://hub.docker.com/u/oagi1docker) repositories.

If the account does not have permission to access the repository, there are no repositories can see when the page opened. Please leave a message with your hub account name if you need permission.

* [Docker CE (Community Edition)](https://docs.docker.com/install)

As of this writing, Docker CE supports most operating systems for desktop users such as Windows, Mac, and popular Linux distributions. However, there are other options; [Docker Toolbox](https://docs.docker.com/toolbox/overview), and [Docker EE (Enterprise Edition)](https://docs.docker.com/ee/supported-platforms/). Docker Toolbox is a legacy solution for older operating systems that do not meet the requirements of Docker CE, and Docker EE (Enterprise Edition) is designed for enterprise development. See [Docker Docs](https://docs.docker.com) for details.

## Structure

![Structure of NIST/OAGi Score Application](https://user-images.githubusercontent.com/16102116/56764494-ccb72c80-6772-11e9-8ce5-b31da483623d.png)

## Deployment

The simple approach to handle with multiple containers in the same context is to use the [`docker-compose`](https://docs.docker.com/compose/) tool. The following is an example of the compose file for deploying NIST/OAGi Score Application.

```
version: "3.0"
services:
  frontend:
    image: oagi1docker/srt-web:1.1.2
    ports:
      - 4200:80
    links:
      - backend
    environment:
      - GATEWAY_HOST=backend
      - GATEWAY_PORT=8080
    depends_on:
      - backend

  backend:
    image: oagi1docker/srt-http-gateway:1.1.2
    ports:
      - 8080:8080
    links:
      - db
      - redis
    environment:
      - DB_HOST=db
      - DB_PORT=3306
      - REDIS_HOST=redis
      - REDIS_PORT=6379
    depends_on:
      - db
      - redis

  db:
    image: oagi1docker/srt-repo:1.1.1.2d-mysql
    ports:
      - 3306:3306
    volumes:
      - db-volume:/var/lib/mysql

  redis:
    image: redis:3
    ports:
      - 6379:6379
    volumes:
      - redis-volume:/data

volumes:
  db-volume:
  redis-volume:
```
> An example of the `docker-compose.yml` compose file.

From the directory with the compose file, start up the application by executing `docker-compose up` command.

```
$ docker-compose up
Creating network "srt_default" with the default driver
Creating srt_db_1    ... done
Creating srt_redis_1 ... done
Creating srt_backend_1 ... done
Creating srt_web_1     ... done
Attaching to srt_redis_1, srt_db_1, srt_backend_1, srt_web_1
redis_1    | 1:M 25 Apr 18:32:23.679 * The server is now ready to accept connections on port 6379
db_1       | [Entrypoint] Initializing database
backend_1  | 25-Apr-2019 18:33:01.499 INFO [main] org.apache.catalina.startup.Catalina.start Server startup in 34220 ms
```

Type http://localhost:4200 in your browser to check the application is running.

## Updating

You might need to update your existing compose file if you want to preserve data created in prior releases. To do so, all you have to do is just put new images in your compose file as follows:

```diff
version: "3.0"
services:
  db:
    image: oagi1docker/srt-repo:1.1.1.2d-mysql
    ports:
      - 3306:3306
+   volumes:
+     - db-volume:/var/lib/mysql

  web:
-   image: oagi1docker/srt-web:1.1.1.2d-mysql
+   image: oagi1docker/srt-web:1.1.2
    ports:
-     - 8080:8080
+     - 4200:80
    links:
-     - db:srt-repo
+     - backend
-   depends_on:
-     - db
+     - backend
+   environment:
+     - GATEWAY_HOST=backend
+     - GATEWAY_PORT=8080

+ backend:
+   image: oagi1docker/srt-http-gateway:1.1.2
+   ports:
+     - 8080:8080
+   links:
+     - db
+     - redis
+   environment:
+     - DB_HOST=db
+     - DB_PORT=3306
+     - REDIS_HOST=redis
+     - REDIS_PORT=6379
+   depends_on:
+     - db
+     - redis

+ redis:
+   image: redis:3
+   ports:
+     - 6379:6379
+   volumes:
+     - redis-volume:/data

+ volumes:
+   db-volume:
+   redis-volume:
```

Another strategy is to create two different compose files and use `--file` option to `docker-compose`.
```
$ docker-compose --file docker-compose-v1.1.1.2d.yml up
...

$ docker-compose --file docker-compose-v1.1.2.yml up
...
```

Note that the `docker-compose` creates containers with the default prefix using the working directory name. For example, if the compose file is located at the `srt` directory, every container's name has the `srt_` prefix. If you do not have knowledge of managing volumes or naming containers, we recommend that the directory location and its name that compose files located will not be changed.
