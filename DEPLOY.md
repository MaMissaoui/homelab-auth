# Deployment guide

This stack has no internal router (Traefik or otherwise) — Nginx Proxy
Manager (NPM) is the only reverse proxy. NPM must run as a Docker container
joined to the shared `proxy` network and reaches every service by its
Compose name (`authelia`, `lldap`, …). Nothing here publishes a port to the
host — that's deliberate: it's what makes NPM the only path in.

## Prerequisites

- Raspberry Pi (or any Linux host) with Docker + Docker Compose v2 installed
- Nginx Proxy Manager running **as a Docker container on this host** (ports 80/443 forwarded through your router to it) — this guide assumes NPM can join the same Docker network as these containers. If NPM runs elsewhere (a different host, a VM, natively), you'll need to publish ports instead and adjust every "Forward Hostname" below to `<that host's IP>:<port>`; that variant isn't covered here.
- A domain with DNS wildcard record pointing to your Pi's public IP:
  `*.yourdomain.com → <your public IP>`
  Or individual A records per subdomain if you prefer.

---

## 1. Clone and configure

```bash
git clone <this-repo> homelab-auth
cd homelab-auth
cp .env.example .env
```

Edit `.env`:

| Variable | Description |
|---|---|
| `DOMAIN` | Your domain, e.g. `example.com`. Authelia portal will be at `auth.example.com`. |
| `LLDAP_BASE_DN` | LDAP base DN. Default `dc=homelab,dc=local` is fine unless you prefer your domain parts. |
| `LLDAP_ADMIN_PASSWORD` | Password for the lldap `admin` user (web UI login + LDAP bind). |
| `LLDAP_JWT_SECRET` | Random string. lldap-internal only. |
| `AUTHELIA_SESSION_SECRET` | Random ≥32 chars. `openssl rand -hex 32` |
| `AUTHELIA_STORAGE_ENCRYPTION_KEY` | Random ≥32 chars. `openssl rand -hex 32` |
| `AUTHELIA_IDENTITY_PROVIDERS_OIDC_HMAC_SECRET` | Random ≥32 chars. `openssl rand -hex 32`. Signs/verifies tokens for the OIDC provider (used by apps like FaturaCloud that authenticate via OIDC instead of forwardAuth) — see step 3b. |
| `AUTHELIA_IDENTITY_VALIDATION_RESET_PASSWORD_JWT_SECRET` | Random ≥32 chars. `openssl rand -hex 32`. Required because password reset isn't disabled; signs the reset-password identity-verification JWT. |
| `OIDC_FATURA_CLOUD_CLIENT_SECRET_HASH` | Hashed client secret for the `fatura-cloud` OIDC client — generated in step 3b, not typed by hand. |

---

## 2. Create the shared Docker network and join NPM to it

This is **required**, not optional — `proxy` is declared `external: true` in
`docker-compose.yml`, so Compose refuses to start any service listing it if
it doesn't exist yet.

```bash
docker network create proxy
```

Then join NPM's own container to it:
- If NPM is managed by its own `docker-compose.yml`, add `networks: [proxy]` to its service definition and recreate it (`docker compose up -d`).
- If NPM is already running some other way, connect it live: `docker network connect proxy <npm-container-name>`.

Without this step, NPM cannot resolve `authelia`, `lldap`, or any app's
Compose name — every proxy host you create in step 5 will fail to connect.

---

## 3a. Configure Authelia access control (forwardAuth apps)

This section governs apps protected by an `auth_request` snippet in their
NPM proxy host (e.g. OpenLedger, Grafana, lldap's own UI) — NPM calls
Authelia to verify the session and injects `Remote-*` headers before
forwarding. It does **not** apply to apps that authenticate via OIDC instead
(step 3b) — those are gated by `identity_providers.oidc.authorization_policies`,
not by rules here.

Open `deploy/authelia/configuration.yml` and add a rule for every subdomain you want to protect.
The file uses Go templates — `{{ env "DOMAIN" }}` is replaced with your `DOMAIN` env var at startup.

```yaml
access_control:
  default_policy: deny
  rules:
    - domain: 'auth.{{ env "DOMAIN" }}'
      policy: bypass                    # Authelia portal itself

    - domain: 'lldap.{{ env "DOMAIN" }}'
      subject: "group:lldap_admins"
      policy: one_factor               # Only lldap admins

    # Add your apps:
    - domain: 'openledger.{{ env "DOMAIN" }}'
      policy: one_factor

    - domain: 'grafana.{{ env "DOMAIN" }}'
      policy: one_factor
```

After editing access control, restart Authelia to pick up the change:

```bash
docker compose restart authelia
```

Adding the rule here is only half the job — you also need the `auth_request`
nginx snippet on that app's NPM proxy host (step 5 covers this, plus an
important placement caveat).

---

## 3b. Configure OIDC clients (apps that don't use forwardAuth)

Apps like FaturaCloud implement their own OIDC relying-party flow (redirect,
code exchange, signed ID token) rather than being gated by an `auth_request`
snippet — useful when the app must also run somewhere other than behind
this NPM instance, or to get cryptographic verification instead of relying
on network isolation as the sole trust boundary.
`deploy/authelia/configuration.yml` already has a `identity_providers.oidc`
block with a `fatura-cloud` client as a working template — this step just
needs to generate its secret and signing key before first start.

**Generate the RSA signing key** (required — Authelia won't start without
it once `identity_providers.oidc` is configured, and Docker will silently
create an empty *directory* at this path instead of erroring if the bind
mount target doesn't exist yet, which is a confusing failure to debug):

```bash
openssl genrsa -out deploy/authelia/oidc-signing-key.pem 4096
```

**Generate the FaturaCloud client secret and its hash:**

```bash
docker run --rm authelia/authelia:4 authelia crypto hash generate pbkdf2 --random
```

This prints a plaintext secret and its hash. Put the **hash** in `.env` as
`OIDC_FATURA_CLOUD_CLIENT_SECRET_HASH`, and keep the **plaintext** — it goes
into FaturaCloud's own `OIDC_CLIENT_SECRET` environment variable (a
different repo/deployment), not anywhere in this one.

To onboard a further OIDC app later, copy the `fatura-cloud` client entry in
`configuration.yml`, give it a new `client_id`, its own `authorization_policy`
(copy `fatura_cloud_policy` and rename, or reuse it if the same lldap groups
should gate both apps), and a matching `redirect_uris` entry — then repeat
the secret-generation command above for a new `.env` variable.

```bash
docker compose restart authelia
```

---

## 4. Start the stack

```bash
docker compose up -d
docker compose logs -f   # watch for startup errors
```

Authelia takes a few seconds to initialise its SQLite database on first run.
If it exits immediately instead, check that `deploy/authelia/oidc-signing-key.pem`
exists as a *file* (step 3b), or that the `proxy` network actually exists
(step 2) — see Troubleshooting below.

At this point Authelia and lldap are reachable only from containers on the
`proxy` network (i.e. NPM) — nothing is reachable from the LAN or the
internet directly, and nothing will be reachable at all from a browser until
NPM is configured (next step).

---

## 5. Configure Nginx Proxy Manager

Every proxy host targets a **Compose service name**, not an IP or published
port — this only works because NPM is joined to `proxy` (step 2).

| Subdomain | Forward Hostname | Forward Port | Needs `auth_request`? |
|---|---|---|---|
| `auth.yourdomain.com` | `authelia` | `9091` | No — this is Authelia itself |
| `lldap.yourdomain.com` | `lldap` | `17170` | Yes (`subject: group:lldap_admins`) |
| `openledger.yourdomain.com`, `grafana.yourdomain.com`, … (forwardAuth apps) | that app's Compose service name | that app's container port | Yes |
| `fatura.yourdomain.com` (OIDC apps) | `fatura-cloud` | `8080` | No |

Common fields for every proxy host:

| NPM field | Value |
|---|---|
| Domain name | e.g. `auth.yourdomain.com` |
| Scheme | `http` |
| Forward hostname / IP | see table above (a Compose service name, not an IP) |
| Forward port | see table above |
| Websockets | ✓ enabled |
| SSL | Request a Let's Encrypt certificate (NPM handles renewal) |
| Force SSL | ✓ enabled |

For `auth_request`-protected proxy hosts, the snippet is:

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

This is Authelia's own canonical nginx integration snippet — verify the
`/api/authz/auth-request` path against
[authelia.com/integration/proxies/nginx](https://www.authelia.com/integration/proxies/nginx/)
for the Authelia image tag you're actually running before copying it in, in
case a newer version changes the endpoint path.

**Where to paste it matters.** nginx's `proxy_set_header` inheritance is
all-or-nothing per `location` block — NPM's auto-generated `location /`
already sets its own headers (`Host`, `X-Forwarded-*`), so pasting this into
the generic **Advanced** tab (which typically injects at the `server`
level) can mean the `Remote-*` headers never actually reach the backend,
with no error to tell you so. **Verify** this — e.g. have the protected app
log its incoming request headers, or `curl` it directly and compare — before
trusting it. If the headers don't arrive, move this whole block into NPM's
**Custom Locations** tab instead, attached to the actual proxied location,
so it shares header scope with NPM's own directives.

OIDC proxy hosts (`fatura.yourdomain.com`) need **no** Advanced/Custom
Locations config at all — just the plain proxy host fields above.

---

## 6. Create lldap users

1. Open `https://lldap.yourdomain.com` — log in as `admin` / `$LLDAP_ADMIN_PASSWORD`
2. Create users (name, email, password)
3. Create groups as needed: `lldap_admins` (lldap UI access), and for OIDC apps, `fatura-users` / `admins` (see FaturaCloud's `docs/oidc-sso.md`)
4. Add users to groups via the group's Members tab

> The `lldap_admins` group is required to access the lldap UI (enforced by the Authelia
> access control rule + the `auth_request` snippet on that proxy host). Create it and add
> yourself before you try to log back in.

---

## 7. Test the login flow

**forwardAuth apps** (OpenLedger, Grafana, lldap's own UI, …):

1. Open `https://openledger.yourdomain.com` (or any protected app)
2. NPM's `auth_request` snippet calls Authelia to check the session
3. No session yet → Authelia's `error_page 401 =302 $redirection_url` sends the browser to `https://auth.yourdomain.com/`
4. Log in with your lldap credentials
5. Authelia redirects back to the app
6. NPM injects `Remote-User`, `Remote-Email`, `Remote-Groups`, `Remote-Name` headers (from `auth_request_set`) on the retried request
7. The app receives the request with those headers set — **confirm this specifically** (see the placement caveat in step 5), don't assume it from the redirect alone succeeding

**OIDC apps** (FaturaCloud, …) — no `Remote-*` headers involved at all, the
app itself drives the exchange, and NPM's proxy host for it has no
`auth_request` snippet:

1. Open `https://fatura.yourdomain.com/login` and click "Sign in with SSO"
2. FaturaCloud redirects the browser to Authelia's `/api/oidc/authorization` endpoint
3. Authelia shows its login page (if no session yet) — log in with your lldap credentials
4. Authelia redirects back to FaturaCloud's own callback URL with an authorization code
5. FaturaCloud exchanges the code for a signed ID token directly against Authelia's token endpoint (server-to-server, not through the browser), verifies it, and issues its own session
6. You land back in the FaturaCloud app, already signed in

---

## Adding an app

**forwardAuth** (app doesn't implement its own OIDC client — NPM gates it via `auth_request` instead):

1. Join the app's `docker-compose.yml` to the `proxy` network (no port publishing needed)
2. Add the access control rule (step 3a above), `docker compose restart authelia`
3. Create an NPM proxy host with Forward Hostname = the app's Compose service name, with the `auth_request` snippet from step 5 — verify header arrival, don't assume

**OIDC** (app implements its own relying-party flow, e.g. FaturaCloud):

1. Register a client in `configuration.yml` and generate its secret (step 3b above)
2. Create an NPM proxy host (Forward Hostname = the app's Compose service name) — plain, **no** Advanced/Custom Locations config
3. Set the app's own `OIDC_*` environment variables (issuer URL — the public `https://auth.yourdomain.com`, client ID/secret, redirect URL — see that app's own deployment docs, e.g. FaturaCloud's `docs/oidc-sso.md`)
4. `docker compose up --build` in the app's own repo, joined to `proxy`

---

## Troubleshooting

**Authelia fails to start:**
Check logs: `docker compose logs authelia`
Common causes: malformed `configuration.yml` (YAML indentation), `DOMAIN` not set in `.env`,
secrets shorter than 32 chars, a missing `deploy/authelia/oidc-signing-key.pem`, or the
`proxy` network not existing yet (step 2).

**"network proxy declared as external, but could not be found" on `docker compose up`:**
Run `docker network create proxy` (step 2) — it must exist before any service in this stack
(or any app that joins it) can start.

**Login redirects loop:**
The session cookie domain in `configuration.yml` must match the root domain (`yourdomain.com`),
not a subdomain. Verify `cookies[0].domain` equals your `DOMAIN` value.

**lldap UI returns 403:**
The logged-in user is not in the `lldap_admins` group. Add them in lldap as the admin account
via the LDAP CLI or by temporarily relaxing the access control rule.

**NPM proxy host can't connect / "no resolver defined" or similar:**
NPM isn't actually joined to the `proxy` network (step 2) — `docker network inspect proxy`
should list NPM's container. If it's not there, `docker network connect proxy <npm-container>`.

**forwardAuth app gets 401 / no Remote-User header even though the redirect to Authelia works:**
This is very likely the header-inheritance placement issue described in step 5 — the
`auth_request` directives are probably sitting in NPM's Advanced tab (server-level) instead
of Custom Locations (location-level), so NPM's own header directives are winning and the
`Remote-*` ones never get set. Move the block to Custom Locations and re-test.

**"upstream sent too big header" or similar nginx error on a protected app:**
Usually an oversized `Remote-Groups` header (many lldap groups). Increase
`proxy_buffer_size`/`large_client_header_buffers` in that proxy host's config.

**Authelia fails to start after adding an OIDC client:**
Almost always `deploy/authelia/oidc-signing-key.pem` is missing — check `docker compose logs authelia`
for a jwks/key error. If the bind mount was created before the file existed, Docker may have
silently created a *directory* at that path instead; remove it and regenerate the key
(step 3b), then `docker compose up -d` again.

**OIDC app redirects to Authelia but login just loops back to an error page:**
The app's registered `redirect_uris` in `configuration.yml` must match its callback URL
**exactly** — scheme, host, and path, no trailing slash differences. Also confirm the
plaintext client secret configured in the app matches the hash in `.env` (they're generated
together in step 3b; a mismatched pair fails token exchange, not the initial redirect).

**OIDC app rejects the login citing "not authorized" even though Authelia let it through:**
The user isn't in the group referenced by that client's `authorization_policy` (e.g.
`fatura_cloud_policy` checks `fatura-users`/`admins`) — Authelia's policy and the app's own
group check are independent by design (defense in depth), so confirm group membership in
lldap, not just in the app.

**OIDC app's login redirect works but the callback/token exchange fails:**
Neither Authelia nor the OIDC app publishes a host port in this topology, so the app's
server-side call to `https://auth.yourdomain.com` (the token endpoint) can only succeed by
resolving that hostname to NPM specifically (not Authelia, not the public IP) — see the OIDC
app's own docs for the fix (FaturaCloud uses an `extra_hosts` entry pointing `auth.<DOMAIN>`
at NPM's LAN IP, in `docker-compose.oidc.yml`).
