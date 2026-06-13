# Deployment guide

## Prerequisites

- Raspberry Pi (or any Linux host) with Docker + Docker Compose v2 installed
- Nginx Proxy Manager running and accessible (the Pi's ports 80/443 forwarded through your router to NPM)
- A domain with DNS wildcard record pointing to your Pi's public IP:
  `*.yourdomain.com → <your public IP>`
  Or individual A records per subdomain if you prefer.
- Ports **8888** and **8889** must not be in use on the host (8888 = Traefik, 8889 = Traefik dashboard).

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

---

## 2. Create the shared Docker network

This network is how Traefik discovers containers across separate `docker compose` projects.
Only needs to be done once on the host.

```bash
docker network create proxy
```

---

## 3. Configure Authelia access control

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

---

## 4. Start the stack

```bash
docker compose up -d
docker compose logs -f   # watch for startup errors
```

Authelia takes a few seconds to initialise its SQLite database on first run.

---

## 5. Configure Nginx Proxy Manager

For **each** subdomain (`auth`, `lldap`, and any app), create a proxy host in NPM:

| NPM field | Value |
|---|---|
| Domain name | `auth.yourdomain.com` (repeat per subdomain) |
| Scheme | `http` |
| Forward hostname / IP | `<Pi LAN IP>` or `localhost` if NPM is on the same host |
| Forward port | `8888` |
| Websockets | ✓ enabled |
| SSL | Request a Let's Encrypt certificate (NPM handles renewal) |
| Force SSL | ✓ enabled |
| Custom locations | none — Traefik handles all routing |

> **Why the same port for every subdomain?**
> NPM forwards all traffic to Traefik on port 8888. Traefik reads the `Host` header
> (which NPM preserves) and routes to the right container. No extra NPM config needed.

If NPM runs as a Docker container on the same host, you can alternatively put it on the `proxy` network and use `traefik:80` as the forward target instead of an IP + port.

---

## 6. Create lldap users

1. Open `https://lldap.yourdomain.com` — log in as `admin` / `$LLDAP_ADMIN_PASSWORD`
2. Create users (name, email, password)
3. Create groups as needed (e.g. `lldap_admins` for lldap UI access)
4. Add users to groups via the group's Members tab

> The `lldap_admins` group is required to access the lldap UI (enforced by the Authelia
> access control rule). Create it and add yourself before you try to log back in.

---

## 7. Test the login flow

1. Open `https://openledger.yourdomain.com` (or any protected app)
2. Traefik forwards the request to Authelia for auth check
3. Authelia redirects to `https://auth.yourdomain.com/` — the login page
4. Log in with your lldap credentials
5. Authelia redirects back to the app
6. Traefik injects `Remote-User`, `Remote-Email`, `Remote-Groups`, `Remote-Name` headers
7. The app receives the request with those headers set

---

## Adding OpenLedger

OpenLedger's `docker-compose.yml` is already wired to join the `proxy` network and use
`authelia@docker` middleware. You only need to:

1. Add the access control rule (step 3 above)
2. Create an NPM proxy host for `openledger.yourdomain.com` → `<Pi IP>:8888`
3. Set `DOMAIN=yourdomain.com` in OpenLedger's `.env`
4. `docker compose up --build` in the OpenLedger repo

---

## Troubleshooting

**Authelia fails to start:**
Check logs: `docker compose logs authelia`
Common causes: malformed `configuration.yml` (YAML indentation), `DOMAIN` not set in `.env`,
secrets shorter than 32 chars.

**Login redirects loop:**
The session cookie domain in `configuration.yml` must match the root domain (`yourdomain.com`),
not a subdomain. Verify `cookies[0].domain` equals your `DOMAIN` value.

**lldap UI returns 403:**
The logged-in user is not in the `lldap_admins` group. Add them in lldap as the admin account
via the LDAP CLI or by temporarily relaxing the access control rule.

**App gets 401 / no Remote-User header:**
- Confirm the app's container is on the `proxy` network (`docker network inspect proxy`)
- Confirm the Traefik labels are correct (`traefik.enable=true`, correct port)
- Confirm the Authelia access control has a rule for the app's domain
- Check Traefik dashboard at `http://<Pi IP>:8889` to see if the router is registered

**Traefik dashboard shows no routers:**
The `proxy` external network may not exist yet. Run `docker network create proxy` and restart.
