---
layer: 2a
---

# `tHttpRequest` Basic-Auth is reactive — use a preemptive header against 404-on-unauth servers

> `tHttpRequest`'s `NEED_AUTHENTICATION` / `USR` / `PWD` configures Basic auth via
> `java.net.Authenticator`: the generated code registers an `Authenticator` and
> returns a `PasswordAuthentication`. That is **reactive** — `HttpURLConnection`
> sends the credentials only *after* the server answers a request with `401
> Unauthorized` **and** a `WWW-Authenticate` header. No challenge → no credentials.

## When this bites

Servers that return **`404 Not Found`** (or `403`) **instead of `401`** for
unauthenticated access to protected content never trigger the challenge, so the
Authenticator never fires and the request goes out anonymously. Common with:

- **Gitea / Gogs** — private repos return `404` to avoid leaking existence.
- Some reverse-proxy / API-gateway setups that hide resources behind `404`.

**Symptom:** the job fails with `404 Not Found` even though the URL is correct
and the credentials are valid; the *same* URL with credentials in `curl`
(`curl -u user:pass URL`) returns `200`.

## Confirm in two commands

```bash
# no auth — if this is 404/403 WITHOUT a WWW-Authenticate header, reactive auth cannot work:
curl -sS -D - -o /dev/null "$URL" | grep -iE '^HTTP/|www-authenticate'
# preemptive Basic — 200 here proves the creds are fine and the server just never challenges:
curl -sS -o /dev/null -w '%{http_code}\n' -u "$USER:$PASS" "$URL"
```

## Fix — send Basic auth preemptively via an explicit header

Set `NEED_AUTHENTICATION=false` (clear `USR`/`PWD`) and add an `Authorization`
row to the component's **HEADERS** table, with the value as a Java expression:

```java
"Basic " + java.util.Base64.getEncoder().encodeToString(
    (context.fetch_user + ":" + context.fetch_password).getBytes(java.nio.charset.StandardCharsets.UTF_8))
```

The header rides on the **first** request, so it works whether or not the server
challenges. In the `.item`, that is a new `HEADER_NAME` / `HEADER_VALUE` pair in
the `name="HEADERS"` table — remember the `<elementValue>`-internal `id`s must
stay unique within that `<elementParameter>`.

Notes:

- **Keep the user/token in context variables, not in the URL.** A URL with
  `user:pass@host` userinfo does *not* make `HttpURLConnection` send Basic auth
  either — that's a `curl` convenience, not a JDK one.
- **No secret in logs.** `tHttpRequest` dumps its HEADERS parameter as the
  configured *expression* (`context.fetch_user` / `context.fetch_password`), not
  the resolved token. (`NEED_AUTHENTICATION` masks `PWD` to its first 4 chars —
  also fine, but the header path avoids carrying creds in the auth fields at all.)
- **Java 17:** use `java.util.Base64` + `java.nio.charset.StandardCharsets`;
  `javax.xml.bind.DatatypeConverter` is gone from the JDK.

## Verified

ZEP / `sprintpreise_from_tankerkoenig_control`, 2026-06-10: daily price CSVs
fetched from `data.tankerkoenig.de` (Gitea). With `NEED_AUTHENTICATION=true` the
job got `404`; `curl` no-auth → `404` (no `WWW-Authenticate`), `curl -u` → `200`
(correct CSV). Switching to a preemptive `Authorization` header fixed it.
Generated code: `urlConn_tHttpRequest_1.setRequestProperty("Authorization", "Basic " + java.util.Base64.getEncoder().encodeToString(...))`.

## Cross-references

- [`item-editing-programmatic.md`](item-editing-programmatic.md) — `<elementValue>`-internal id uniqueness when adding a HEADERS row.
