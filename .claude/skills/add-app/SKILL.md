---
name: add-app
description: Wire a new application into the homelab SSO stack (forwardAuth via NPM auth_request, or OIDC for apps with their own relying-party flow). Joins the app to the `proxy` Docker network (no port publishing), adds an Authelia access control rule or OIDC client, and the matching NPM proxy host config. Usage: /add-app <service-name> [subdomain] [lldap-group]
disable-model-invocation: false
---

When the user runs `/add-app $ARGUMENTS`, guide them through adding a new app
to the SSO stack. This repo has no internal router (no Traefik) — Nginx
Proxy Manager (NPM) is the only reverse proxy, joined to the shared `proxy`
Docker network and reaching every service by its Compose service name.
Nothing publishes a port to the host — that's what makes NPM the only path
in, so don't suggest port publishing as a routing mechanism.

## Step 0: Which auth model?

Ask first, since it changes everything downstream:
- **forwardAuth** — the app has no OIDC support of its own; NPM gates it via
  an nginx `auth_request` snippet before forwarding. Default choice for
  simple apps (dashboards, admin UIs) with no auth of their own.
- **OIDC** — the app implements its own OIDC relying-party flow (redirect,
  code exchange, ID token verification) and just needs a client registered
  with Authelia. Use this if the app already documents OIDC/OpenID Connect
  support (FaturaCloud is the reference example in this stack).

## Step 1: Gather info

If $ARGUMENTS is empty or incomplete, ask:
1. **Service name** — what will the Docker service be called? (e.g., `grafana`)
2. **Subdomain** — what subdomain should route to it? (defaults to `<service-name>.$DOMAIN`)
3. **Which port does the container listen on?**
4. forwardAuth only: **lldap group** — which group should have access? (e.g., `lldap_users`, `lldap_admins`)
5. forwardAuth only: **Auth policy** — `one_factor` or `two_factor`? Default: `one_factor`
6. OIDC only: **Is this app's redirect/callback URL already known?** (needed for `redirect_uris`)

## Step 2a: forwardAuth apps

**Join `proxy`** in that app's own `docker-compose.yml` — no `ports:` needed:
```yaml
networks:
  proxy:
    external: true

services:
  <service-name>:
    container_name: <service-name>   # explicit name avoids collisions with
                                      # other projects' same-named services
                                      # on the shared network
    networks:
      - proxy
```

**Add an access control rule** in `deploy/authelia/configuration.yml`, under
`access_control.rules`, before the catch-all rule:
```yaml
- domain: '<subdomain>.{{ env "DOMAIN" }}'
  subject: "group:<lldap-group>"
  policy: <one_factor|two_factor>
```
Note: group names use the lldap CN, not the full DN.

**Tell the user** to create an NPM proxy host `<subdomain>.$DOMAIN` →
Forward Hostname `<service-name>`, Forward Port `<container-port>`, and to
paste this snippet in — Authelia's own canonical nginx integration example;
tell the user to double check the `/api/authz/auth-request` path against
[authelia.com/integration/proxies/nginx](https://www.authelia.com/integration/proxies/nginx/)
for their Authelia image tag before pasting, in case it's changed:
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
**Important**: warn the user that nginx's `proxy_set_header` inheritance is
all-or-nothing per `location` block — NPM's own `location /` already sets
headers, so this snippet placed in the generic **Advanced** tab may not
actually reach the backend. Tell them to verify the app receives
`Remote-User`/`Remote-Groups` (not just that the login redirect works), and
if not, move the block to NPM's **Custom Locations** tab instead. This step
happens in NPM's own UI, which this repo/skill can't reach — you're only
telling the user what to paste and what to check, not applying or verifying
it yourself.

## Step 2b: OIDC apps

**Register a client** in `deploy/authelia/configuration.yml`, under
`identity_providers.oidc.clients` — copy the `fatura-cloud` entry's shape:
new `client_id`, its own `authorization_policy` (copy `fatura_cloud_policy`
and rename, or reuse it if the same lldap groups should gate both apps), and
a `redirect_uris` entry matching the app's own callback URL.

**Generate the client secret + hash:**
```bash
docker run --rm authelia/authelia:4 authelia crypto hash generate pbkdf2 --random
```
Hash → this repo's `.env` as a new `OIDC_<APPNAME>_CLIENT_SECRET_HASH`
variable (referenced from `configuration.yml`). Plaintext → tell the user to
put it in the app's own `OIDC_CLIENT_SECRET` environment variable (a
different repo/deployment).

**Tell the user** the app should join `proxy` (same shape as Step 2a, no
port publishing) and get a **plain** NPM proxy host `<subdomain>.$DOMAIN` →
Forward Hostname `<service-name>` — no Advanced/Custom Locations config
needed, the app authenticates itself. Also remind them: since neither
Authelia nor the app publishes a host port, the app's own server-to-server
call to the public `OIDC_ISSUER_URL` needs a DNS-level fix to actually reach
NPM (FaturaCloud's `extra_hosts` entry in `docker-compose.oidc.yml` is the
reference pattern) — this is app-side config, not something to add here.

## Step 3: Apply and verify

```bash
docker compose config --quiet   # validate syntax (does NOT check that the
                                 # `proxy` network exists or that NPM has
                                 # joined it — those can only be confirmed by
                                 # actually starting the stack)
docker compose restart authelia # pick up the new access control rule / OIDC client
docker compose logs -f authelia # watch for errors
```

Then test:
- forwardAuth: navigate to `https://<subdomain>.<DOMAIN>` — should redirect to Authelia's login page, and after login land on the service **with the Remote-* headers actually present** (don't just check the redirect).
- OIDC: navigate to the app itself and use its own "Sign in with SSO" (or equivalent) button.

## Common mistakes to flag

- forwardAuth: publishing a port instead of joining `proxy` — breaks the "nothing reachable except through NPM" model this stack relies on.
- forwardAuth: pasting the `auth_request` snippet in NPM's Advanced tab without verifying the headers actually arrive at the backend (the location-scope gotcha above).
- Adding the access control rule after the `default: deny` catch-all — order matters; specific rules must come first.
- Not restarting Authelia after editing its config — changes don't hot-reload.
- OIDC: `redirect_uris` not matching the app's actual callback URL exactly (scheme, host, path — no trailing slash differences).
- OIDC: forgetting the plaintext secret has to go in the *app's* config, not this repo's `.env` (only the hash goes here).
- Forgetting `docker network create proxy` and NPM's own membership in it before the first `docker compose up` — Compose refuses to start with "network proxy declared as external, but could not be found" otherwise.
