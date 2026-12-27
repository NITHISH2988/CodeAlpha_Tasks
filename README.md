# CodeAlpha DevOps Tasks

[![CI](https://github.com/NITHISH2988/CodeAlpha_Tasks/actions/workflows/ci.yml/badge.svg)](https://github.com/NITHISH2988/CodeAlpha_Tasks/actions/workflows/ci.yml)

Four internship projects covering Azure Pipelines, Jenkins remoting, Gradle on Java 21, and a Dockerized Nginx service. Each folder is a self-contained lab with its own README.

GitHub Actions at the repository root builds and tests what can run without cloud credentials: Gradle, Python unit tests, Docker image builds, container smoke tests, Compose validation, and Trivy scans. Azure and Jenkins still need their own runtimes; this repository does not include a recorded Azure deployment or a completed Jenkins controller run.

## Projects

| Project | What it is | Main tools |
| --- | --- | --- |
| [Azure Delivery Pulse](CodeAlpha_AzureDeliveryPulse/) | FastAPI service with an Azure Pipelines definition for test, image publish, App Service deploy, and `/healthz` check | Python 3.12, FastAPI, Docker, Azure Pipelines, ACR, App Service |
| [Jenkins Remote Mesh](CodeAlpha_JenkinsRemoteMesh/) | Jenkins controller plus an inbound agent on a private Docker network | Jenkins LTS, Docker Compose, Jenkinsfile |
| [Gradle Release Radar](CodeAlpha_GradleReleaseRadar/) | Java 21 HTTP service with unit tests, JaCoCo, and a container image | Java 21, Gradle, JUnit, Docker |
| [Docker Web Sentinel](CodeAlpha_DockerWebSentinel/) | Static site served by unprivileged Nginx with health, metrics, and a smoke test | Docker, Nginx, Compose |

## Run locally

Prerequisites: Docker with Compose, Java 21 for the Gradle project, Python 3.12 for DeliveryPulse tests.

```bash
# Azure Delivery Pulse
cd CodeAlpha_AzureDeliveryPulse
docker compose up --build
# http://localhost:8000  and  http://localhost:8000/healthz

# Gradle Release Radar
cd CodeAlpha_GradleReleaseRadar
./gradlew test jacocoTestReport run
# http://localhost:8080/healthz

# Docker Web Sentinel
cd CodeAlpha_DockerWebSentinel
docker compose up --build -d
./scripts/smoke-test.sh
# http://localhost:8088

# Jenkins Remote Mesh
cd CodeAlpha_JenkinsRemoteMesh
docker compose up -d
# Follow that project's README to attach the inbound agent
```

Azure publish and deploy steps need an Azure DevOps organization, service connections, and the pipeline variables listed in `CodeAlpha_AzureDeliveryPulse/azure-pipelines.yml`. Those values are intentionally empty in Git.

## Continuous integration

The root workflow [`.github/workflows/ci.yml`](.github/workflows/ci.yml) runs on pushes to `main` and on pull requests. It does not push images or deploy to Azure.

## License

[MIT](LICENSE)
