# DeliveryPulse

FastAPI service used to exercise an Azure delivery path: unit tests, container build, Azure Container Registry publish, App Service deploy, and a `/healthz` smoke check.

This folder contains the application, tests, Dockerfile, and `azure-pipelines.yml`. A live Azure deployment is not recorded in this repository. Publish and deploy stages need Azure resources and Azure DevOps service connections that you create yourself.

```
GitHub or Azure Repos -> test + scan -> ACR -> App Service -> /healthz
```

## Local run

```bash
docker compose up --build
# http://localhost:8000
# http://localhost:8000/healthz
```

Without Docker:

```bash
pip install -r requirements-dev.txt
python -m unittest discover -s tests -v
uvicorn src.main:app --host 0.0.0.0 --port 8000
```

## Azure setup

1. Provision a resource group, Azure Container Registry, and Linux Web App for containers. `infra/provision.sh` is a starting script; set `RG`, `ACR`, `PLAN`, and `APP` before running it.
2. In Azure DevOps, create an Azure Resource Manager service connection and a Docker Registry service connection for the registry.
3. Set these pipeline variables. Do not put secrets or real resource names in Git:
   - `azureServiceConnection`
   - `acrServiceConnection`
   - `acrName`
   - `webAppName`
   - `resourceGroup`
4. Create a pipeline with YAML path `CodeAlpha_AzureDeliveryPulse/azure-pipelines.yml`.

The YAML defaults only the service-connection names (`azure-production`, `acr-production`). Resource names start empty so a run fails until the variables are set. Image tags use the commit SHA.

## Layout

- `src/` — application and health endpoint
- `tests/` — release contract tests
- `azure-pipelines.yml` — test, scan, build, publish, deploy, verify
- `infra/provision.sh` — Azure CLI provisioning commands
- `docker-compose.yml` — local container run

## Security

Cloud credentials stay in Azure DevOps service connections. The pipeline scans the project filesystem with Trivy during Validate.
