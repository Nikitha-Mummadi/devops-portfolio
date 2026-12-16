# DevOps Portfolio – Project 1: From manual releases to a pipeline

## 1. Current state (manual)

```mermaid
flowchart LR
  D[Developer] --> Z[ZIP file] --> E[Email] --> O[Ops team]
  O --> C[Manual copy to server] --> R[Manual restart] --> U[Users report bugs]
```

**Problems found**

| # | Problem | Impact |
|---|---------|--------|
| 1 | No version control; code lives on laptops | No history, no rollback, lost work |
| 2 | No automated tests | Bugs reach users |
| 3 | Manual copy and restart | Slow, error-prone, Friday-night outages |
| 4 | Big batches every 2 weeks | Large risky changes, painful merges |
| 5 | No rollback plan | Recovery takes hours |
| 6 | No monitoring | Users are the alerting system |
| 7 | Dev and Ops measured on different goals | Blame between teams |

## 2. Target state (DevOps pipeline)

```mermaid
flowchart LR
  G[GitHub PR + review] --> J[Jenkins CI]
  J --> T[Unit tests]
  T --> B[Build Docker image]
  B --> H[Push to Docker Hub :build-number]
  H --> K[Kubernetes rolling update]
  K --> S[Smoke test]
  S -- fail --> RB[Automatic rollback]
  K --> M[Prometheus + Grafana alerts]
  M -. feedback .-> G
```

| Stage   | Manual today            | DevOps target                          | Tool                  |
|---------|-------------------------|----------------------------------------|-----------------------|
| Plan    | Email threads           | Small stories on a board               | GitHub Issues         |
| Code    | Files on laptops        | Git repo, branches, PRs, 1 reviewer    | GitHub                |
| Build   | Developer builds locally| Automatic build on every push          | Jenkins               |
| Test    | Ad hoc manual testing   | Unit tests run in the pipeline         | Jest / JUnit          |
| Package | ZIP file                | Versioned container image              | Docker + Docker Hub   |
| Deploy  | Copy files by hand      | Rolling update, zero downtime          | Kubernetes            |
| Monitor | Users complain          | Metrics, dashboards, alerts            | Prometheus + Grafana  |

## 3. Success metrics (DORA)

| Metric                 | Today (baseline)  | Target in 3 months |
|------------------------|-------------------|--------------------|
| Deployment frequency   | Every 2 weeks     | Daily              |
| Lead time for changes  | ~10 days          | < 1 day            |
| Change failure rate    | ~33% (1 in 3)     | < 15%              |
| Time to restore        | 2–4 hours         | < 5 minutes (rollback) |

## 4. Rollout plan (what to automate first)

1. **Week 1 – Version control:** move code to GitHub, protect `main`, require PRs.
2. **Week 2 – CI:** Jenkins builds and runs unit tests on every PR.
3. **Week 3 – Package:** build a Docker image tagged with the build number; push to Docker Hub.
4. **Week 4 – Deploy:** deploy to Kubernetes with a rolling update; one-command rollback.
5. **Week 5 – Monitor:** dashboards and alerts; review DORA metrics every sprint.

## 5. Risks and mitigations

- *Team unfamiliar with Git* → pair sessions and a one-page Git cheat sheet.
- *Tests are thin at first* → require a test with every bug fix.
- *Secrets in code* → move to Jenkins credentials / Kubernetes Secrets from day one.

## Portfolio map
This repo grows through the course: scripts/ (Module 4), app/ + Actions (5),
Jenkinsfile (6), Dockerfile + Compose (7), k8s/ + Helm (8), full CI/CD (Capstone).