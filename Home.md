Welcome to the connectCenter (Score) wiki!

connectCenter is an open source tool of the [Open Applications Group (OAGi)](https://oagi.org), developed in collaboration with its members (notably NIST). It helps you work with the Core Component Specification (CCS/CCTS): specify a context, select and profile core components, and produce XML Schema, JSON Schema, and OpenAPI specifications from the profiled components.

> **Naming note:** connectCenter was formerly named *Score*, and before that *Semantic Refinement Tool* (*SRT*). You will still see the names Score and SRT in repository names, Docker images (`srt-web`, `srt-http-gateway`, `srt-repo`), and older documents.

This wiki covers installing, operating, and contributing to connectCenter. For how to *use* the application, see the [User Guide](https://oagi.github.io/Score/).

## Start here

| I want to... | Go to |
|---|---|
| Install connectCenter with Docker | [Basic Installation Guide using Docker](https://github.com/OAGi/Score/wiki/Basic-Installation-Guide-using-Docker-for-Score-Application-Release-1.1.2-and-up) |
| See what is new in a release, or how to upgrade to it | [Release Detail](https://github.com/OAGi/Score/wiki/Release-Detail) |
| Learn how to use the application | [User Guide](https://oagi.github.io/Score/) |
| Ask a question or discuss an issue | [How to Join Discussion via Slack](https://github.com/OAGi/Score/wiki/How-to-Join-Discussion-via-Slack) |
| Report a bug or request a feature | [GitHub issues](https://github.com/OAGi/Score/issues) |

## Installation and operation

| Page | What it covers |
|---|---|
| [Basic Installation Guide using Docker](https://github.com/OAGi/Score/wiki/Basic-Installation-Guide-using-Docker-for-Score-Application-Release-1.1.2-and-up) | Deploying the four containers (frontend, backend, database, Redis) with Docker Compose, and updating to a new release. |
| [Release Detail](https://github.com/OAGi/Score/wiki/Release-Detail) | Release notes of every release, newest first, with the steps needed to upgrade. |
| [Score Release Numbering Scheme](https://github.com/OAGi/Score/wiki/Score-Release-Numbering-Scheme) | What the numbers in a release mean, which Docker images a release provides, and how database changes are applied. |
| [How to backup and restore Score data](https://github.com/OAGi/Score/wiki/How-to-backup-and-restore-Score-data) | Backing up and restoring the database with a SQL client or the command line, with or without Docker. |

## Sign-in and integration

| Page | What it covers |
|---|---|
| [How to set up OpenID Connect Provider configuration in Score](https://github.com/OAGi/Score/wiki/How-to-set-up-OpenID-Connect-Provider-configuration-in-Score) | Single sign-on through an external OpenID Connect identity provider such as Google. |
| [How to set up Passkey sign-in in Score](https://github.com/OAGi/Score/wiki/How-to-set-up-Passkey-sign-in-in-Score) | Enabling passkey (WebAuthn) sign-in for local accounts. Available from 3.6.0. |
| [How to set up the external-api module in docker-compose.yaml](https://github.com/OAGi/Score/wiki/How-to-set-up-the-external%E2%80%90api-module-in-docker%E2%80%90compose.yaml) | Adding the `external-api` module, which provides additional programming interfaces for refined core component information. |

## Contributing

| Page | What it covers |
|---|---|
| [Contributor Prerequisite](https://github.com/OAGi/Score/wiki/Contributor-Prerequisite) | The background knowledge that helps for each area of the code. |
| [Getting Score develop environments with Docker, Node.js, and JDK](https://github.com/OAGi/Score/wiki/Getting-Score-develop-environments-with-Docker,-Node.js,-and-JDK.) | Running the database, backend, and frontend on your own machine. |
| [Contributing guideline](https://github.com/OAGi/Score/blob/master/docs/CONTRIBUTING.md) | How an issue becomes a change: discussion, branches, tests, and pull requests. |
| [How to Join Discussion via Slack](https://github.com/OAGi/Score/wiki/How-to-Join-Discussion-via-Slack) | Joining the OAGi Slack workspace and the `score-tool-general` channel. |

## Related links

* Source code: [github.com/OAGi/Score](https://github.com/OAGi/Score)
* Docker images: [hub.docker.com/u/oagi1docker](https://hub.docker.com/u/oagi1docker) (access requires permission; see the installation guide)
* OAGi: [oagi.org](https://oagi.org)
