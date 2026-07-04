---
name: verify-stack
description: Validate the SSO stack config locally before deploying to the Pi. Checks compose YAML syntax, the `proxy` network's existence and NPM's membership in it, env var completeness, Authelia config structure (forwardAuth access_control and OIDC clients), and reports what's missing or broken.
disable-model-invocation: false
---

When the user runs `/verify-stack`, perform these checks in order and report results.

## Check 1: .env completeness

Read `.env.example` and `.env`. For each variable in `.env.example`:
- Confirm it exists in `.env`
- Flag any that still have placeholder values (`change-me`, `yourdomain.com`, etc.)
- Verify `AUTHELIA_SESSION_SECRET`, `AUTHELIA_STORAGE_ENCRYPTION_KEY`, and `AUTHELIA_IDENTITY_PROVIDERS_OIDC_HMAC_SECRET` are each ≥32 characters
- Verify every `OIDC_<APPNAME>_CLIENT_SECRET_HASH` variable referenced in `deploy/authelia/configuration.yml` (grep for `env "OIDC_`) has a non-placeholder value in `.env`

## Check 2: Compose YAML syntax

Run:
```bash
docker compose config --quiet
```

Report the exit code. If it fails, show the error. If it passes, confirm —
but tell the user explicitly that this only validates YAML rendering; it
does **not** confirm the external `proxy` network exists, or that NPM is
joined to it (Check 3 covers what's checkable of that).

## Check 3: `proxy` network existence and membership

This is the sharpest failure mode in this stack: `proxy` is declared
`external: true`, so `docker compose up` refuses to start any service
listing it if it doesn't exist first — and if it exists but NPM isn't
joined, NPM's proxy hosts fail to connect with no obvious error naming the
network.

```bash
docker network ls --filter name=proxy --format "{{.Name}}"
```
If empty, warn: run `docker network create proxy` before `docker compose up`.

```bash
docker network inspect proxy --format '{{range .Containers}}{{.Name}} {{end}}'
```
List the containers shown. Ask the user to confirm NPM's own container
appears in that list — this skill can't know NPM's container name, so it
can't verify this automatically, but it can prompt the check.

## Check 4: OIDC signing key

If `deploy/authelia/configuration.yml` has an `identity_providers.oidc` block (it does by default — check for it rather than assuming):
- Confirm `deploy/authelia/oidc-signing-key.pem` exists **as a file**, not a directory (Docker silently creates an empty directory at a bind-mount target that doesn't exist yet — a common failure mode here)
- If missing or is a directory, warn: Authelia will fail to start; regenerate with `openssl genrsa -out deploy/authelia/oidc-signing-key.pem 4096`

## Check 5: Authelia config

Read `deploy/authelia/configuration.yml` and verify:
- `session.cookies[].domain` uses `{{ env "DOMAIN" }}` (not a hardcoded value)
- `authentication_backend.ldap.address` points to `ldap://lldap:3890`
- `access_control.default_policy` is `deny`
- At least one non-bypass rule exists beyond `auth.$DOMAIN` (forwardAuth apps), OR at least one client exists under `identity_providers.oidc.clients` beyond nothing (OIDC apps) — flag if there is truly neither, since that means no app is actually configured to use this stack yet

## Check 6: Service/route consistency

There is no Traefik in this stack — NPM (external to this repo) is the only
reverse proxy, and it can't be inspected from here. This check is limited to
what's verifiable from the repo's own files:

- Confirm no service in `docker-compose.yml` has reintroduced a `ports:` mapping — nothing should publish to the host in this topology (a regression back to host-exposed, unauthenticated services if it appears)
- Confirm `authelia` and `lldap` both list `proxy` under `networks:` — if either is missing, NPM can't reach it by name
- For each **forwardAuth** app (a domain in `access_control.rules` that isn't `auth.$DOMAIN` or `lldap.$DOMAIN`), remind the user this only covers the Authelia-side rule — the matching NPM proxy host, its `auth_request` config, and (critically) whether the `Remote-*` headers actually reach the backend (see the location-scope caveat in `DEPLOY.md`) are configured in NPM's own UI and can't be checked from this repo
- For each **OIDC** client in `identity_providers.oidc.clients`, confirm its `redirect_uris` domain matches the `$DOMAIN` pattern used elsewhere, and that its `authorization_policy` references a policy that actually exists under `authorization_policies`

## Report

Summarize findings as:
- ✓ Pass / ✗ Fail / ⚠ Warning for each check
- List specific remediation steps for any failures or warnings
- Explicitly note that NPM's own proxy-host config, its `auth_request` placement (Advanced vs. Custom Locations), and whether `Remote-*` headers actually arrive at forwardAuth apps all live outside this repo and aren't covered by this check — remind the user to verify those manually per `DEPLOY.md`
- End with: "Safe to deploy to Pi" or "Fix the above before deploying"
