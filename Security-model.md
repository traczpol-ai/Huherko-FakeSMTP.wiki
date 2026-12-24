*Roles, permissions and what is protected how. Read this first.*

## Two roles

| | User | Administrator |
| --- | --- | --- |
| Messages | only those that the [access rules](Access-rules) allow | all |
| Folders, mail rules, API tokens | own | own |
| Sending out of the server | no | yes, through [relay rules](Relay-rules) |
| Settings, accounts, logs | no | yes |

A new user sees nothing until an administrator creates a rule.

## Three questions for every request

1. **Who is it?** Password, [passkey](Passkeys), [Microsoft Entra ID](Microsoft-Entra-ID) or [API token](API-tokens). Only the login page, the health check and the branding are open without a sign-in.
2. **Which messages?** The access rules of the user and of all active groups. The same filter works in the panel, search, counters, live updates, API, exports, IMAP and POP3.
3. **Which actions?** Permissions:

| Permission | Allows |
| --- | --- |
| Can mark messages as read | read and unread marks |
| Can delete messages | [deleting from the server](Delete-messages) for everybody |
| Can see all recipients (incl. BCC) | hidden recipients |
| `EXPORT_...` | [export](Export-permissions) in one format |

A message outside the scope answers "not found", exactly as if it did not exist.

## What is stored how

| Data | Protection |
| --- | --- |
| Passwords of accounts | hash only |
| API tokens | SHA-256 hash; the value is shown once |
| Passkeys | public key only |
| Relay passwords | readable in the database, never shown in the panel or the API |
| Entra client secrets | only in the configuration, never in the database |
| Keys of the session cookies | encrypted: on Windows by the system, elsewhere with a [certificate](Other-settings#session-keys-on-linux) outside the data directory |
| Messages, TLS key | not encrypted; protected by the rights of the [data directory](Data-directory) |

## Not covered

- SMTP accepts mail from everybody in the network by default. See [SMTP authentication](SMTP-authentication).
- A person who can read the data directory can read all messages.
- One server cannot be divided into several independent areas; administrators see everything.

## Related articles

- [Users](Users): Create accounts, give permissions, reset passwords, unlock and delete.
- [Access rules](Access-rules): Decide which messages a user sees, by recipient, sender, IP address or listener.
- [Panel protection](Panel-protection): Content security policy, rate limits, request forgery protection and headers.
- [Security checklist](Security-checklist): What to check before other people use the server.
- [API authentication](API-authentication): API tokens, browser sessions, and what a token cannot do.
