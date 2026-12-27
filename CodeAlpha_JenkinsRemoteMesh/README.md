# RemoteMesh

Jenkins controller and inbound agent lab. The controller serves the UI. Builds that use `Jenkinsfile` request the `linux-amd64` label so they run on the agent.

```
Browser -> Jenkins controller :8080
                 |
                 +-> inbound agent (label: linux-amd64)
                      private Compose network
```

This repository does not include screenshots or logs from a completed controller run. Start the lab locally to produce that evidence.

## Start the lab

```bash
docker compose up -d
docker compose logs -f jenkins
```

Open `http://localhost:8080`. The first-run unlock key is:

```bash
docker compose exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

Create an inbound agent named `mesh-agent`, set the remote root to `/home/jenkins/agent`, label it `linux-amd64`, and copy the agent secret into a local `.env` file based on `.env.example`. Then:

```bash
docker compose up -d agent
```

## Pipeline

`Jenkinsfile` requests `linux-amd64`, checks the runtime architecture, writes `build-attestation.json`, and archives it. Point a Jenkins job at this repository and the `CodeAlpha_JenkinsRemoteMesh/Jenkinsfile` path after the agent is online.

## Lab constraints

- Controller and agent share a dedicated Compose network. The controller UI is published on port 8080.
- The agent has no Docker socket mounted.
- Agent secrets belong in Jenkins credentials or an ignored `.env` file.
- Workspaces are cleaned after the sample pipeline.
- Controller state is stored in the `jenkins_home` volume.
