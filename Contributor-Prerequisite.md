connectCenter (Score) is a web application that covers several areas: core component modeling, a Java backend, an Angular frontend, a database, and standards-based schema generation. You do not need to know all of them. This page lists the background knowledge that helps for each area, so you can pick the ones that match what you want to work on.

## Where to start

- Set up your environment: [Getting Score develop environments with Docker, Node.js, and JDK](https://github.com/OAGi/Score/wiki/Getting-Score-develop-environments-with-Docker,-Node.js,-and-JDK.)
- Learn how contributions are made: [Contributing guideline](https://github.com/OAGi/Score/blob/master/docs/CONTRIBUTING.md)

## Core knowledge by area

| Area | Where in the repository | What helps | Needed for |
|---|---|---|---|
| **Frontend** | `score-web` | TypeScript, [Angular](https://angular.dev/) (components, services, RxJS), HTML/CSS | User interface changes |
| **Backend** | `score-http` | Java, [Spring Boot](https://spring.io/projects/spring-boot) (Spring Security and WebSocket in particular), REST APIs, Maven | Business logic, APIs, authentication |
| **Database** | `score-repo`, `score-http` | SQL and relational database design, MariaDB, [jOOQ](https://www.jooq.org/) (the backend's database access library), [Flyway](https://flywaydb.org/) (database migrations) | Schema and query changes |
| **Cache** | `score-http` | [Redis](https://redis.io/) basics | Session and cache behavior |
| **Domain** | - | Core Component concepts: the Core Component Technical Specification (CCTS, ISO 15000-5) | Almost every change to what connectCenter models |

## Additional knowledge, depending on the task

| Topic | Needed for |
|---|---|
| XML Schema (XSD) | Generating or changing XML schema expressions of BIEs |
| JSON Schema | Generating or changing JSON schema expressions of BIEs |
| [OpenAPI Specification](https://spec.openapis.org/oas/latest.html) (3.0 and later) | OpenAPI document generation |
| Avro schema (AVSC) | Avro expressions of BIEs |
| OpenID Connect / OAuth 2.0 | Single sign-on and authentication changes |
| Docker | Running the database and Redis locally, building and running images |
| NGINX | Deployment: the frontend image serves the application through NGINX |
| NestJS | The `score-external-api` module |
| Selenium | End-to-end tests in `score-e2e` |

## Tips for newcomers

- Start with a [GitHub issue](https://github.com/OAGi/Score/issues) that interests you, and ask in the issue or in the Slack channel before you begin. See [How to Join Discussion via Slack](https://github.com/OAGi/Score/wiki/How-to-Join-Discussion-via-Slack).
- Use connectCenter as a user first. Knowing how Core Components and BIEs behave in the application makes the code much easier to follow.
- You only need the knowledge of the area you change. Frontend-only changes do not require Java, and the reverse.
