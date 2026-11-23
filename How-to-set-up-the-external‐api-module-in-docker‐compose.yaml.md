The [external-api Docker image](https://hub.docker.com/repository/docker/oagi1docker/srt-external-api) is a module that provides additional programming interfaces for accessing refined core component information. This guide illustrates how to set it up on a system already configured with a `docker-compose.yml`.

## Prerequisites

* The system is connected to an OpenID Connect (OIDC) provider, which provides the JSON Web Key (JWK) endpoint for user authentication. For information on connecting to OIDC, see [the OIDC setup guide](https://github.com/OAGi/Score/wiki/How-to-set-up-OpenID-Connect-Provider-configuration-in-Score) before proceeding.
* connectCenter has been deployed using the `docker-compose.yml` in the [installation guide](https://github.com/OAGi/Score/wiki/Basic-Installation-Guide-using-Docker-for-Score-Application-Release-1.1.2-and-up#deployment).

## Setup

Deploying the external-api module takes two changes to the `docker-compose.yml`:

1. Define a new service `external-api`.
2. Provide the `RS_JWK_SET_URI` property to the `backend` service.

The following example shows these changes. Lines starting with `+` are added to the file from the installation guide; do not copy the `+` characters.

```diff
services:
  frontend:
    image: oagi1docker/srt-web:3.6.1
    ports:
      - 4200:4200
    environment:
      - GATEWAY_HOST=backend
      - GATEWAY_PORT=8080
    depends_on:
      - backend

  backend:
    image: oagi1docker/srt-http-gateway:3.6.1
    ports:
      - 8080:8080
    environment:
      - DB_HOST=db
      - DB_PORT=3306
      - REDIS_HOST=redis
      - REDIS_PORT=6379
      - JAVA_OPTS="-Xmx4096m"
+     - RS_JWK_SET_URI=https://auth.<mycompany>.com/pf/JWKS
    depends_on:
      - db
      - redis
    deploy:
      resources:
        limits:
          memory: 8192M
        reservations:
          memory: 8192M

+ external-api:
+   image: oagi1docker/srt-external-api:3.4.2
+   ports:
+     - 3000:3000
+   environment:
+     - backend_server=http://backend:8080
+   depends_on:
+     - backend

  db:
    image: oagi1docker/srt-repo:3.6.1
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

> The `external-api` image has its own version number, which is not the same as the version of the other images. The latest `external-api` release is `3.4.2`.

Then start the new service (and restart the backend so that it reads `RS_JWK_SET_URI`):

```bash
docker compose up -d
```

### Finding the value of `RS_JWK_SET_URI`

`RS_JWK_SET_URI` corresponds to your OIDC provider's `jwks_uri` configuration. You can obtain this URI using the [OIDC Discovery](https://openid.net/specs/openid-connect-discovery-1_0.html), where an OpenID server publishes its metadata at a well-known URL, typically

```
https://auth.<mycompany>.com/.well-known/openid-configuration
```

## Configuration

| Variable | Service | Description | Default |
|---|---|---|---|
| `RS_JWK_SET_URI` | `backend` | The JWK endpoint (`jwks_uri`) of your OIDC provider, used to validate the tokens presented to the external-api. | (none; required) |
| `RS_ALLOWED_TYPES` | `backend` | The token types accepted by the backend, separated by commas. | `JWT,at+jwt` |
| `backend_server` | `external-api` | The address of the connectCenter backend that the external-api calls. | (none; required) |
| `api_port` | `external-api` | The port the external-api listens on. | `3000` |
| `default_library` | `external-api` | The name of the library used when a request does not specify one. | `connectSpec` |

## Making it reachable

The deployment should be analogous to the frontend service. Like the frontend, your deployment environment will need to expose an HTTPS URL mapped to the container's port (`3000` by default). This makes it accessible within your network. Additionally, depending on your specific deployment environment, you may need to add environment variables for proxy settings.
