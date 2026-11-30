# EventFlow — Chaîne DevOps (ISET Nabeul · L3 DSI)

Plateforme universitaire de gestion et de réservation d'événements étudiants, structurée en monorepo autour d'une chaîne DevOps complète : Git maîtrisé, contrôles Bash, conteneurs non-root multi-stage, orchestration Compose dev & staging, CI/CD GitHub Actions (`ghcr.io`) et retour arrière vérifié.

---

## Architecture

```text
               +------------------------------+
               |   Navigateur (Utilisateur)   |
               +--------------+---------------+
                              |  HTTP (PROXY_PORT / STAGING_PORT)
                              v
               +------------------------------+
               |  proxy (Nginx 1.27 · :8080)  |
               +------+----------------+------+
                      | /              | /api/ et /health
                      v                v
    +--------------------+        +-------------------------+
    | frontend (:3000)   |        | backend (:2525)         |
    | TypeScript         |        | Java 17                 |
    | Next.js 16 / React |        | Spring Boot 3.5         |
    +--------------------+        +------------+------------+
                                               |
                                               | JDBC :5432 (service "db")
                                               v
                                  +-------------------------+
                                  | db (:5432, non exposé)  |
                                  | PostgreSQL 17           |
                                  +------------+------------+
                                               |
                                               v
                                  +-------------------------+
                                  | Volume nommé (pgdata)   |
                                  +-------------------------+
```

| Service | Technologie | Port interne | Exposition hôte |
|---|---|---|---|
| `proxy` | Nginx `1.27` (`nginx-unprivileged`) | `8080` | Seul point d'entrée (`${PROXY_PORT}` ou `${STAGING_PORT}`) |
| `frontend` | Next.js `16.4.5`, React `19`, TypeScript | `3000` | Interne uniquement (`NEXT_PUBLIC_API_URL=""`) |
| `backend` | Spring Boot `3.5.6`, Java `17`, Flyway | `2525` | Interne uniquement (`/health` Actuator) |
| `db` | PostgreSQL `17-alpine` | `5432` | Interne uniquement (volume `pgdata` / `pgdata_staging`) |

---

## Démarrage rapide (environnement Compose local)

### Prérequis
- Docker Engine + Docker Compose v2+
- Git `>= 2.40` et Bash

### Lancer en une commande (après configuration initiale)

1. Préparer les variables locales (aucun secret n'est suivi par Git) :
   ```bash
   cp .env.example .env
   ```
   Adapter `.env` (générer par exemple `JWT_SECRET` avec `openssl rand -base64 48`, mots de passe locaux, et `PROXY_PORT=8088` si `8080` est déjà occupé sur la machine).

2. Construire et démarrer les 4 services :
   ```bash
   docker compose up -d --build
   ```

3. Vérifier l'état et accéder à l'application :
   ```bash
   docker compose ps
   curl -fsS http://localhost:8088/health
   ```
   *(Remplacer `8088` par la valeur configurée dans `PROXY_PORT`.)*

4. Arrêter proprement **sans effacer la base** :
   ```bash
   docker compose down
   ```

---

## Mise en service Staging (images `ghcr.io`, sans reconstruction)

Le fichier [compose.staging.yaml](compose.staging.yaml) déploie exclusivement les images immuables publiées sur GitHub Container Registry (`ghcr.io/mrabetmedaziz7-eng/eventflow-<service>:${IMAGE_TAG}`), sans aucun `build:`.

```bash
cp .env.staging.example .env.staging   # renseigner les secrets locaux (gitignored)
printf 'IMAGE_TAG=v1.0.0\n' > .env.deploy
docker compose --env-file .env --env-file .env.deploy -f compose.staging.yaml pull
docker compose --env-file .env --env-file .env.deploy -f compose.staging.yaml up -d
./scripts/wait-healthy.sh
```

- [wait-healthy.sh](scripts/wait-healthy.sh) attend l'état `running:healthy` des 4 conteneurs puis vérifie `/health` et `/` sur `STAGING_PORT` (`exit 0` en succès, message `[ERREUR]` sur `stderr` et `exit 1` après délai).
- Arrêt propre sans perte de données : `docker compose --env-file .env --env-file .env.deploy -f compose.staging.yaml down`.

---

## Contrôles et sécurité

- **Script de contrôle** ([check-project.sh](scripts/check-project.sh)) :
  ```bash
  ./scripts/check-project.sh
  ```
  Vérifie la présence des 23 fichiers requis, l'absence de tout fichier `.env` suivi par Git et la propreté du dépôt (`git status --porcelain`).
- **Durcissement des conteneurs** : builds multi-stage ([backend](backend/Dockerfile), [frontend](frontend/Dockerfile), [proxy](proxy/Dockerfile)), utilisateurs non-root, tags explicites (jamais `latest`), `HEALTHCHECK` sur chaque service et base `db` isolée sans port publié.

---

## Pipeline CI/CD et preuves d'exécution

- **CI ([ci.yml](.github/workflows/ci.yml))** sur `pull_request` et `push` vers `main` :
  - Job `test` : `./scripts/check-project.sh`, service `postgres:17-alpine`, `./mvnw -B verify` (`13/13` tests), ESLint + `tsc --noEmit` + Vitest (`21/21` tests) + `next build`, publication des artefacts `test-reports` (`if: always()`, rétention 7 jours).
  - Job `docker-build` (`needs: test`) : validation `docker compose --env-file .env.example config -q` et build des 3 images sans push.
  - Job `test-matrix` : tests backend sur **Java `17` et `21`** (`strategy.fail-fast: false`).
- **CD ([release.yml](.github/workflows/release.yml))** sur tags `v*` :
  - `verify` → `publish` (`permissions: packages: write` limité à ce job, `GITHUB_TOKEN`, même tag sur les 3 images, garde anti-`latest`) → `deploy-staging` (`needs: publish`, déploiement de contrôle en runner éphémère avec `./scripts/wait-healthy.sh`).

### Liens clés (soutenance)
- **CI verte (PR #8 — `feat/ci` → `main`)** : https://github.com/mrabetmedaziz7-eng/eventflow/pull/8 · Run `45049386452` : https://github.com/mrabetmedaziz7-eng/eventflow/actions/runs/45049386452
- **CI rouge de démonstration (Draft PR #9 — `demo/healthcheck-rouge` → `main`, *NE PAS FUSIONNER*)** : https://github.com/mrabetmedaziz7-eng/eventflow/pull/9 · Run `45056419318` : https://github.com/mrabetmedaziz7-eng/eventflow/actions/runs/45056419318 (`Status expected:<200> but was:<500>`)
- **Versions publiées (`ghcr.io`)** : `v1.0.0` (saine), `v1.1.0` (défectueuse conservée pour démonstration du rollback), `v1.2.0` (avec `deploy-staging` automatique).

---

## Documentation et preuves

- [Fiche de synthèse d'une page](preuves/fiche-projet.md) : architecture, version déployée et déroulé du retour arrière.
- [Compte rendu d'incident `v1.1.0`](preuves/incident-v1.1.0.md) : synthèse en 5 lignes du rollback `v1.1.0` → `v1.0.0`.
- [Journal des commandes et preuves](preuves/journal-commandes.md) : trace détaillée des vérifications de l'étape 0 à l'étape 8.
