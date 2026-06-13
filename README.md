# homelab-auth

Shared SSO stack for the homelab. One login across all your self-hosted apps.

## What's included

| Service | Purpose |
|---|---|
| **Traefik v3** | Internal reverse proxy. Routes `*.yourdomain.com` traffic arriving from NPM to the right container. Applies the Authelia middleware before forwarding. |
| **Authelia** | Authentication and authorisation portal. Handles the login page, session cookies, and access control rules per app/domain. |
| **lldap** | Lightweight LDAP directory. Stores users and groups. Authelia queries it to authenticate logins. |
| **Redis** | Authelia session store. |

## How it fits with Nginx Proxy Manager

```
Internet
   │ HTTPS (NPM terminates SSL)
   ▼
Nginx Proxy Manager  ──────────────────────────────────┐
   │ HTTP, Host: app.yourdomain.com                    │ (all subdomains → port 8888)
   ▼                                                   │
Traefik :8888 ◄────────────────────────────────────────┘
   │ routes by Host header
   ├─ auth.yourdomain.com   → Authelia :9091
   ├─ lldap.yourdomain.com  → lldap :17170  (lldap_admins only)
   └─ app.yourdomain.com    → your app container
          │  after Authelia approves:
          │  Remote-User / Remote-Email / Remote-Groups headers injected
          ▼
       App container (trusts those headers, no JWT needed)
```

NPM only needs to know **one upstream per subdomain**: `<Pi IP>:8888`. Traefik does all routing and auth from there.

## Quick start

```bash
# 1. Create the shared Docker network (once, ever)
docker network create proxy

# 2. Configure
cp .env.example .env
$EDITOR .env          # set DOMAIN, LLDAP_ADMIN_PASSWORD, secrets

# 3. Edit Authelia access control rules for your apps
$EDITOR deploy/authelia/configuration.yml

# 4. Start
docker compose up -d

# 5. Create users in lldap
#    Open http://lldap.yourdomain.com (via NPM) → log in as admin / $LLDAP_ADMIN_PASSWORD
```

See [DEPLOY.md](DEPLOY.md) for the full step-by-step including NPM configuration.

## Adding an app

**Step 1** — join the `proxy` network in the app's `docker-compose.yml`:

```yaml
networks:
  proxy:
    external: true

services:
  myapp:
    image: myapp:latest
    networks:
      - proxy
    labels:
      - traefik.enable=true
      - traefik.docker.network=proxy
      - "traefik.http.routers.myapp.rule=Host(`myapp.yourdomain.com`)"
      - traefik.http.routers.myapp.entrypoints=web
      - traefik.http.routers.myapp.middlewares=authelia@docker
      - traefik.http.services.myapp.loadbalancer.server.port=3000
```

**Step 2** — add an access control rule in `deploy/authelia/configuration.yml`:

```yaml
- domain: 'myapp.{{ env "DOMAIN" }}'
  policy: one_factor
```

**Step 3** — apply:

```bash
docker compose restart authelia
```

**Step 4** — in NPM: create a proxy host `myapp.yourdomain.com` → `<Pi IP>:8888`.

That's it. No custom nginx snippets in NPM.
