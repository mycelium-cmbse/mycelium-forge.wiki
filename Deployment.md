# Deployment

How to run Forge on a plain Linux VPS behind a reverse proxy. For seeing it running locally instead, see [[Quick Start]]; for how the image itself gets built and published, see [[Build and Release|Build-And-Release]].

**Current state:** the app's own startup path still doesn't touch PostgreSQL, Garage or Keycloak - only the standalone `migrate` command does. But a real PostgreSQL instance and the one-shot migrator are now part of this deployment (see [[Database]] for the schema, migrations and the roles involved), so this page describes **postgres + migrator + the app container**. Garage/Keycloak will join once the app consumes them; this page should be updated alongside that.

## Prerequisites on the server

- A Linux VPS with Docker Engine and the Compose plugin installed (`docker compose version` should work).
- **nginx** installed on the host for the reverse proxy (`sudo apt install nginx`), plus Certbot for TLS, see [Reverse proxy](#reverse-proxy-for-tls) below.
- A DNS record pointing at the server's IP.
- Ports **80 and 443** reachable from the internet. Port 8080 (the app's own port) should **not** be exposed publicly, see [Reverse proxy](#reverse-proxy-for-tls) below.
- If `ghcr.io/mycelium-cmbse/mycelium-forge` is a **private** package: a GitHub PAT with `read:packages`, and `docker login ghcr.io -u <username> --password-stdin` on the server before pulling. Check the package's visibility under the org's Packages settings on GitHub if unsure.

## The deployment files

Two files, both at the repo root, are all a server needs (they don't require cloning the wholerepo, just copy these two over):

- **`docker-compose.prod.yml`** — `postgres`, a one-shot `migrator`, and `app`, pulling the published image from GHCR. `app`'s port is bound to `127.0.0.1` only, since a reverse proxy on the same host is expected to terminate TLS and forward to it. See [[Database]] for what the migrator does and which Postgres roles get created.
- **`.env.prod.example`** — template for `IMAGE`, `TAG` (the release to deploy), `APP_PORT`, and the two Postgres role passwords (`POSTGRES_PASSWORD`, `FORGE_RUNTIME_PASSWORD`).

## Reverse proxy for TLS

The container serves plain HTTP on 8080 only (see the `Dockerfile`, `ASPNETCORE_URLS=http://+:8080`). Something needs to terminate TLS in front of it, nginx, installed directly on the host, works well for this.

Example `/etc/nginx/sites-available/forge.example.com`, enabled via a symlink into `sites-enabled`:

```nginx
server {
    listen 80;
    server_name forge.example.com;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # Forge's UI is Blazor Server, so the browser holds a SignalR circuit open over a
        # WebSocket - without these, nginx never upgrades the connection and the client falls
        # back to long-polling (slower, and noisy "WebSocket failed to connect" console warnings).
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

Then get a certificate with [Certbot](https://certbot.eff.org/) and let it rewrite the config for HTTPS:

```bash
sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx -d forge.example.com
```

Certbot adds the `listen 443 ssl` block, points it at the certificate, redirects port 80 to 443, and sets up automatic renewal (`certbot renew` via a systemd timer/cron it installs itself). Re-run `certbot --nginx -d forge.example.com` if you ever need to add another hostname.

The `proxy_set_header X-Forwarded-Proto $scheme` line matters: the app trusts it (via
`UseForwardedHeaders()` in `Program.cs`) to know a request already arrived over HTTPS, so it doesn't
redirect it right back through the proxy. Without that header, every request loops
(`ERR_TOO_MANY_REDIRECTS`) — see [Troubleshooting](#troubleshooting) below.

## Deploying

```bash
# On the server
cp .env.prod.example .env.prod
# edit .env.prod: set TAG to the release you want (e.g. TAG=v0.3.0), and generate real values for
# POSTGRES_PASSWORD and FORGE_RUNTIME_PASSWORD, e.g. `openssl rand -base64 32` for each
vi .env.prod

docker compose -f docker-compose.prod.yml --env-file .env.prod pull
docker compose -f docker-compose.prod.yml --env-file .env.prod up -d
```

The `migrator` service applies the schema before `app` starts (`app` waits for it to complete successfully); see [[Database]] for what it does.

Check it's up:

```bash
docker compose -f docker-compose.prod.yml --env-file .env.prod ps
curl http://127.0.0.1:8080/healthz
```

Once nginx (or your proxy of choice) is pointed at `127.0.0.1:8080` and DNS has propagated, the app is reachable at `https://<your-domain>`.

**Never commit `.env.prod`** — the repo's `.gitignore` excludes `.env.*`, with an explicit exception for `.env.*.example` files, specifically so this doesn't happen by accident.

## Updating to a new release

1. Cut a new GitHub release — see [[Build and Release|Build-And-Release]]; that publishes the new    image tag to GHCR.
2. On the server, edit `.env.prod` and change `TAG` to the new release tag.
3. ```bash
   docker compose -f docker-compose.prod.yml --env-file .env.prod pull
   docker compose -f docker-compose.prod.yml --env-file .env.prod up -d
   ```

This briefly restarts the single container — there's no rolling/zero-downtime deploy yet (see [What's here, and what isn't yet](#whats-here-and-what-isnt-yet)).

### Rolling back

Same steps, just set `TAG` back to the previous release's tag.

## Health checks

The app exposes two endpoints (`SSS-FB-OBS-H4D`):

- `/healthz` — liveness
- `/ready` — readiness

Point your proxy's or monitoring's health check at `http://127.0.0.1:8080/healthz` on the host.

## Firewall

Only 22 (SSH), 80 and 443 need to be reachable from the internet. Since `docker-compose.prod.yml` binds the app's port to `127.0.0.1` rather than `0.0.0.0`, port 8080 isn't exposed outside the host even without an explicit firewall rule — but it's still worth confirming
with `ufw status` (or your provider's firewall) that nothing else opened it.

## Troubleshooting

- **Redirect loop / `ERR_TOO_MANY_REDIRECTS`** — the proxy isn't sending `X-Forwarded-Proto`; check the `nginx` config under [Reverse proxy](#reverse-proxy-for-tls) above.
- **`docker compose pull` fails with 401/403** — the GHCR package is private and the server isn't logged in; see [Prerequisites](#prerequisites-on-the-server).
- **Container exits immediately** — `docker compose -f docker-compose.prod.yml --env-file .env.prod logs app`.
- **502 from nginx** — the app container isn't up yet, or isn't listening on 8080; check `docker compose ps` and the app logs.
- **Certificate not issuing** — DNS hasn't propagated yet, or port 80 isn't reachable (Certbot's HTTP-01 challenge needs it, even though the final traffic is on 443). `sudo certbot certificates` shows current cert status; `sudo certbot renew --dry-run` tests renewal without hitting rate limits.
- **Dropdowns/dialogs/live updates feel sluggish, or the browser console shows "WebSocket failed to connect"** — nginx isn't forwarding the `Upgrade`/`Connection` headers, so the SignalR circuit falls back to long-polling instead of a WebSocket. Add the three `proxy_http_version`/`proxy_set_header Upgrade`/`proxy_set_header Connection` lines under [Reverse proxy](#reverse-proxy-for-tls) above, then `sudo nginx -t && sudo systemctl reload nginx`.