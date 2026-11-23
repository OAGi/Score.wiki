connectCenter (Score) can sign users in through an external OpenID Connect (OIDC) Identity Provider (IdP) such as Google. Each IdP is registered by inserting rows into two database tables: `oauth2_app` (one row per provider) and `oauth2_app_scope` (one row per requested scope).

## Setup at a glance

1. **Register connectCenter in your IdP** and obtain a *Client ID* and *Client Secret*. The IdP will ask for connectCenter's [Redirection URI](#redirection-uri).
2. **Insert the provider** into `oauth2_app` and its scopes into `oauth2_app_scope` (see the [example](#example-google)).
3. **Restart `http-gateway`.** Provider settings are loaded at startup, so any change in these tables takes effect only after a restart.
4. **Open the connectCenter sign-in page.** A button for the provider should appear.

## `oauth2_app` columns

### Required

| Column | Description | Example |
|---|---|---|
| `provider_name` | connectCenter's internal name for the provider. Must be unique. It is also used in the redirection URI. | `google` |
| `redirect_uri` | The URL the IdP sends the user back to after sign-in. See [Redirection URI](#redirection-uri). | `https://example.score.com/api/oauth2/code/google` |
| `client_id` | The ID issued by the IdP for the registered application. See your IdP's documentation. | `506273723586-********.apps.googleusercontent.com` |
| `client_secret` | The secret issued by the IdP for the registered application. Keep it confidential. | `********` |
| `client_authentication_method` | How connectCenter authenticates itself to the IdP's token endpoint. `basic` or `post` (the full names `client_secret_basic` and `client_secret_post` are also accepted). | `post` |
| `authorization_grant_type` | The OAuth 2.0 grant type. For sign-in this is normally `authorization_code`. | `authorization_code` |

### IdP endpoints (configure one of the two options)

| Option | Columns | When to use |
|---|---|---|
| **A. Discovery (recommended)** | `issuer_uri` | The IdP supports the Well-Known URI Discovery mechanism, i.e. it serves `<issuer>/.well-known/openid-configuration`. connectCenter reads all endpoints from there. |
| **B. Manual** | `authorization_uri`, `token_uri`, `user_info_uri`, `jwk_set_uri` | The IdP does not support discovery. Enter each endpoint yourself. |

If `issuer_uri` is set, the four manual endpoints are not used.

### Optional

| Column | Description | Default |
|---|---|---|
| `prompt` | Value of the OIDC `prompt` parameter sent to the IdP. Typical values: `none`, `login`, `consent`. See your IdP's documentation. | not sent |
| `end_session_endpoint` | The IdP's logout (end-session) endpoint. | none |
| `display_provider_name` | Text shown on the sign-in button. | none |
| `background_color` | Background color of the sign-in button (e.g. `#df4930`). | none |
| `font_color` | Text color of the sign-in button (e.g. `#ffffff`). | none |
| `display_order` | Order of the button among multiple providers. | `0` |
| `is_disabled` | `1` hides the provider's button; `0` shows it. | `0` |

The display columns are technically optional, but you will normally want to set at least `display_provider_name` so users can recognize the button.

### Redirection URI

The IdP must know where to send the user after sign-in, so register this URL in the IdP's application settings:

```
{scheme}://{hostname}/api/oauth2/code/{provider_name}
```

| Part | Meaning |
|---|---|
| `scheme` | `http` or `https`. |
| `hostname` | The hostname of connectCenter. A port number may follow if connectCenter uses a non-default one. |
| `provider_name` | The value of the `provider_name` column. |

The same URL must be stored in the `redirect_uri` column. Where to register it differs by IdP; see your IdP's documentation.

## `oauth2_app_scope` columns

| Column | Description | Example |
|---|---|---|
| `oauth2_app_id` | The `oauth2_app` row this scope belongs to. | (looked up by `provider_name`) |
| `scope` | One OIDC scope per row. Common scopes: `openid`, `profile`, `email`, `phone`. | `openid` |

## Example: Google

All credentials below are placeholders; use the values issued by your IdP.

```sql
INSERT INTO `oauth2_app`
(`provider_name`,
 `issuer_uri`,
 `redirect_uri`,
 `client_id`,
 `client_secret`,
 `client_authentication_method`,
 `authorization_grant_type`,
 `display_provider_name`, `background_color`, `font_color`)
VALUES
('google',
 'https://accounts.google.com',
 'https://example.score.com/api/oauth2/code/google',
 '506273723586-********.apps.googleusercontent.com',
 '********',
 'post',
 'authorization_code',
 'Google', '#df4930', '#ffffff');

INSERT INTO `oauth2_app_scope` (`oauth2_app_id`, `scope`)
VALUES
((SELECT `oauth2_app_id` FROM `oauth2_app` WHERE `provider_name` = 'google'), 'openid'),
((SELECT `oauth2_app_id` FROM `oauth2_app` WHERE `provider_name` = 'google'), 'profile'),
((SELECT `oauth2_app_id` FROM `oauth2_app` WHERE `provider_name` = 'google'), 'email');
```

After running the queries, restart `http-gateway`.

## Hiding a provider without deleting it

```sql
UPDATE `oauth2_app` SET `is_disabled` = 1 WHERE `provider_name` = 'google';
```

Restart `http-gateway` afterwards. Set `is_disabled` back to `0` to show the button again.
