# snake-pipeline

One application, deployed five different ways.

This repository is a hands-on DevOps / DevSecOps learning project. The application is a simple Snake game with a backend API. It is intentionally small and **does not change** between stages. The real work is everything around it: how the same code gets built, shipped, run, secured and updated.

## The idea

Every deployment method solves a problem left by the previous one:

| Stage | Method | What it teaches | Pain it leaves behind |
|---|---|---|---|
| 1 | systemd on Linux | Users, permissions, virtualenv, nginx, logs | Manual setup, "works on my machine", host-level dependencies |
| 2 | Docker Compose | Images, networks, volumes, healthchecks, secrets | Building and releasing by hand |
| 3 | CI/CD (GitHub Actions) | Automated tests, builds, security scans, versioned images | Deploying to a server is still manual |
| 4 | Ansible | Infrastructure as code, idempotency, rollback | One server, no self-healing, no scaling |
| 5 | Kubernetes | Orchestration, probes, scaling, Ingress, Secrets | Final stage; next are Helm and monitoring |

Each stage has its own folder under `deploy/` with a README that explains the goal, the steps, how to verify it, and why it is **not** the final answer.

## Progress

Tick a box when the stage is finished: its "definition of done" is met, its README is filled in, and the git tag is created.

- [ ] **Stage 1:** systemd (`v1-systemd`)
- [ ] **Stage 2:** Docker Compose (`v2-compose`)
- [ ] **Stage 3:** CI/CD with GitHub Actions (`v3-cicd`)
- [ ] **Stage 4:** Ansible (`v4-ansible`)
- [ ] **Stage 5:** Kubernetes (`v5-kubernetes`)

## The application

A web Snake game with a small API.

- Register and log in (passwords are hashed)
- Submit a score and view the top-10 table
- `GET /health` endpoint for health checks
- Static HTML/JS frontend

Stack: FastAPI, PostgreSQL, plain HTML/JS.

```
backend/     FastAPI application
frontend/    static page with the game
sql/         database schema
tests/       pytest tests
deploy/      one folder per deployment stage
```

> The application code was generated with AI assistance and reviewed by me. The deployment, CI/CD and infrastructure parts are written by me as part of my learning path.

### Run locally (for development only)

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env        # fill in your own values, never commit .env
uvicorn backend.main:app --port 6500
pytest
```

## Stages in detail

### Stage 1: systemd on Linux

Run the app directly on a Debian/Ubuntu machine as a managed service.

- [ ] Dedicated system user with no login shell
- [ ] Application in its own directory, virtualenv, pinned dependencies
- [ ] PostgreSQL installed and configured on the host
- [ ] `systemd` unit file with restart policy and environment file
- [ ] nginx as reverse proxy in front of the app
- [ ] Logs readable through `journalctl`
- [ ] **Done when:** the game opens in a browser, the service survives a reboot and restarts after a crash

### Stage 2: Docker Compose

Package everything into containers and describe the whole stack in one file.

- [ ] Optimized image: layer cache, `.dockerignore`, multi-stage build, non-root user
- [ ] Compose stack: nginx + backend + PostgreSQL
- [ ] Healthchecks and correct startup order
- [ ] Named volume for database data
- [ ] Secrets kept out of git and out of the image
- [ ] Only nginx is exposed; the database is not reachable from the host
- [ ] Resource limits and hardening (read-only filesystem, dropped capabilities)
- [ ] PostgreSQL backup and restore tested
- [ ] **Done when:** `docker compose up -d` brings up a working game from a clean machine, and data survives recreating the containers

### Stage 3: CI/CD with GitHub Actions

Make every change tested, built and scanned automatically.

- [ ] Workflow runs tests and linting on every push and pull request
- [ ] Image is built and pushed to GHCR with versioned tags
- [ ] Security scan of the image and dependencies (e.g. Trivy)
- [ ] Secret scanning
- [ ] Workflow permissions limited with `permissions:`; third-party actions pinned to a commit SHA
- [ ] **Done when:** a push to `main` produces a tested, scanned, tagged image without manual steps

### Stage 4: Ansible

Deploy to a real server repeatably, with no hand-typed commands.

- [ ] Inventory and playbook for a fresh Debian server
- [ ] Server hardening: non-root deploy user, SSH key only, firewall
- [ ] Idempotent roles (running twice changes nothing)
- [ ] Secrets handled with Ansible Vault
- [ ] Deploy a specific image version and roll back to the previous one
- [ ] **Done when:** a brand-new server becomes a working deployment with a single command

### Stage 5: Kubernetes

Run the stack on a cluster (k3s or kind).

- [ ] Deployment, Service and Ingress for the backend and frontend
- [ ] PostgreSQL with a PersistentVolumeClaim
- [ ] Secrets and ConfigMaps instead of environment files
- [ ] Liveness and readiness probes
- [ ] Resource requests and limits; non-root security context
- [ ] **Done when:** killing a pod does not break the game, and the app can run with more than one replica

## Security rules for every stage

- No secrets in git, ever. `.env` is ignored and the history is checked.
- Every service runs as an unprivileged user.
- Only the reverse proxy is exposed; the database is never public.
- Dependency and image versions are pinned.
- Each stage's README lists its own security decisions.

## Status

Work in progress. Milestones are marked with git tags; see the Releases / Tags page.

## License

MIT








































































