# Deploying homelab-auth, then FaturaCloud (step-by-step)

This is the ordered spine for bringing up the whole SSO stack from nothing,
then connecting FaturaCloud to it via OIDC. It links out to the detailed
docs for each step rather than repeating them — if something drifts, those
docs are the source of truth, not this file.

Topology in play: Nginx Proxy Manager (NPM) is the only reverse proxy — there
is no Traefik or other internal router. NPM must run as a Docker container
joined to the shared `proxy` network, and reaches Authelia, lldap, and
FaturaCloud by their Compose service names (`authelia`, `lldap`,
`fatura-cloud`) — none of them publish a port to the host. FaturaCloud
authenticates via OIDC (its own relying-party flow), not via an nginx
`auth_request` gate — Authelia is still reachable directly by other apps
that do use that pattern (see homelab-auth's `README.md`).

## Prerequisites

- A domain with DNS pointing at your public IP, and NPM already running **as a Docker container** (ports 80/443 forwarded to it) — this guide assumes NPM can join the `proxy` Docker network. If NPM runs elsewhere (a different host, not Dockerized), the network-name targeting below doesn't apply; you'd need to publish ports instead and adjust accordingly, which isn't covered here.
- Docker + Docker Compose v2 on the host(s) running homelab-auth and FaturaCloud (can be the same host or different hosts on the same LAN — if different hosts, they still need to share the `proxy` overlay network, e.g. via Docker Swarm or a similar mechanism; the common case is one host).
- This repo (`homelab-auth`) and the [FaturaCloud](https://github.com/MaMissaoui/FaturaCloud) repo both cloned.

## Part 1 — Bring up homelab-auth

Full detail: [`DEPLOY.md`](DEPLOY.md). Summary:

1. `cp .env.example .env`, fill in `DOMAIN`, lldap secrets, `AUTHELIA_SESSION_SECRET`, `AUTHELIA_STORAGE_ENCRYPTION_KEY`, `AUTHELIA_IDENTITY_PROVIDERS_OIDC_HMAC_SECRET`, `AUTHELIA_IDENTITY_VALIDATION_RESET_PASSWORD_JWT_SECRET` (`DEPLOY.md` step 1).
2. `docker network create proxy`, then join NPM to it — add `networks: [proxy]` to NPM's own compose file and recreate it, or `docker network connect proxy <npm-container>` if it's already running (`DEPLOY.md` step 2). **Required**: `proxy` is declared external, so nothing in this stack starts without it existing first.
3. Generate the OIDC signing key: `openssl genrsa -out deploy/authelia/oidc-signing-key.pem 4096` (`DEPLOY.md` step 3b) — required, Authelia won't start without it.
4. Generate the FaturaCloud OIDC client secret + hash: `docker run --rm authelia/authelia:4 authelia crypto hash generate pbkdf2 --random` (`DEPLOY.md` step 3b). **Keep the plaintext** — it's needed in Part 2, step 1. The hash goes in this repo's `.env` as `OIDC_FATURA_CLOUD_CLIENT_SECRET_HASH`.
5. `docker compose up -d`, then `docker compose logs -f` to confirm clean startup (`DEPLOY.md` step 4).
6. In NPM, create proxy hosts: `auth.<DOMAIN>` → Forward Hostname `authelia`, port `9091`; `lldap.<DOMAIN>` → Forward Hostname `lldap`, port `17170`, with the `auth_request` snippet from `DEPLOY.md` step 5 (protects the lldap UI to the `lldap_admins` group) — **verify the `Remote-*` headers actually reach lldap**, not just that the login redirect works (see `DEPLOY.md`'s placement caveat; the snippet may need to go in Custom Locations, not Advanced).
7. Log into `https://lldap.<DOMAIN>` as `admin`, create your user(s), and create three groups: `lldap_admins` (lldap UI access), `fatura-users` (anyone allowed to log into FaturaCloud), and `admins` (FaturaCloud admin role, also usable for other apps' admin gating later). Add yourself to whichever apply.

**Verify before moving on:**
```bash
curl -I https://auth.<DOMAIN>/           # expect a 200/302 from Authelia's own portal
```
If this doesn't come back cleanly, stop here and work through `DEPLOY.md`'s Troubleshooting section — nothing in Part 2 will work until this does.

## Part 2 — Deploy FaturaCloud with OIDC enabled

Full detail: FaturaCloud's [`deploy.md`](../FaturaCloud/deploy.md) and
[`docs/oidc-sso.md`](../FaturaCloud/docs/oidc-sso.md). Summary:

1. In FaturaCloud's own `.env` (next to its `docker-compose.yml`), set the base deployment vars (`JWT_SECRET`, `ADMIN_PASSWORD`, etc. — see `deploy.md`), plus:
   - `DOMAIN=<same domain as homelab-auth's .env>`
   - `OIDC_CLIENT_SECRET=<the plaintext secret from Part 1, step 4>`
   - `NPM_LAN_IP=<NPM's LAN IP address>` — since neither Authelia nor FaturaCloud publishes a host port in this topology, FaturaCloud's own server-to-server call to `auth.<DOMAIN>` (the OIDC token exchange) can only reach it by resolving that hostname to NPM directly; see `docs/oidc-sso.md`'s Docker/deployment section for why this can't just use the internal Docker network instead.
2. Deploy with the OIDC overlay merged in (this also joins FaturaCloud to the `proxy` network and gives it the stable name `fatura-cloud`, and removes its host port publish):
   ```bash
   docker compose -f docker-compose.yml -f docker-compose.oidc.yml up -d
   ```
3. In NPM, create a plain proxy host `fatura.<DOMAIN>` → Forward Hostname `fatura-cloud`, port `8080` — **no** `auth_request`/Custom Locations config needed (FaturaCloud authenticates itself via OIDC).

## Part 3 — Verify end-to-end

1. `curl -I https://fatura.<DOMAIN>/api/version` → expect `200`.
2. `curl https://fatura.<DOMAIN>/api/auth/oidc/enabled` → expect `{"enabled":true}`. If `false`, FaturaCloud didn't pick up `OIDC_ISSUER_URL` — check its `.env` and that the overlay file was included in `docker compose up`.
3. Open `https://fatura.<DOMAIN>/login` in a fresh incognito window, click "Sign in with SSO" → should redirect to Authelia's login page.
4. Log in with an lldap user that's a member of `fatura-users` (or `admins`) → should redirect back into FaturaCloud, landed on `/`, not `/login`.
   - If the redirect to Authelia fails: check homelab-auth (Part 1) and that NPM is actually joined to `proxy`.
   - If Authelia's login succeeds but the redirect back to FaturaCloud fails or loops: check FaturaCloud's container logs (`docker compose logs app`) for the `oidcCallback` rejection reason — this is almost always the `NPM_LAN_IP`/`extra_hosts` DNS issue from Part 2, step 1.
5. Check the Users page in FaturaCloud (as an admin) → confirm the new user was JIT-provisioned with the right role (`admin` if they're in the `admins` lldap group, `user` otherwise).
6. Confirm local login still works (`https://fatura.<DOMAIN>/login`, email/password form, unaffected by any of the above) — it's a permanent fallback, not something OIDC replaces.

At this point homelab-auth and FaturaCloud are both up and talking to each
other. Onboarding STBVirement or OpenLedger later follows the same Part-1-style
pattern (register a client or add an access-control rule, depending on which
auth model that app uses) — see homelab-auth's `README.md` "Adding an app".

## What this guide can't verify for you

Nothing here has actually been deployed — every step above is design-reviewed
and the compose files validate with `docker compose config`, but three things
specifically need real-world confirmation once you run it:
- The `proxy` network actually exists and NPM is actually joined to it (a missing join fails silently from NPM's side — connection refused/timeout, not a clear error naming the network).
- The `auth_request` header hand-off for forwardAuth apps actually reaches the backend (see the placement caveat in `DEPLOY.md` step 5) — this doesn't block FaturaCloud (OIDC), but does block lldap UI protection and any forwardAuth app you add.
- The OIDC token-exchange hop (Part 3, step 4) — the one call that can't be exercised by a browser test alone.
