# homelab-auth

> **Superseded — this repo is archived.** Since 2026-07-05 the homelab SSO stack
> runs **Authentik** (database in the shared Postgres) and lives in
> [MaMissaoui/homelab](https://github.com/MaMissaoui/homelab) under
> [`apps/homelab-auth`](https://github.com/MaMissaoui/homelab/tree/main/apps/homelab-auth),
> deployed by that repo's Ansible. The Authelia + lldap setup below is kept for
> history only and no longer matches what runs.

Shared SSO stack for the homelab. One login across all your self-hosted apps.

## What's included

| Service | Purpose |
|---|---|
| **Authelia** | Authentication and authorisation portal. Handles the login page, session cookies, forwardAuth verification (called by NPM via `auth_request`), and an OIDC provider (for apps with their own OIDC client, e.g. FaturaCloud). |
| **lldap** | Lightweight LDAP directory. Stores users and groups. Authelia queries it to authenticate logins. |
| **Redis** | Authelia session store. |

Nginx Proxy Manager (NPM) is the only reverse proxy in this topology — there
is no Traefik or other internal router. NPM must run as a Docker container
joined to the shared `proxy` network (see Quick start) and reaches every
service by its Compose name (`authelia`, `lldap`, …) — none of these
containers publish a port to the host, so nothing is reachable except
through NPM.

## How it fits with Nginx Proxy Manager

```
Internet
   │ HTTPS (NPM terminates SSL)
   ▼
Nginx Proxy Manager (joined to the `proxy` Docker network)
   ├─ auth.yourdomain.com   → authelia:9091
   ├─ lldap.yourdomain.com  → lldap:17170  (NPM's proxy host has an
   │                                        auth_request snippet gating it
   │                                        to the lldap_admins group)
   ├─ openledger.yourdomain.com → openledger:<port>  (forwardAuth app; NPM's
   │                                proxy host has an auth_request snippet)
          │  auth_request succeeds →
          │  Remote-User / Remote-Email / Remote-Groups headers injected
          ▼
       App container (trusts those headers, no JWT needed)
   │
   └─ fatura.yourdomain.com → fatura-cloud:8080  (OIDC app; plain proxy host,
                                NO auth_request — FaturaCloud's own backend
                                talks to Authelia's OIDC endpoints directly)
```

NPM needs **one upstream per subdomain**, each pointing at that container's
Compose service name over the `proxy` network — not an IP, not a published
host port. This is what actually closes off direct access: since nothing
publishes a port, the only path to any of these services is through NPM.

Two distinct protection models coexist here:
- **forwardAuth** (lldap's UI, OpenLedger, Grafana, …) — NPM's proxy host for
  that subdomain has an `auth_request` snippet that calls Authelia before
  forwarding, and injects `Remote-*` headers on success. Governed by
  `access_control` rules in `configuration.yml`. **Placement matters**: see
  the caveat under "Adding an app" — the directives may need to go in NPM's
  Custom Locations, not the generic Advanced tab, or the headers silently
  never reach the backend.
- **OIDC** (FaturaCloud, …) — a plain NPM proxy host, no `auth_request` at
  all. The app itself redirects to Authelia's OIDC endpoints and completes
  the exchange server-side. Governed by
  `identity_providers.oidc.authorization_policies` instead of `access_control`.

## Quick start

```bash
# 1. Create the shared Docker network (required — every service below
#    declares it external, so Compose refuses to start without it existing)
docker network create proxy

# 2. Join NPM to that network. If NPM is Compose-managed, add
#    `networks: [proxy]` to its own docker-compose.yml and recreate it;
#    if it's already running, `docker network connect proxy <npm-container>`.
#    Without this, NPM can't resolve `authelia`/`lldap`/etc. by name at all.

# 3. Configure
cp .env.example .env
$EDITOR .env          # set DOMAIN, LLDAP_ADMIN_PASSWORD, secrets

# 4. Generate the OIDC signing key (required — Authelia won't start without it)
openssl genrsa -out deploy/authelia/oidc-signing-key.pem 4096

# 5. Edit Authelia rules for your apps: access_control for forwardAuth apps,
#    identity_providers.oidc.clients for OIDC apps (a fatura-cloud template is included)
$EDITOR deploy/authelia/configuration.yml

# 6. Start
docker compose up -d

# 7. Create users in lldap
#    Open http://lldap.yourdomain.com (via NPM) → log in as admin / $LLDAP_ADMIN_PASSWORD
```

See [DEPLOY.md](DEPLOY.md) for the full step-by-step including NPM configuration,
or the combined [DEPLOY-FULL-STACK.md](DEPLOY-FULL-STACK.md) for deploying this
stack and then FaturaCloud end-to-end.

## Adding an app (forwardAuth)

**Step 1** — join the `proxy` network in the app's `docker-compose.yml` (no
`ports:` needed — NPM reaches it by service name):

```yaml
networks:
  proxy:
    external: true

services:
  myapp:
    image: myapp:latest
    container_name: myapp   # explicit name avoids collisions with other
                             # projects' same-named services on `proxy`
    networks:
      - proxy
```

**Step 2** — add an access control rule in `deploy/authelia/configuration.yml`:

```yaml
- domain: 'myapp.{{ env "DOMAIN" }}'
  policy: one_factor
```

Then `docker compose restart authelia` in this repo.

**Step 3** — in NPM, create a proxy host `myapp.yourdomain.com` →
Forward Hostname `myapp`, Forward Port `<container port>`. Add the
`auth_request` snippet below.

**Important placement caveat before you paste this in**: nginx's
`proxy_set_header` inheritance is all-or-nothing per `location` block — if
NPM's generated `location /` block already sets its own headers (it does,
by default: `Host`, `X-Forwarded-*`), directives pasted into the generic
**Advanced** tab (which typically injects at the `server` level) may not
reach the backend at all, silently. **Verify** the app actually receives
`Remote-User`/`Remote-Groups` (e.g. log the request headers on the app side,
or check with `curl` against the app directly and compare). If they don't
arrive, move the `auth_request`/`auth_request_set`/`proxy_set_header` block
into NPM's **Custom Locations** tab instead, attached to the actual proxied
location, so it shares scope with NPM's own header directives rather than
sitting alongside them at a different level.

```nginx
set $upstream_authelia http://authelia:9091/api/authz/auth-request;

location /internal/authelia/authz {
    internal;
    proxy_pass $upstream_authelia;
    proxy_set_header X-Original-Method $request_method;
    proxy_set_header X-Original-URL $scheme://$host$request_uri;
    proxy_set_header X-Forwarded-For $remote_addr;
    proxy_set_header Content-Length "";
    proxy_set_header Connection "";
    proxy_pass_request_body off;
    proxy_http_version 1.1;
}

auth_request /internal/authelia/authz;

auth_request_set $user $upstream_http_remote_user;
auth_request_set $groups $upstream_http_remote_groups;
auth_request_set $name $upstream_http_remote_name;
auth_request_set $email $upstream_http_remote_email;

proxy_set_header Remote-User $user;
proxy_set_header Remote-Groups $groups;
proxy_set_header Remote-Email $email;
proxy_set_header Remote-Name $name;

auth_request_set $redirection_url $upstream_http_location;
error_page 401 =302 $redirection_url;
```

This is Authelia's own canonical nginx integration snippet (see
[authelia.com/integration/proxies/nginx](https://www.authelia.com/integration/proxies/nginx/)
for the current version-matched reference) — verify the `/api/authz/auth-request`
path against that page for the Authelia image tag you're running before
copying it in.

That's it — no Traefik, no extra Docker labels. The `auth_request` snippet
above (and confirming where it actually needs to live) is the one piece
that has to be done by hand in NPM per protected app.

## Adding an app that uses OIDC instead of forwardAuth

Some apps (e.g. [FaturaCloud](https://github.com/MaMissaoui/fatura-cloud))
implement their own OIDC relying-party flow rather than being gated by an
`auth_request` snippet — useful when the app also needs to run somewhere
other than behind this NPM instance (a bare VM, a different reverse proxy),
or when you want cryptographic verification of the signed ID token instead
of trusting network isolation as the sole safeguard. `access_control` rules
don't apply to these apps at all — who can log in is governed by
`identity_providers.oidc.authorization_policies` instead.

**Step 1** — register the app as a client in
`deploy/authelia/configuration.yml`, under `identity_providers.oidc.clients`.
The `fatura-cloud` entry there is a template; copy its shape for a new app —
new `client_id`, its own `authorization_policy` (reuse an existing one if the
same group should gate multiple apps, or copy `fatura_cloud_policy` and
rename), and a `redirect_uris` entry matching that app's own OIDC callback
path.

**Step 2** — generate a client secret and its hash:
```bash
docker run --rm authelia/authelia:4 authelia crypto hash generate pbkdf2 --random
```
Put the printed **hash** in this repo's `.env` (a new
`OIDC_<APPNAME>_CLIENT_SECRET_HASH` variable, referenced from
`configuration.yml`), and the printed **plaintext** secret in the app's own
`OIDC_CLIENT_SECRET` environment variable.

**Step 3** — apply:
```bash
docker compose restart authelia
```

**Step 4** — configure the app itself (its own `OIDC_ISSUER_URL` — the
**public** `https://auth.yourdomain.com`, not an internal address, so the
issuer identity the app validates matches what the browser authenticated
against — plus `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET`, `OIDC_REDIRECT_URL`)
and give it a plain NPM proxy host (Forward Hostname = its own Compose
service name, joined to `proxy`), no `auth_request` snippet needed — auth
happens in the app itself, not at the proxy.

Since `OIDC_ISSUER_URL` stays the public hostname even though the app is on
the same `proxy` network as Authelia, its server-side token-exchange call
still goes out to `auth.yourdomain.com` rather than using the internal
network directly — and since Authelia has no published host port either,
that hostname has to resolve to NPM specifically (not Authelia, not the
public IP) for the call to succeed at all. FaturaCloud handles this with an
`extra_hosts` entry pointing `auth.<DOMAIN>` at NPM's LAN IP — see its
`docs/oidc-sso.md` for the exact mechanism and why a straightforward
internal-network shortcut isn't used instead (it would break ID token
issuer validation).
