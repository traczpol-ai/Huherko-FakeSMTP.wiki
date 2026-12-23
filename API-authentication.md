*API tokens, browser sessions, and what a token cannot do.*

## Scripts use a token

```bash
curl -H "Authorization: Bearer $TOKEN" http://127.0.0.1:5000/api/messages/counts
```

A token has the role, permissions and access rules of its owner. Create it in the user menu, see [API tokens](API-tokens).

Good practice: one account for each script, with the role User and only the necessary access rules.

## Without sign-in

Only these are open: `/api/health`, `/api/branding`, the sign-in endpoints, and `/setup` until the first administrator exists.

## What a token cannot do

These areas accept only the browser session of the panel and answer `403` to a token:

- accounts, user groups, access rules, object groups, export permissions
- relay rules, Entra ID, branding, passkey settings
- API tokens and the change of a password

A token of an administrator **can** change server settings, listeners and the TLS certificate and can read the logs. Protect it like a password.

## Browser session

The panel uses the cookie `fakesmtp.auth`. It is valid for 8 hours after the last use.

- By default the API accepts this cookie only from the panel itself. A script with a copied cookie gets `401` (`ServerOptions:RequireApiTokenForExternalClients`).
- Requests that change something also need the header `X-XSRF-TOKEN` with the value of the cookie `XSRF-TOKEN`. Without it the answer is `400`. A token does not need this header.

## Mail protocols

A token also works as the OAuth2 access token (`XOAUTH2`) for SMTP, IMAP and POP3, see [Set up a mail program](Set-up-a-mail-program#example).

## Limits

By default 1200 requests in a minute for each account and 600 for each address without sign-in, see [Panel protection](Panel-protection).

## Related articles

- [API tokens](API-tokens): Create and revoke tokens for scripts, build pipelines and mail programs.
- [API overview](API-overview): Base address, formats, paging, errors and first calls of the REST API.
- [Panel protection](Panel-protection): Content security policy, rate limits, request forgery protection and headers.
- [Manage API tokens](Manage-API-tokens): Length and lifetime of tokens, list of all tokens, revoke them.
