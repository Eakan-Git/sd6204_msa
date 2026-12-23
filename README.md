# sd6204_msa

Todo app for the SD6204 assignment: React frontend, Node.js backend, MongoDB 6.0.

| Path | What it does |
|---|---|
| `frontend/`, `backend/` | App code and Dockerfiles |
| `compose.yaml` | Runs the frontend, backend and `mongo` locally |
| `compose.monitoring.yaml`, `monitoring/` | Adds local Prometheus and Grafana |
| `Jenkinsfile` | Builds both images, pushes them to ECR tagged with the commit SHA, deploys to `msa-jenkins` on EKS |

Infrastructure and Kubernetes manifests are in
[sd6204_aws_infrastructure](https://github.com/Eakan-Git/sd6204_aws_infrastructure) and
[sd6204_azure_infrastructure](https://github.com/Eakan-Git/sd6204_azure_infrastructure). The Azure pipeline is also in the
Azure repo.

## Run locally

Needs Docker with Compose. Ports 3000, 3001 and 9090 must be free.

```
docker compose -f compose.yaml -f compose.monitoring.yaml up -d --build
```

| What | Address |
|---|---|
| Todo app | <http://localhost:3000> |
| Prometheus targets | <http://localhost:9090/targets> |
| Grafana (no login) | <http://localhost:3001> |

The backend serves its metrics at `/metrics`, inside the Docker network only. Grafana starts with the Prometheus data
source and no dashboards.

For the app without monitoring, run `docker compose up -d --build`.

## Stop

```
docker compose -f compose.yaml -f compose.monitoring.yaml down
```

Todos stay in the `data/` folder.
