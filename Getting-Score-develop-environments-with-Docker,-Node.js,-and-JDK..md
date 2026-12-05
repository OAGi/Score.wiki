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

The backend has more settings than these. All of them are optional, so the steps above work without setting any; set them the same way, as environment variables before starting the backend (on Windows, use `set NAME=value` instead of `export NAME=value`). The defaults are in `score-http/src/main/resources/application.yml`, and `application-dev.yml` overrides some of them while the `dev` profile is active.

Every Spring Boot property can also be set as an environment variable by upper-casing its name and replacing `.` and `-` with `_` (for example, `score.cache.batch-size` becomes `SCORE_CACHE_BATCH_SIZE`); the entries below that show a property name instead of a variable have no dedicated variable and are set this way. Durations are written as `30s`, `10m`, `24h`, `90d` or in ISO-8601 (`PT30S`, `P3D`), and sizes as `20MB`, `1GB`.

**Database connection pool**

| Variable | Meaning | Default |
|---|---|---|
| `DB_POOL_MAXIMUM_POOL_SIZE` | Maximum number of connections in the pool. Raise it when many users work at the same time; keep it below the database's `max_connections`. | `50` |
| `DB_POOL_MINIMUM_IDLE` | Number of idle connections kept ready. | `10` |
| `DB_POOL_CONNECTION_TIMEOUT` | Milliseconds a request waits for a free connection before failing. | `30000` |
| `DB_POOL_MAX_LIFETIME` | Milliseconds after which a connection is retired and replaced. Keep it below the database's idle-connection timeout. | `1800000` |

**Redis (Sentinel and Cluster)**

Redis holds the user sessions. Without the `dev` profile, the backend deletes all keys in Redis when it starts, so every user is signed out; this cannot be turned off.

| Variable | Meaning | Default |
|---|---|---|
| `REDIS_SENTINEL_MASTER` | Master name when Redis Sentinel is used. | *(empty)* |
| `REDIS_SENTINEL_NODES` | Comma-separated `host:port` list of the Sentinel nodes. | *(empty)* |
| `REDIS_CLUSTER_NODES` | Comma-separated `host:port` list of the nodes when Redis Cluster is used. | *(empty)* |

**Public address, CORS and e-mail links**

With the `dev` profile, `SCORE_CORS_ALLOWED_ORIGINS` defaults to `http://localhost:4200,http://127.0.0.1:4200`.

| Variable | Meaning | Default |
|---|---|---|
| `SCORE_WEB_BASE_URL` | The address users open in the browser, with scheme and port (e.g. `https://connectcenter.example.org`). The links in e-mails (e-mail verification, ownership transfer) are built from it. **While it is empty, e-mails that hold a link are not sent and the GitHub integration is not available.** | *(empty)* |
| `SCORE_CORS_ALLOWED_ORIGINS` | Comma-separated origins allowed to send credentialed cross-origin requests to the API. A request whose origin has the same host name as the one it is addressed to is always accepted, so it is needed only when the web application is on another domain, a proxy rewrites `Host`, or a non-standard port sits behind nginx's `proxy_set_header Host $host` (use `$http_host` to keep the port). | *(empty)* |
| `SCORE_OWNERSHIP_TRANSFER_REQUEST_VALIDITY` | How long the link in an ownership-transfer mail is valid (ISO-8601, must be greater than zero). | `P3D` |

**Encryption of stored secrets**

The SMTP server is configured in the application, not here. The key below encrypts the secrets of the SMTP settings (the password, and the client secret and refresh token of SMTP OAuth2) when they are saved there. The OAuth2/OpenID Connect sign-in providers do not use it.

| Variable | Meaning | Default |
|---|---|---|
| `SCORE_APP_SECRET_KEY` | Saving one of those secrets fails while this is not set. 32 random bytes in Base64: `openssl rand -base64 32`. Secrets already stored are left as they are (they are read unencrypted and encrypted the next time they are saved); once they are encrypted, do not change the key, or they can no longer be read. It also keeps the passkey lookup's made-up answers stable. | *(empty)* |
| `SCORE_APP_SECRET_ACTIVE_KEY_ID` | Name of the key in use for encryption (for key rotation; `SCORE_APP_SECRET_KEY` is the key named `primary`). | `primary` |

**Passkey sign-in**

Passkey sign-in is on exactly when both `SCORE_PASSKEY_RP_ID` and `SCORE_PASSKEY_ALLOWED_ORIGINS` are set. An invalid value stops the backend from starting, with the reason in the error.

| Variable | Meaning | Default |
|---|---|---|
| `SCORE_PASSKEY_RP_ID` | The domain passkeys are bound to, as a bare host name (`connectcenter.example.org`: no scheme, port or path). Changing it later makes every registered passkey stop working. | *(empty)* |
| `SCORE_PASSKEY_ALLOWED_ORIGINS` | Comma-separated addresses users open, with scheme and port. Each must be under the RP ID. Plain `http` is allowed only for `localhost`. | *(empty)* |
| `SCORE_PASSKEY_RP_NAME` | Name the browser shows when it asks about the passkey. | RP ID |
| `SCORE_PASSKEY_RATE_LIMIT_LOOKUP_PER_IP` | Username lookups allowed per client address and minute (per backend instance). | `10` |
| `SCORE_PASSKEY_RATE_LIMIT_PER_IP` | Sign-in option requests (autofill, passkey button) allowed per client address and minute. | `30` |
| `SCORE_PASSKEY_RATE_LIMIT_PER_USERNAME` | Lookups of one username per minute, whichever address asks. | `5` |
| `SCORE_PASSKEY_CLIENT_IP_HEADERS` | Headers, in order of preference, from which the client address is read behind a proxy or CDN (e.g. `CF-Connecting-IP,True-Client-IP,X-Forwarded-For`). Empty = use the connection's address. List only headers your own edge proxy sets or overwrites. | `X-Forwarded-For` |
| `SCORE_PASSKEY_TRUSTED_PROXIES` | Addresses or CIDR ranges whose headers are believed; `*` for any. A request from any other address is taken at its connection address. | private and loopback networks |

**Access with bearer tokens (resource server)**

| Variable | Meaning | Default |
|---|---|---|
| `RS_JWK_SET_URI` | JWK Set URL of the issuer whose access tokens the API accepts. | *(empty)* |
| `RS_ALLOWED_TYPES` | Accepted JWT `typ` header values. | `JWT,at+jwt` |

**GitHub integration**

Needs `SCORE_WEB_BASE_URL` (or `SCORE_GITHUB_WEB_BASE_URL`).

| Variable | Meaning | Default |
|---|---|---|
| `SCORE_GITHUB_ENABLED` | Turns the integration on. | `false` |
| `GITHUB_CLIENT_ID` | Client ID of your GitHub OAuth App. | *(empty)* |
| `GITHUB_CLIENT_SECRET` | Client secret of that OAuth App. | *(empty)* |
| `GITHUB_OAUTH_SCOPE` | OAuth scope requested when a user connects. | `repo` |
| `GITHUB_REDIRECT_URI` | Callback URL registered in the OAuth App; set it to `<public address>/api/integration/github/callback`. | `http://localhost:4200/api/integration/github/callback` |
| `GITHUB_WEBHOOK_SECRET` | Secret used to verify webhook calls from GitHub. | *(empty)* |
| `SCORE_GITHUB_DEFAULT_REPO_URL` | Repository whose issues can be linked to core components by default. | `https://github.com/OAGi/oagis` |
| `SCORE_GITHUB_WEB_BASE_URL` | Gives the GitHub integration an address of its own. | *(empty → `SCORE_WEB_BASE_URL`)* |

**GitHub Projects board sync**

| Variable | Meaning | Default |
|---|---|---|
| `SCORE_GITHUB_PROJECT_ENABLED` | Moves a linked issue on a GitHub Projects (v2) board when the component's state changes. Users must reconnect to grant the extra `project` and `read:org` scopes. | `false` |
| `SCORE_GITHUB_PROJECT_URL` | The board; its owner, type and number are taken from the URL. | `https://github.com/orgs/OAGi/projects/8` |
| `SCORE_GITHUB_PROJECT_STATUS_FIELD` | Name of the board's single-select field to update. | `Status` |
| `SCORE_GITHUB_PROJECT_DEFAULT_FIELD_OPTION` | Option a newly linked issue (and a cancelled revision) is placed in. Match the field's Default option; blank = do not place. | `New` |
| `SCORE_GITHUB_PROJECT_FIELD_OPTION_WIP` | Option for state WIP. | `Implementing` |
| `SCORE_GITHUB_PROJECT_FIELD_OPTION_DRAFT` | Option for state Draft. | `Implemented` |
| `SCORE_GITHUB_PROJECT_FIELD_OPTION_CANDIDATE` | Option for state Candidate. | `Candidate` |
| `SCORE_GITHUB_PROJECT_FIELD_OPTION_RELEASE_DRAFT` | Option for state Release Draft. | `Ready for release` |

**Logging**

With the `dev` profile these variables have no effect, because `application-dev.yml` fixes the levels.

| Variable | Meaning | Default |
|---|---|---|
| `LOG_LEVEL_SCORE` | Level for the application's own code (`org.oagi.score`). Use `DEBUG` when diagnosing. | `INFO` |
| `LOG_LEVEL_SPRING` | Level for Spring (including WebSocket and messaging). | `INFO` |
| `LOG_LEVEL_SPRING_SECURITY` | Level for Spring Security (login and authorization decisions). | `INFO` |
| `LOG_LEVEL_JOOQ` | Level for jOOQ; `DEBUG` prints every SQL statement. | `INFO` |

**Core component cache**

The defaults are the smallest values measured to be enough; there is rarely a reason to change them.

| Property (variable) | Meaning | Default |
|---|---|---|
| `spring.cache.type` (`SPRING_CACHE_TYPE`) | Provider of the cache of core-component records: `caffeine` (in the JVM), `redis` (one round trip per lookup) or `none`. | `caffeine` |
| `spring.cache.caffeine.spec` (`SPRING_CACHE_CAFFEINE_SPEC`) | Size and expiry of the `caffeine` cache. | `maximumSize=200000,expireAfterWrite=600s` |
| `spring.cache.redis.time-to-live` (`SPRING_CACHE_REDIS_TIME_TO_LIVE`) | Expiry of entries when the cache is in Redis. | `10m` |
| `score.cache.batch-size` | Most ids sent to the database in one `IN` list. | `500` |
| `score.cache.max-prefetched-dependencies` | How many times one request reads dependencies ahead. | `4` |
| `score.cache.propagation` | When a record changes, also forget the records derived from it (`on`), only log which would be forgotten (`shadow`), or forget only the changed one (`off`). | `on` |

**Release management**

The `score.release-package-load.*` properties apply to loading a release package.

| Property | Meaning | Default |
|---|---|---|
| `score.release.in-progress-timeout` | How long an unfinished release may run before it is taken to have been abandoned. | `PT30M` |
| `score.release.recovery-interval` | How often abandoned releases are recovered. | `PT5M` |
| `score.release.recovery-initial-delay` | Delay from start to the first recovery. | `PT1M` |
| `score.release-package-load.max-package-size` | Largest package, in bytes. | `1073741824` (1 GiB) |
| `score.release-package-load.upload-directory` | Where uploaded packages wait for loading. | *(empty: temp directory)* |
| `score.release-package-load.upload-ttl` | How long a package that was not loaded is kept. | `PT6H` |
| `score.release-package-load.upload-sweep-interval` | How often expired uploads are deleted. | `PT15M` |
| `score.release-package-load.delta` | Number from which the users' records are numbered in a loaded package. | `100000000` |
| `score.release-package-load.lock-wait` | How long the swap waits for a lock another connection holds before it is given up. | `PT30S` |
| `score.release-package-load.drain-wait` | How long a load waits for running writers to finish before it is given up (nothing is changed). | `PT60S` |
| `score.release-package-load.write-wait` | How long a writer waits while writing is stopped before it is refused. | `PT60S` |
| `score.release-package-load.stale-after` | How long a load may stand still before it is taken to have been abandoned. | `PT2H` |
| `score.release-package-load.retention` | How long the schemas kept for an undo are retained. | `P7D` |
| `score.release-package-load.purge-interval` | How often loads older than the retention are discarded. | `PT1H` |
| `score.release-package-load.purge-initial-delay` | Delay from start to the first purge. | `PT5M` |
| `score.release-package-load.recovery-interval` | How often abandoned loads are taken back. | `PT10M` |
| `score.release-package-load.recovery-initial-delay` | Delay from start to the first recovery. | `PT2M` |

**Uploads and background jobs**

| Property | Meaning | Default |
|---|---|---|
| `spring.servlet.multipart.max-file-size`, `spring.servlet.multipart.max-request-size` | Largest upload (one file, and one request). | `10MB` |
| `score.async.redis.exclusive` | Of several backend instances, only one handles each background job. | `true` |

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
