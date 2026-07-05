# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Stack

Docker Compose SSO stack for homelab use: Nginx Proxy Manager (NPM, external to this repo, must run as a Docker container joined to `proxy`) → Authelia 4 (auth portal) → lldap (LDAP directory) + Redis (sessions). There is no internal router (no Traefik) — NPM is the only reverse proxy, and it reaches each service by its Compose service name over the `proxy` network. No service publishes a port to the host; that's what makes NPM the only path in.

Authelia protects apps two ways, and a given app uses exactly one:
- **forwardAuth** — NPM's proxy host for that app has an `auth_request` nginx snippet that calls Authelia's `/api/authz/auth-request` endpoint and injects `Remote-*` headers before forwarding (e.g. OpenLedger, Grafana, lldap's own UI). Governed by `access_control` rules. **Placement caveat**: nginx's `proxy_set_header` inheritance is all-or-nothing per `location` block — NPM's own `location /` already sets headers, so this snippet may need to live in NPM's Custom Locations tab, not the generic Advanced tab, or the `Remote-*` headers silently never reach the backend. Always verify header arrival, don't assume from a working redirect alone.
- **OIDC** — the app implements its own relying-party flow (redirect, code exchange, signed ID token) against Authelia's OIDC provider (e.g. FaturaCloud) — no `Remote-*` headers, no `auth_request` snippet on that app's proxy host, just a plain NPM proxy host. Governed by `identity_providers.oidc.authorization_policies`, not `access_control`.

No application source code — this repo is purely YAML configuration.

## Networks

Two Docker networks are defined:

- `proxy` — external network, **required**. Every service (Authelia, lldap, and any app) joins it, and NPM must too (`docker network connect proxy <npm-container>`, or add `networks: [proxy]` to NPM's own compose file) — this is the *only* way NPM reaches anything, since nothing publishes a host port. Since `proxy` is declared `external: true`, Compose refuses to start any service referencing it if `docker network create proxy` hasn't been run first — this is a real, sharp failure mode, not a nice-to-have.
- `internal` — defined in `docker-compose.yml`; used only by Authelia, lldap, and Redis.

## Persistent data

Authelia, lldap, and Redis each bind-mount `./data/<service>` (e.g. `./data/authelia`) rather than a named Docker volume — this keeps the SQLite DB, lldap directory data, and Redis dump alongside the repo checkout on the Pi for easy inspection/backup (e.g. `tar czf backup.tgz data/`). `data/` is gitignored — never commit it, it holds session/password material. Stop the stack (`docker compose down`, no `-v` needed since these aren't named volumes) before backing up to get a consistent snapshot.

## Operational commands

```bash
docker compose up -d                    # Start the stack
docker compose logs -f                  # Watch startup (Authelia builds its DB on first run)
docker compose restart authelia         # Required after editing deploy/authelia/configuration.yml
docker compose config --quiet           # Validate compose YAML before deploying to Pi
```

`docker compose config` validates YAML rendering only — it does **not** check that the external `proxy` network actually exists, or that NPM is actually joined to it. Those failure modes only surface on a real `docker compose up` / from NPM's own connection errors.

## Authelia config uses Go templates

`deploy/authelia/configuration.yml` uses Go template syntax resolved at startup:

```yaml
domain: '{{ env "DOMAIN" }}'
base_dn: '{{ env "LLDAP_BASE_DN" | default "dc=homelab,dc=local" }}'
```

Variable values come from `.env`. A mismatch between `DOMAIN` and the session cookie domain causes redirect loops.

This template syntax is only actually rendered because `docker-compose.yml` sets `X_AUTHELIA_CONFIG_FILTERS: template` on the `authelia` service. Without it, Authelia loads the file literally — `{{ env "DOMAIN" }}` and friends pass through as-is — and fails at startup with parse errors like `invalid character "{" in host name` or an illegal-base64 decode error, not an obviously-templating-related message. If that env var is ever removed, every `{{ }}` in this file breaks silently until the next `docker compose up`.

## Required env vars

Copy `.env.example` to `.env` and fill in all values before first run.

- `AUTHELIA_SESSION_SECRET` and `AUTHELIA_STORAGE_ENCRYPTION_KEY` must each be **≥32 characters**. Shorter values cause silent startup failure. Generate with: `openssl rand -hex 32`
- `AUTHELIA_IDENTITY_PROVIDERS_OIDC_HMAC_SECRET` — same ≥32-char requirement; signs/verifies tokens for the OIDC provider. Also requires `deploy/authelia/oidc-signing-key.pem` to exist (gitignored; `openssl genrsa -out deploy/authelia/oidc-signing-key.pem 4096`) — Authelia won't start without both once any OIDC client is configured.
- `AUTHELIA_IDENTITY_VALIDATION_RESET_PASSWORD_JWT_SECRET` — same ≥32-char requirement; required because `authentication_backend.password_reset.disable` is `false`. Authelia refuses to start without it.
- `OIDC_<APPNAME>_CLIENT_SECRET_HASH` — one per OIDC app client (e.g. `OIDC_FATURA_CLOUD_CLIENT_SECRET_HASH`), generated together with the app's own plaintext secret via `docker run --rm authelia/authelia:4 authelia crypto hash generate pbkdf2 --random`.
- `LLDAP_BASE_DN` must match exactly between `.env` and any LDAP queries.
- Any `AUTHELIA_*` or `X_AUTHELIA_*` env var ending in `KEY`, `SECRET`, `PASSWORD`, `TOKEN`, or `CERTIFICATE_CHAIN` is set on the `authelia` service in `docker-compose.yml` and picked up automatically by Authelia's native env-var config loader (its snake_case path becomes the config key, e.g. `AUTHELIA_IDENTITY_PROVIDERS_OIDC_HMAC_SECRET` → `identity_providers.oidc.hmac_secret`). **Never** reference these via `{{ env "..." }}` in `configuration.yml` — Authelia's `env` template function deliberately excludes exactly this naming pattern and always returns an empty string for it, which fails config validation in a confusing way (e.g. an "illegal base64 data" or similar decode error instead of a clear "excluded" message).

## Adding a new app (forwardAuth)

Three changes are needed:

1. **The app's own `docker-compose.yml`** — join `proxy`, no port publishing:
   ```yaml
   networks:
     proxy:
       external: true
   services:
     myapp:
       container_name: myapp   # explicit name avoids collisions on the shared network
       networks:
         - proxy
   ```

2. **`deploy/authelia/configuration.yml`** — add an access control rule (default policy is `deny`):
   ```yaml
   - domain: myapp.{{ env "DOMAIN" }}
     subject: "group:my_lldap_group"
     policy: one_factor
   ```
   Group names use the lldap CN (e.g., `lldap_admins`), not the full DN. Then `docker compose restart authelia`.

3. **NPM proxy host** — Forward Hostname `myapp`, Forward Port whatever it listens on. Add the `auth_request` snippet (see `README.md`/`DEPLOY.md` for the exact nginx config — Authelia's own canonical example, verify the endpoint path against authelia.com for the image tag in use), and verify the `Remote-*` headers actually reach the app (see the placement caveat above) — put it in Custom Locations if the Advanced tab doesn't work.

## Adding a new app (OIDC — app has its own relying-party flow)

Used by apps that authenticate via OIDC instead (e.g. FaturaCloud) — no
`auth_request` snippet, no `access_control` rule; see the `fatura-cloud`
entry under `identity_providers.oidc.clients` in `configuration.yml` as the
template. Full walkthrough in `DEPLOY.md` steps 3b/7. In short: register a
client (unique `client_id`, its own or a shared `authorization_policy`,
`redirect_uris` matching the app's callback path), generate its secret hash
via `authelia crypto hash generate`, restart Authelia, then point the app at
`OIDC_ISSUER_URL=https://auth.<DOMAIN>` (the **public** hostname — not an
internal address, since the ID token's issuer identity must match what the
browser authenticated against) with its client ID/secret. The app joins
`proxy` and gets a plain NPM proxy host (its Compose service name, no
Advanced/Custom Locations config) — NPM just routes, it isn't asked to gate
auth for this app. Since neither Authelia nor the app publishes a host port,
the app's own server-to-server token-exchange call to the public issuer
hostname needs a DNS-level fix to actually reach NPM (FaturaCloud's
`extra_hosts` entry in `docker-compose.oidc.yml` is the reference example).

## Test workflow

Validate locally with `docker compose config --quiet` before deploying to the Pi — remembering this only catches YAML syntax errors, not the external-network-existence or NPM-network-membership failure modes above. Deploy by pushing and running `docker compose pull && docker compose up -d` on the Pi.

## Ports

| Port  | Service            |
|-------|--------------------|
| 9091  | Authelia (not published — reachable only via NPM on `proxy`) |
| 17170 | lldap web UI (not published — reachable only via NPM on `proxy`) |
| 3890  | LDAP (internal)    |
| 6379  | Redis (internal)   |

No service in this stack publishes a port to the host. Each additional app
(forwardAuth or OIDC) should follow the same pattern — join `proxy`, don't
publish — rather than reintroducing host-published ports, which would
bypass whatever auth model that app is supposed to have.
