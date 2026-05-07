# K-BIIP

> Karnataka Business Intelligence and Interoperability Platform

[![Platform](https://img.shields.io/badge/platform-microservices-0f766e)](./docs/architecture/overview.md)
[![Backend](https://img.shields.io/badge/backend-FastAPI-16a34a)](./services)
[![Frontend](https://img.shields.io/badge/frontend-React%2018%20%2B%20Vite-2563eb)](./frontend)
[![Python](https://img.shields.io/badge/python-3.11-1d4ed8)](./pyproject.toml)
[![Docker](https://img.shields.io/badge/runtime-Docker%20Compose-0ea5e9)](./docker-compose.yml)
[![Tests](https://img.shields.io/badge/tests-E2E%20%2B%20Compliance-f59e0b)](./tests)

**Tags:** `#fastapi` `#react` `#typescript` `#kafka` `#postgresql` `#redis` `#entity-resolution` `#audit-ledger` `#event-driven`

K-BIIP is a modular platform for:
- UBID entity resolution
- Activity intelligence and status classification
- Cross-system synchronization and conflict resolution
- End-to-end auditability of pipeline decisions

## Table of Contents
- [Why K-BIIP](#why-k-biip)
- [Architecture at a Glance](#architecture-at-a-glance)
- [Tech Stack](#tech-stack)
- [Repository Map](#repository-map)
- [Quick Start (Local)](#quick-start-local)
- [API Smoke Flow](#api-smoke-flow)
- [Validation and Testing](#validation-and-testing)
- [Documentation](#documentation)
- [Operational Status](#operational-status)

## Why K-BIIP
- Integrates event ingestion, identity resolution, and analytics-ready activity intelligence.
- Supports traceable decisions through dedicated audit services.
- Designed for composability: each core domain capability is a service.

## Architecture at a Glance

```text
[Ingestion/API Gateway] --> [UBID Engine] --> [Sync Engine]
          |                    |                |
          v                    v                v
   [Activity Engine] ----> [Audit Ledger] --> [Analytics Consumers]
```

Explore full architecture here:
- `docs/architecture/overview.md`
- `docs/architecture/execution-plan.md`

## Tech Stack
- Backend: Python 3.11 + FastAPI
- Frontend: React 18 + TypeScript + Vite
- Data: PostgreSQL 15, Redis 7
- Streaming: Redpanda (Kafka API)
- Infra: Docker Compose

## Repository Map
- `services/`: backend microservices
- `frontend/`: web app
- `scripts/`: data generation, smoke checks, demo scripts
- `tests/`: e2e, integration, compliance, load
- `docs/`: architecture, runbooks, API references, ADRs
- `infra/`: infra-level schemas and local runtime assets

## Quick Start (Local)

### 1) Prerequisites
- Docker Desktop running
- Python 3.11 (for local scripts/tests)
- PowerShell (commands below are PowerShell-friendly)

### 2) Start the platform

```powershell
docker compose --env-file .env up -d
docker compose ps
```

### 3) Trigger baseline flows

```powershell
Invoke-WebRequest -Uri "http://localhost:8001/ingest/full" -Method Post
Invoke-WebRequest -Uri "http://localhost:8002/v1/ubid/resolve/full" -Method Post -Body "{}" -ContentType "application/json"
Invoke-WebRequest -Uri "http://localhost:8001/v1/activity/events/ingest" -Method Post -Body "{}" -ContentType "application/json"
Invoke-WebRequest -Uri "http://localhost:8003/v1/activity/query?status=active&pincode=560058&no_inspection_since=548" -Method Get
```

## API Smoke Flow
Key local endpoints:
- Ingestion trigger: `POST http://localhost:8001/ingest/full`
- UBID full resolution: `POST http://localhost:8002/v1/ubid/resolve/full`
- Activity ingest: `POST http://localhost:8001/v1/activity/events/ingest`
- Activity query: `GET http://localhost:8003/v1/activity/query?...`

OpenAPI reference:
- `openapi.json`

## Validation and Testing

### E2E Submission Suite

```powershell
$env:RUN_E2E=1
pytest tests/e2e/test_submission_scenarios.py --collect-only -q
pytest tests/e2e/test_submission_scenarios.py -rs
```

### Compliance Suite

```powershell
pytest tests/compliance/test_submission_compliance.py -rs
```

## Documentation
- Platform API docs: `docs/api/README.md`
- Runbooks: `docs/runbooks/operations.md`, `docs/runbooks/local-development.md`
- ADRs: `docs/decisions/ADR-0001-architecture-baseline.md`, `docs/decisions/ADR-0002-entity-resolution-thresholds.md`
- Progress and release: `docs/runbooks/P0_P11_PROGRESS.md`, `docs/runbooks/RELEASE_CHECKLIST.md`

## Operational Status
- Submission E2E scenarios: PASS (8/8)
- Compliance scenarios: PASS (7/7)
- No skip-based caveats in the submission validation path
