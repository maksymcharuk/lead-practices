---
name: delivery-cloud-hosting-config
description: Cloud fundamentals for frontend apps - static hosting on object storage plus CDN, SPA fallback routing, DNS and TLS, containers for SSR, runtime vs build-time environment config, secrets handling, IAM least privilege, infrastructure as code, regions and cost awareness. Use when deploying a frontend or SSR app, configuring hosting/CDN, handling environment variables or secrets, writing Dockerfiles or IaC, or estimating cloud cost.
---

# Cloud hosting and configuration

## Static SPA hosting
- [ ] Object storage (S3/GCS/Azure Blob) or a static host, fronted by a CDN; bucket not public — CDN accesses it via origin access control.
- [ ] SPA fallback: unknown paths return `index.html` with 200 (rewrite), but real 404s for missing assets.
- [ ] Cache headers per `dev-api-http-caching` (immutable hashed assets, `no-cache` index.html); invalidate `index.html` on deploy.
- [ ] Security headers and CSP set at the CDN/edge.
- [ ] HTTPS only, TLS 1.2+, HSTS; certificates automated (ACM/Let's Encrypt).
- [ ] Custom error pages; compression (Brotli) at the CDN.

## SSR / containers
- [ ] Multi-stage Docker build, small runtime image (distroless/alpine), non-root user, `NODE_ENV=production`, health endpoint, graceful shutdown on SIGTERM.
- [ ] Autoscaling on CPU/latency; timeouts to upstreams; CDN in front to cache what's cacheable.
- [ ] Serverless/edge for SSR only if cold starts and runtime limits are acceptable.

## Configuration
- [ ] **Runtime config** for anything that differs per environment: app fetches `/config.json` (or server injects it) at startup → one artefact for all envs.
- [ ] Build-time env vars only for truly build-time things. Remember: anything in the frontend bundle is public.
- [ ] Config is validated at startup (schema) and fails loudly.

## Secrets
- [ ] Secrets live in a secret manager (AWS Secrets Manager, Vault, GitHub encrypted secrets), never in the repo, images, or frontend.
- [ ] CI uses OIDC federation to the cloud instead of long-lived keys.
- [ ] Rotate on exposure; secret scanning in CI and push protection on.

## IAM and IaC
- [ ] Least privilege per pipeline and service; separate accounts/projects per environment.
- [ ] Infrastructure as code (Terraform, CDK, Pulumi, Bicep) reviewed via PR; no click-ops in prod; drift detection.

## Regions and cost
- [ ] Data residency requirements respected (GDPR); choose regions near users; multi-AZ for SSR/BFF.
- [ ] Cost drivers for frontends: CDN egress, SSR compute, log volume, RUM/session-replay ingestion. Tag resources, set budgets and alerts.
