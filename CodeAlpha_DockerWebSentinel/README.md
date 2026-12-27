# WebSentinel

Static site served by unprivileged Nginx. The image is multi-stage, the process listens on 8080 as a non-root user, and Compose adds a health check, JSON access logs, a metrics endpoint, and a smoke test.

## Run

```bash
docker compose up --build -d
curl http://localhost:8088/healthz
curl http://localhost:8088/metrics
./scripts/smoke-test.sh
```

The landing page is at `http://localhost:8088`. `/metrics` is limited to localhost and the Docker bridge range.

## Runtime details

| Concern | Implementation |
| --- | --- |
| Image | Multi-stage build copies static assets into Nginx |
| Privilege | Nginx listens on 8080 as the `nginx` user |
| Health | Docker `HEALTHCHECK` calls `/healthz` |
| Logs | JSON access logs on stdout |
| Metrics | Nginx `stub_status` at `/metrics` |
| Compose | Read-only root filesystem, dropped capabilities, `no-new-privileges`, writable tmpfs for Nginx cache |

## Make targets

```bash
make up
make status
make logs
make smoke
make down
```
