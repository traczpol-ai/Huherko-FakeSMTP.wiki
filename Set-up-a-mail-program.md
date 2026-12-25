*Values for Outlook, Thunderbird and other programs, also with a passkey.*

| | |
| --- | --- |
| **Where** | your mail program |
| **Who can use it** | every account |
| **Depends on** | the IMAP or POP3 server is switched on |
| **Not verified** | The protocols are tested automatically with standard libraries. Outlook and Thunderbird were not tested by the project. |

Ask your administrator for the name of the server, the ports and the encryption.

## Step by step

### Thunderbird

1. Open Account Settings, Account Actions, **Add Mail Account**.
2. Type a name, any e-mail address and your password and choose **Configure manually**.
3. Incoming: IMAP, server, port 143 or 993, the encryption from your administrator, authentication **Normal password**, user name = your login.
4. Outgoing: the same server, port 25, without authentication.
5. Press **Done**.

### Outlook

1. Choose **Add Account**, type any address and then the manual set-up with **IMAP**.
2. Incoming: server, port, encryption, your login and password.
3. Outgoing: the same server and port 25.

## Options and defaults

IMAP and POP3 use **STARTTLS** unless your administrator changed it.

| Protocol | Port without TLS | STARTTLS | Implicit TLS |
| --- | --- | --- | --- |
| IMAP | 143 | 143 | 993 |
| POP3 | 110 | 110 | 995 |
| SMTP | 25 | 25 or 587 | 465 |

Which of them exist is decided by the administrator. The user name is your **login**, not an e-mail address (unless your login is one).

## Example

An account that needs a [passkey](Passkeys) signs in with OAuth2: method **XOAUTH2**, user name `alice`, access token = an [API token](API-tokens) `fakesmtp_...`. A mail program that offers only the OAuth2 page of a provider cannot do this; use a program or script that accepts a ready token.

## Problems and fixes

| Problem | Fix |
| --- | --- |
| Connection refused | the protocol is off, the port is wrong, or the firewall blocks it |
| Login fails | change a temporary password in the panel first; wait 5 minutes after five failures |
| "A secure connection is required, use STARTTLS first" (POP3: `STLS`) | the program does not encrypt: choose STARTTLS |
| Certificate warning | the server uses a self-signed certificate; the administrator can [install a real one](TLS-certificate) |
| Sent mail does not arrive outside | this server captures mail; it does not deliver it |

## Limitations

Mail that you send with the program becomes a captured message. It is visible to you only if an access rule matches it.

## Security

Do not accept a certificate warning on a network that you do not trust.

## Related articles

- [IMAP server](IMAP-server): Read captured mail with a mail program; folders and flags are the same as in the panel.
- [POP3 server](POP3-server): Download the messages of your Inbox with simple tools.
- [SMTP server](SMTP-server): Ports, limits, start and stop, and how to send a test message.
- [Passkeys](Passkeys): Register a passkey, sign in with it, and what mail programs need.
- [API tokens](API-tokens): Create and revoke tokens for scripts, build pipelines and mail programs.
