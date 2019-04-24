This document provides a deployment guide of NIST/OAGi Score Application using [Docker](https://www.docker.com).
 
Note that the following items are designed for novice users who do not much care about Docker and its environment. If the reader has experiences to set up the application using Docker images, this can be skipped.

## Prerequisites
* [Docker Hub](https://hub.docker.com) Account granted to access [oagi1docker](https://hub.docker.com/u/oagi1docker) repositories.

If the account does not have permission to access the repository, there are no repositories can see when the page opened. Please leave a message with your hub account name if you need permission.

* [Docker CE (Community Edition)](https://docs.docker.com/install)

As of this writing, Docker CE supports most operating systems for desktop users such as Windows, Mac, and popular Linux distributions. However, there are other options; [Docker Toolbox](https://docs.docker.com/toolbox/overview), and [Docker EE (Enterprise Edition)](https://docs.docker.com/ee/supported-platforms/). Docker Toolbox is a legacy solution for older operating systems that do not meet the requirements of Docker CE, and Docker EE (Enterprise Edition) is designed for enterprise development. See [Docker Docs](https://docs.docker.com) for details.

## Deployment

```
version: '3'
services:
  frontend:
    image: oagi1docker/srt-web:1.1.2
    ports:
      - "4200:4200"
    links:
      - backend
    environments:
      - GATEWAY_HOST=backend
      - GATEWAY_PORT=9000

  backend:
    image: oagi1docker/srt-http-gateway:1.1.2
    ports:
      - "9000:9000"
    links:
      - repo
      - redis
    environment:
      - REPO_HOST=repo
      - REPO_PORT=3306
      - REDIS_HOST=redis
      - REDIS_PORT=3306

  repo:
    image: oagi1docker/srt-repo:1.1.1.2d-mysql
    ports:
      - "3306:3306"

  redis:
    image: redis:3
    ports:
      - "6379:6379"
```
> The `docker-compose.yml` compose file.
