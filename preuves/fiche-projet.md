# Fiche de synthèse — EventFlow DevOps (L3 DSI · ISET Nabeul)

## 1. Architecture technique
EventFlow est un monorepo composé de 4 services conteneurisés reliés par un réseau Docker bridge privé :
- **`proxy`** (`nginxinc/nginx-unprivileged:1.27-alpine`, port interne `8080`, utilisateur non-root) : unique point d'entrée exposé sur l'hôte (`PROXY_PORT=8088` en dev, `STAGING_PORT=8089` en staging) ; route `/` vers `frontend:3000`, `/api/` et `/health` vers `backend:2525`.
- **`frontend`** (TypeScript, Next.js `16.4.5`, React `19`, port `3000`, non-root) : compilé avec `NEXT_PUBLIC_API_URL=""` pour envoyer des appels relatifs vers le proxy sur une origine unique.
- **`backend`** (Java `17`, Spring Boot `3.5.6`, Flyway, Actuator `/health`, port `2525`, non-root) : démarre après `db` (`depends_on: service_healthy`) et valide `CORS_ALLOWED_ORIGINS`.
- **`db`** (`postgres:17-alpine`, port `5432`) : strictement interne (aucun port publié), données persistées sur volume nommé (`pgdata` / `pgdata_staging`).

## 2. Pipeline CI/CD et versions livrées
- **CI (`.github/workflows/ci.yml`)** : `./scripts/check-project.sh` en premier, tests backend (`13/13` avec service `postgres:17-alpine`), checks frontend (`eslint`, `tsc`, `21/21` Vitest, `next build`), artefacts (`if: always()`), build des 3 images (`needs: test`) et matrice Java `17`/`21` (`fail-fast: false`).
  - **Exécution verte (PR #8)** : https://github.com/mrabetmedaziz7-eng/eventflow/actions/runs/45049386452
  - **Exécution rouge (Draft PR #9)** : https://github.com/mrabetmedaziz7-eng/eventflow/actions/runs/45056419318 (`HealthEndpointTest: Status expected:<200> but was:<500>`, `docker-build` *skipped*).
- **CD (`.github/workflows/release.yml`)** sur tags `v*` : publie les 3 images sur `ghcr.io` avec le même tag via `GITHUB_TOKEN` (`packages: write` limité au job `publish`, sans `latest`), puis exécute le test automatique `deploy-staging`.
- **Version mise en service** : **`v1.0.0`** déployée en staging via `compose.staging.yaml` (aucun `build:`), validée par `./scripts/wait-healthy.sh` (`4/4` services `healthy`, `GET /health` → `{"status":"UP"}`) ; **`v1.2.0`** valide en plus l'étape automatique `deploy-staging`.

## 3. Déroulé du retour arrière (`v1.1.0` → `v1.0.0`)
1. **État initial (`v1.0.0`)** : événement `"Test Persistance Rollback"` créé et publié dans `pgdata_staging` sur `http://localhost:8089`.
2. **Mise en service défectueuse (`v1.1.0`)** : bascule de `.env.deploy` à `IMAGE_TAG=v1.1.0`, `pull` + `up -d`. Le conteneur `backend` échoue sur son `HEALTHCHECK` (`up -d` code `1`), `./scripts/wait-healthy.sh` renvoie `1` (`service backend état=running:unhealthy`), `docker compose ps` montre `backend (unhealthy)` et `docker compose logs backend` affiche :
   `ERROR ... BrokenHealthIndicator : Healthcheck /health en echec simule (v1.1.0) : retour HTTP 500 (database=down)`.
3. **Rollback sans reconstruction (30 s)** : rétablissement de `IMAGE_TAG=v1.0.0` dans `.env.deploy`, `pull` + `up -d` sans `build` ni `down -v`. `./scripts/wait-healthy.sh` sort avec `0` (`4/4` `healthy`) et `/api/events` retrouve l'événement `"Test Persistance Rollback"` intact (`v1.1.0` reste figée sur `ghcr.io` ; l'évolution suivante `v1.2.0` sur `main` valide l'auto-déploiement).
