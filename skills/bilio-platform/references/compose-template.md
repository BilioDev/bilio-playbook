# Dockerfile and compose templates

Replace `<app>` with the project's short name (lowercase, hyphens). Adapt ports, paths and commands to the project, and keep the hardening.

## Dockerfile A: Node app (API, or API that serves the built UI)

```dockerfile
# syntax=docker/dockerfile:1
# Use the current Node.js LTS major (check nodejs.org) and keep it equal to .nvmrc.
FROM node:24-alpine AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci

FROM deps AS build
COPY . .
RUN npm run build && npm prune --omit=dev

FROM node:24-alpine
ENV NODE_ENV=production
WORKDIR /app
COPY --from=build --chown=node:node /app/package.json ./
COPY --from=build --chown=node:node /app/node_modules ./node_modules
COPY --from=build --chown=node:node /app/dist ./dist
USER node
EXPOSE 3000
CMD ["node", "dist/server.js"]
```

## Dockerfile B: static site or PWA (Vite, Astro)

```dockerfile
FROM node:24-alpine AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM caddy:2-alpine
COPY deploy/Caddyfile.container /etc/caddy/Caddyfile
COPY --from=build /app/dist /srv
EXPOSE 8080
```

`deploy/Caddyfile.container` (plain HTTP inside the network; the front-door Caddy adds HTTPS and headers):

```
{
	admin off
	auto_https off
	persist_config off
}

:8080 {
	root * /srv
	try_files {path} /index.html
	file_server
}
```

## Production: `deploy/compose.coolify.yaml`

Coolify: build pack **Docker Compose**, branch `main`, compose location `/deploy/compose.coolify.yaml`.

```yaml
services:
  app:
    build:
      context: .
    restart: unless-stopped
    environment:
      NODE_ENV: production
      PORT: "3000"
      APP_URL: "https://<app>.bilio.dev"
      DATABASE_URL: "postgres://<app>:${DB_PASSWORD}@db:5432/<app>"
      SESSION_SECRET: "${SESSION_SECRET}"
      MAIL_MODE: "send"
      BREVO_API_KEY: "${BREVO_API_KEY}"
    depends_on:
      db:
        condition: service_healthy
    read_only: true
    tmpfs:
      - /tmp
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL
    mem_limit: 256m
    pids_limit: 100
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://127.0.0.1:3000/health"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 20s
    networks:
      default: {}
      edge:
        aliases:
          - <app>
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"

  db:
    image: postgres:17-alpine
    restart: unless-stopped
    environment:
      POSTGRES_USER: <app>
      POSTGRES_PASSWORD: "${DB_PASSWORD}"
      POSTGRES_DB: <app>
    volumes:
      - /home/ubuntu/<app>/postgres:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U <app> -d <app>"]
      interval: 10s
      timeout: 5s
      retries: 10
    security_opt:
      - no-new-privileges:true
    mem_limit: 256m
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"

networks:
  edge:
    external: true
    name: edge
```

Notes:
- The database is only on the default network: nothing outside this stack can reach it.
- Every `${NAME}` becomes a field in Coolify's environment variables. Variables not referenced here never reach the container.
- PostgreSQL: pin the major version. From PostgreSQL 18, the image's data path changes to `/var/lib/postgresql`; read the image notes before choosing it.
- No database: remove `db`, `depends_on` and `DATABASE_URL`. Files to keep: mount `/home/ubuntu/<app>/data:/app/data`.
- The health check uses BusyBox `wget`, present in alpine images. Images without a shell need another check.

## Staging: `deploy/compose.staging.yaml`

Same file, with these differences only:

| Setting | Staging value |
|---|---|
| `APP_URL` | `https://staging-<app>.bilio.dev` |
| `MAIL_MODE` | `log` (or an allow-list containing only Bilal's address) |
| `BREVO_API_KEY` | removed unless `MAIL_MODE` sends |
| alias | `<app>-staging` |
| data paths | `/home/ubuntu/<app>-staging/…` |
| `mem_limit` | `128m` per container, unless a performance test needs more |

Two apps must never share an alias on `edge`: Caddy would send traffic to both.

## The health endpoint

`GET /health` returns `200` and `{"status":"ok"}` when the process runs and the database answers `SELECT 1`, otherwise `503`. It is fast (under 100 ms), never cached, needs no login and shows no versions, secrets or internals.

## Proposals for Bilal (DevOps writes them in the `setup` document)

Caddy site files, using the snippets that already exist on the server:

```
<app>.bilio.dev {
	encode zstd gzip
	import baseline_headers
	import access_log
	reverse_proxy <app>:3000
}
```

```
staging-<app>.bilio.dev {
	encode zstd gzip
	import baseline_headers
	reverse_proxy <app>-staging:3000
}
```

Data folders, owned by the user the image runs as (`node` is uid 1000; PostgreSQL creates its own folder):

```bash
sudo mkdir -p /home/ubuntu/<app>/data && sudo chown 1000:1000 /home/ubuntu/<app>/data
```

Backup line, after the first deploy has shown the database container's name:

```bash
if docker ps -q --filter name=^<db-container> | grep -q .; then docker exec <db-container> pg_dump -U <app> <app> | gzip > <app>-db.sql.gz; fi
```
