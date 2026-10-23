# Selldone GPT

<p align="center">
  <img src="https://raw.githubusercontent.com/selldone/gpt/main/_docs/banner-gpt.jpg" alt="Selldone GPT — OpenAPI schema and guide to build a custom GPT for Selldone" width="100%">
</p>

Selldone GPT is an OpenAPI 3.1 schema ([`Schema.json`](https://github.com/selldone/gpt/blob/main/Schema.json)) plus a setup guide for building a custom GPT in the OpenAI GPT Store that connects to **Selldone®**. After a user signs in with OAuth, the GPT can check two-factor authentication, list the user's shops and return product details with sales statistics.

## Start here

- New to the project? Read [Getting Started](Getting-Started).
- Building the GPT in the ChatGPT editor? Follow [Create Your GPT](Create-Your-GPT).
- Setting up sign-in? See [OAuth Configuration](OAuth-Configuration).
- Want to know what each action returns? Open the [Schema Reference](Schema-Reference).

## Page map

| Page | What you'll learn |
|---|---|
| [Getting Started](Getting-Started) | Prerequisites and the fastest path to a working GPT. |
| [Create Your GPT](Create-Your-GPT) | Every step of the GPT editor, with annotated screenshots. |
| [OAuth Configuration](OAuth-Configuration) | Authorization and token URLs, scopes, callback URL, using your own OAuth server. |
| [Schema Reference](Schema-Reference) | All sections, operations, parameters, responses and models in `Schema.json`. |
| [FAQ](FAQ) | Common questions and troubleshooting. |

## What the GPT can do

| Action | Method and path | Description |
|---|---|---|
| `Check2FA` | `GET /security/2fa/check` | Check whether the signed-in user needs a 2FA code. |
| `Verify2FA` | `POST /auth/2fa` | Submit the 6-digit 2FA code. |
| `GetShops` | `GET /shops/me` | List the user's shops, optionally filtered by `search`. |
| `GetProductInfo` | `GET /shops/{shop_id}/products/{product_id}/admin` | Product details and statistics for a period. |

All actions call `https://api.selldone.com`.

## Where it fits

The GPT is one more client of the Selldone API, next to the dashboard, the storefront and the SDKs. It acts on behalf of a shop owner through OAuth, similar to a custom admin tool built with the [Backoffice SDK](https://github.com/selldone/backoffice-sdk).

<p align="center">
  <a href="https://github.com/selldone#ecosystem"><img src="https://raw.githubusercontent.com/selldone/.github/main/profile/assets/selldone-ecosystem.jpg" alt="Selldone open-source ecosystem" width="100%"></a>
</p>

## Related projects

- [backoffice-sdk](https://github.com/selldone/backoffice-sdk) — Admin API client for custom dashboards and integrations ([wiki](https://github.com/selldone/backoffice-sdk/wiki)).
- [core](https://github.com/selldone/core) — Shared models, types and enums.
- [erp](https://github.com/selldone/erp) — Connect ERP software to Selldone shops.
- [storefront-sdk](https://github.com/selldone/storefront-sdk) — Customer-facing API client ([wiki](https://github.com/selldone/storefront-sdk/wiki)).
- [All Selldone repositories](https://github.com/selldone)

## Next steps

- [Getting Started](Getting-Started)
- [Create Your GPT](Create-Your-GPT)
- [Repository README](https://github.com/selldone/gpt#readme)
