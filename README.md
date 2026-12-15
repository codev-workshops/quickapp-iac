# App-Specific Infrastructure as Code

## QuickApp monolith delivery

`charts/quickapp-monolith` deploys the single ASP.NET Core/Angular image built
by `quickapp-monolith`. It uses SQL Server, not PostgreSQL or RabbitMQ. The
decomposition charts documented below are for separate source repositories and
are not deployed by the monolith's Argo CD Applications.

- **Local:** `gitops/local.yaml` watches the local Git mirror's `cd-dev` branch,
  uses `environments/local/`, and deploys to `quickapp-local`. See the shared
  services `local/README.md` for the kind + act walkthrough.
- **KSite:** `gitops/ksite.yaml` watches this GitHub repository's `cd-dev` branch
  and targets `quickapp-ksite` in the cluster running Argo CD. Apply it only
  to that Argo CD instance after the delivery changes are merged. Register
  read access to this repository in Argo CD, create the namespace, and provision
  the `quickapp-db` Secret with key `connection-string` for the dedicated SQL
  Server. The KSite overlay does not deploy local SQL Server or expose an
  ingress; configure approved TLS ingress and SQL connectivity for the actual
  environment before use. The monolith currently seeds built-in demo accounts
  and uses ephemeral OIDC keys by default; remove or rotate the demo accounts
  and provision durable signing/encryption keys before exposing it.

For GitHub Actions, provision ECR repository `workshop/quickapp-monolith`;
set repository variables `AWS_REGION`, `QUICKAPP_REGISTRY` (ECR hostname),
and `QUICKAPP_AWS_ROLE_ARN` (OIDC push role). Set secret `QUICKAPP_IAC_TOKEN`
to a narrowly scoped credential with contents write access to this repository
and permission to update `cd-dev` under its branch rules. Argo CD deploys only
after CI pushes the image and commits its SHA tag in
`environments/ksite/image-values.yaml`.

## Decomposed application

Helm charts and Kubernetes manifests for the decomposed .NET + Angular application. This repo contains **only** app-specific resources — shared platform infrastructure (EKS cluster, networking, ingress, monitoring) lives in [`platform-engineering-shared-services`](https://github.com/Cognition-Partner-Workshops/platform-engineering-shared-services).

## Architecture

```
EKS Cluster (managed by platform-engineering-shared-services)
├── ingress-nginx (shared)
├── cert-manager (shared)
├── monitoring (shared)
│
└── app namespace: decomposition-app
    ├── api-gateway          ← this repo
    ├── identity-service     ← this repo
    ├── customer-service     ← this repo
    ├── order-service        ← this repo
    ├── product-service      ← this repo
    ├── notification-service ← this repo
    ├── shell-mfe            ← this repo
    ├── identity-mfe         ← this repo
    ├── customer-mfe         ← this repo
    ├── order-mfe            ← this repo
    ├── product-mfe          ← this repo
    ├── postgresql            ← this repo (per-service DBs)
    └── rabbitmq              ← this repo (message broker)
```

## Helm Charts

| Chart | Description |
|-------|-------------|
| `api-gateway` | YARP-based API gateway — routes to backend microservices |
| `identity-service` | Auth and user management microservice |
| `customer-service` | Customer CRUD microservice |
| `order-service` | Order management microservice |
| `product-service` | Product catalog microservice |
| `notification-service` | Email/in-app notification microservice |
| `shell-mfe` | Angular shell host (Module Federation) |
| `identity-mfe` | Angular identity remote MFE |
| `customer-mfe` | Angular customer remote MFE |
| `order-mfe` | Angular order remote MFE |
| `product-mfe` | Angular product remote MFE |

## Environments

| Environment | Namespace | Description |
|-------------|-----------|-------------|
| `dev` | `decomposition-dev` | Development — lower resource limits, debug logging |
| `staging` | `decomposition-staging` | Pre-production validation |
| `prod` | `decomposition-prod` | Production deployment |

## Usage

```bash
# Deploy to dev
helm upgrade --install api-gateway charts/api-gateway \
  -f environments/dev/values.yaml \
  -n decomposition-dev --create-namespace

# Deploy all services to dev
for chart in charts/*/; do
  name=$(basename "$chart")
  helm upgrade --install "$name" "$chart" \
    -f "environments/dev/values.yaml" \
    -n decomposition-dev --create-namespace
done
```

## Prerequisites

- EKS cluster provisioned by [`platform-engineering-shared-services`](https://github.com/Cognition-Partner-Workshops/platform-engineering-shared-services)
- `kubectl` configured for the target cluster
- Helm 3.x installed
- Container images pushed to ECR (build from the microservices and microfrontends repos)

## Related Repositories

| Repo | Purpose |
|------|---------|
| [`app_dotnet_angular_containerized_decomposition_monolith`](https://github.com/Cognition-Partner-Workshops/app_dotnet_angular_containerized_decomposition_monolith) | Before-state monolith |
| [`app_dotnet_angular_containerized_decomposition_microservices`](https://github.com/Cognition-Partner-Workshops/app_dotnet_angular_containerized_decomposition_microservices) | .NET microservices source |
| [`app_dotnet_angular_containerized_decomposition_microfrontends`](https://github.com/Cognition-Partner-Workshops/app_dotnet_angular_containerized_decomposition_microfrontends) | Angular micro-frontends source |
| [`platform-engineering-shared-services`](https://github.com/Cognition-Partner-Workshops/platform-engineering-shared-services) | Shared EKS + platform infra |
