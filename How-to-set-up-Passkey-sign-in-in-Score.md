# How to set up Passkey sign-in in Score

Available from connectCenter (Score) **3.6.0**. Passkey (WebAuthn) sign-in lets local (username/password) accounts sign in with a fingerprint, face, screen lock or security key. It is **off by default**.

## Enabling passkeys

There is no database or UI switch. Passkey sign-in is on **exactly when** an RP ID and at least one allowed origin are set, and off when they are empty. Set them as environment variables of the backend container (Docker) or in `application.yml`. Nothing needs to change for an existing installation; without these values sign-in behaves exactly as before.

| Environment variable | `application.yml` | Meaning |
|---|---|---|
| `SCORE_PASSKEY_RP_ID` | `score.passkey.rp-id` | The domain passkeys are bound to, e.g. `score.example.org`. A bare host name (no scheme, port or path); a parent domain such as `example.org` shares passkeys across hosts under it. |
| `SCORE_PASSKEY_ALLOWED_ORIGINS` | `score.passkey.allowed-origins` | The addresses users open in the browser, with scheme and port, e.g. `https://score.example.org`. Separate several with commas or spaces. No wildcards; every origin must be under the RP ID; plain `http` only for `localhost`. |
| `SCORE_PASSKEY_RP_NAME` | `score.passkey.rp-name` | Optional. The name the browser shows; defaults to the RP ID. |
| `SCORE_APP_SECRET_KEY` | `score.security.secret-encryption.keys.primary` | Recommended. Base64 of 32 random bytes (`openssl rand -base64 32`); use the same value on every instance. Keeps the username-lookup answers stable across restarts. |
| `SCORE_PASSKEY_RATE_LIMIT_LOOKUP_PER_IP` / `_PER_IP` / `_PER_USERNAME` | `score.passkey.rate-limit.*` | Optional per-minute limits on the unauthenticated passkey endpoints (defaults 10 / 30 / 5). |
| `SCORE_PASSKEY_CLIENT_IP_HEADERS`, `SCORE_PASSKEY_TRUSTED_PROXIES` | `score.passkey.rate-limit.client-ip-headers`, `...trusted-proxies` | Optional. Behind a proxy or CDN, which headers carry the client address (default `X-Forwarded-For`) and which proxies are trusted (default: private networks). |

Example (`docker-compose.yml`, `backend` service):

```yaml
environment:
  - SCORE_PASSKEY_RP_ID=score.example.org
  - SCORE_PASSKEY_ALLOWED_ORIGINS=https://score.example.org
  - SCORE_APP_SECRET_KEY=<output of: openssl rand -base64 32>
```

Notes:

* The values are validated at startup; a mistake (for example an origin outside the RP ID) stops the application with an error that says why.
* Changing the RP ID later makes every passkey registered for the old one stop working. Users can still sign in with their password and register new passkeys; an administrator can clear leftovers with `DELETE /passkey-admin/stale`.
* If connectCenter is behind a reverse proxy, the proxy must pass the browser's `Origin` header on unchanged and set `X-Forwarded-For` (nginx: `proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;`).
* An administrator can remove all of a user's passkeys with `DELETE /passkey-admin/users/{appUserId}` (`invalidateSessions=true` also ends their sessions).
* Passkeys apply to local (username/password) accounts. Accounts that sign in through a single sign-on provider keep using the provider's own sign-in.
* To turn passkeys off, unset the variables and restart; registered passkeys are kept.

For local development, `SCORE_PASSKEY_RP_ID=localhost` with `SCORE_PASSKEY_ALLOWED_ORIGINS=http://localhost:4200` works over plain `http`. See the *Passkey Sign-in* section of the user guide for details.
