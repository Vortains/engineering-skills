---
name: devops-cloud-infra
description: Reference skill for Docker/Moby, Docker Compose, Terraform, GitHub Actions runners, OpenTelemetry Collector, Prometheus, Grafana, and Kubernetes. Use when containerizing apps, writing Terraform modules, configuring CI runners, building observability pipelines, or deploying to Kubernetes.
---

# DevOps, Cloud & Infrastructure

Reference guide synthesizing patterns from:
- `moby/moby`
- `docker/compose`
- `hashicorp/terraform`
- `actions/runner`
- `open-telemetry/opentelemetry-collector`
- `prometheus/prometheus`
- `grafana/grafana`
- `kubernetes/kubernetes`

## 1. Containers & Compose (`moby/moby`, `docker/compose`)
- **Dockerfiles**: Use multi-stage builds (`builder` -> minimal `distroless`/`alpine` runtime); run as non-root `USER`; order layers from least-frequently changed (OS/deps) to most-frequently changed (source); pin base image digests/versions.
- **Compose**: Define `healthcheck`s + `depends_on: { condition: service_healthy }` for deterministic local startup; use `.env` files excluded from Git.

## 2. Infrastructure as Code (`hashicorp/terraform`)
- **State & Locking**: Store state remotely (S3/GCS + state locking); never commit `.tfstate` or `.tfvars` with secrets.
- **Modularity**: Structure reusable modules with typed `variable`s, `validation` blocks, and minimal `output`s; run `terraform fmt -check`, `terraform validate`, and `terraform plan` in PR CI before `apply`.

## 3. CI/CD Runners (`actions/runner`)
- **Self-Hosted Security**: Never run self-hosted runners on public repos (fork PRs can execute arbitrary code); prefer ephemeral/auto-scaling runners (ARC) that wipe state between jobs.
- **Supply Chain**: Pin third-party Actions to full 40-char commit SHAs; grant minimal `permissions:` per workflow (`contents: read`).

## 4. Observability (`opentelemetry-collector`, `prometheus`, `grafana`)
- **OTel Collector**: Configure explicit `receivers` -> `processors` (`memory_limiter`, `batch`, `attributes`/PII redaction) -> `exporters`; always include `memory_limiter` first to prevent OOMs.
- **Prometheus**: Keep metric label cardinality low (never put `user_id`, `request_id`, or raw URLs in labels); instrument RED (Rate, Errors, Duration) and USE (Utilization, Saturation, Errors) metrics.
- **Grafana**: Provision dashboards and alerting rules as code (JSON/YAML) rather than manual UI edits.

## 5. Kubernetes (`kubernetes/kubernetes`)
- **Reliability**: Set `requests` and `limits` (avoid CPU limits if throttling hurts latency, or size carefully), `livenessProbe`, `readinessProbe`, and `PodDisruptionBudget`s.
- **Security**: Enforce `runAsNonRoot: true`, `readOnlyRootFilesystem: true`, `allowPrivilegeEscalation: false`, and `NetworkPolicy` default-deny ingress/egress.
