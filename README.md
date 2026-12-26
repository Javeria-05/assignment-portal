# Assignment Submission Portal

Containerised CI for the assignment submission portal, built with Docker, Docker Compose and Jenkins.

> **CSC418 DevOps - Lab Final Examination**
> Javeria Irum (FA23-BSE-063)

| | |
|---|---|
| **Repository** | https://github.com/Javeria-05/assignment-portal |
| **Docker Hub** | https://hub.docker.com/r/javeria05/assignment-portal |
| **Example image** | `javeria05/assignment-portal:2e44816cfdc6d36c9c7276a39d30cdc650e7482f` |

## Overview

Students submit their name, registration number, assignment title and URL. Valid submissions are saved in a JSON file inside one data directory and listed on the same page.

| Variable | Purpose | Value in the container |
|---|---|---|
| `DATA_DIR` | Directory that holds `submissions.json` | `/data` |
| `PORT` | Port the portal listens on (`0.0.0.0`) | `5000` |

The tests use their own temporary directory and never write to the portal's real data.

## Project files

| File | Purpose |
|---|---|
| `app.py`, `templates/`, `static/` | The Flask portal |
| `tests/test_app.py` | The three automated tests |
| `Dockerfile`, `.dockerignore` | Portal image |
| `compose.yaml` | Portal service, test service and named volume |
| `Jenkinsfile` | CI pipeline |
| `jenkins/` | Jenkins image with the Docker CLI and Compose |

## Method 1: Dockerfile

Build the image:

```bash
docker build -t assignment-portal:1.0 .
```

Run the tests:

```bash
docker run --rm assignment-portal:1.0 python -m pytest -v
```

Start the portal at http://localhost:5000 :

```bash
docker run -d --name portal -p 5000:5000 -v portal-data:/data assignment-portal:1.0
```

Check persistence. Save a submission, then replace the container:

```bash
docker rm -f portal
docker run -d --name portal -p 5000:5000 -v portal-data:/data assignment-portal:1.0
```

The submission is still listed. Remove this container before using Method 2, because both use port 5000:

```bash
docker rm -f portal
```

![Tests in a container](docs/screenshots/01-docker-build-and-test.png)
![Submission saved](docs/screenshots/02-docker-submission-saved.png)
![Container removed](docs/screenshots/03-docker-container-removed.png)
![Submission still listed](docs/screenshots/04-docker-submission-survives.png)
![Named volume](docs/screenshots/05-docker-volume.png)

## Method 2: Docker Compose

Build and start the portal:

```bash
docker compose up -d --build
```

Run the tests:

```bash
docker compose run --rm tests
```

Check persistence:

```bash
docker compose down
docker compose up -d
```

`docker compose down` removes the container and network but keeps the named volume `assignment-portal-data`. `docker compose down -v` also deletes the volume, so all saved submissions would be lost.

![Portal and tests](docs/screenshots/06-compose-up-and-tests.png)
![Submission saved](docs/screenshots/07-compose-submission-saved.png)
![Down and up](docs/screenshots/08-compose-down-up.png)
![Submissions still listed](docs/screenshots/09-compose-submission-survives.png)

## Jenkins setup

Start Jenkins at http://localhost:8082 :

```bash
docker compose -f jenkins/compose.yaml up -d --build
docker compose -f jenkins/compose.yaml exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

The Jenkins container uses the host's Docker engine through the mounted Docker socket.

Create a Pipeline job:

- Trigger: **GitHub hook trigger for GITScm polling**
- Definition: **Pipeline script from SCM**, Git, branch `*/main`, script path `Jenkinsfile`
- Credential: username and access token for Docker Hub, stored in Jenkins with the ID `dockerhub`

### Webhook

GitHub cannot reach Jenkins on localhost, so a [smee.io](https://smee.io) channel relays the webhook. Keep this running:

```bash
docker run --rm -it --network portal-jenkins_default node:lts-alpine npx -y smee-client -u <SMEE_URL> -t "http://jenkins:8080/github-webhook/?relay=smee"
```

In the GitHub repository settings, add a webhook with the smee URL, content type `application/json` and the push event.

![Webhook deliveries](docs/screenshots/10-webhook-delivery.png)
![Webhook relay](docs/screenshots/11-webhook-relay.png)

## Pipeline

| Stage | What it does |
|---|---|
| Docker Info | Prints `docker version` and `docker compose version` |
| Build | Builds the image and tags it with the build number |
| Test with Docker | Runs the tests with `docker run` in that image |
| Test with Compose | Runs the same tests through the Compose test service |
| Push to Docker Hub | Pushes the tested image, tagged with the commit SHA |
| Deploy | Updates the portal with Docker Compose on the same volume |
| Verify Deployment | Waits until the portal is healthy and answers an HTTP request |

A failing test fails the build and skips every later stage, so the running portal and its data stay unchanged. Test results are published as JUnit reports, and test containers are removed after every run.

## Demonstration

### 1. Passing push

![Build 2 passed](docs/screenshots/12-build-2-passed.png)

### 2. Defect: build fails, Deploy is skipped, portal unchanged

![Build 3 failed](docs/screenshots/13-build-3-failed.png)
![Deploy skipped](docs/screenshots/14-build-3-deploy-skipped.png)
![Same container still running](docs/screenshots/15-portal-unchanged-container.png)
![Submission still listed](docs/screenshots/16-portal-unchanged-data.png)

### 3. Fix: build passes, portal redeployed, data kept

![Build 4 passed](docs/screenshots/17-build-4-fixed.png)
![Submission still listed](docs/screenshots/18-portal-after-fix.png)
![Volume list](docs/screenshots/19-volume-ls.png)
![Volume details](docs/screenshots/20-volume-inspect.png)

## Bonus

### Docker Hub

Images are pushed to https://hub.docker.com/r/javeria05/assignment-portal with the commit SHA as the tag. The token is kept in the Jenkins credentials store.

![Build 5 passed](docs/screenshots/21-build-5-passed.png)
![Jenkins credential](docs/screenshots/23-jenkins-credential.png)
![Docker Hub tags](docs/screenshots/24-docker-hub.png)

### Health-checked deployment

![Healthy and HTTP 200](docs/screenshots/22-health-check.png)

## Midterm files

The GitHub Actions workflow, `receiver/`, `scripts/` and `site/` are kept from the lab midterm and are not part of this pipeline.
