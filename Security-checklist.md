*What to check before other people use the server.*

## Network

- [HTTPS for the panel](HTTPS-for-the-panel) is on, or the panel is open only on this computer.
- The firewall allows the mail ports only for the networks that need them.
- The server is **not** reachable from the internet.

## Accounts

- There are two administrators with long passwords.
- Each person has an own account, and leavers are disabled.
- Local users need a [passkey](Require-passkeys) or sign in with [Entra ID](Microsoft-Entra-ID).
- Each script has its own account with the role User and an own [token](API-tokens).

## Mail

- IMAP and POP3 are off if nobody uses them; otherwise their [encryption](TLS-for-mail-servers) stays on.
- [Relay](Relay-send-mail-out-of-the-server) is off, or its rules name exact recipients.
- "Allow Any Credentials" is off if only known applications may send.

## Data

- [Retention](Retention) is set, so that test data do not stay forever.
- A [backup](Backup-and-restore) exists, is protected, and you have tried a restore.
- Only the service account can read the [data directory](Data-directory).

## Control

- [Diagnostics](Diagnostics-screen) shows no warning.
- Somebody looks at the [audit log](Audit-log), or it goes to a [log system](Log-files).
- The program is [updated](Update) regularly.

## Settings that must stay off

| Setting | Why |
| --- | --- |
| `DisableMessageSanitisation` | a received message could attack an administrator |
| `ImapAllowAnonymous`, `Pop3AllowAnonymous` | everybody could read the default mailbox |
| `RecreateDb` | all data are deleted at the next start |
| `ContentSecurityPolicyMode` = `Off` | removes a protection of the panel |

## Related articles

- [Security model](Security-model): Roles, permissions and what is protected how. Read this first.
- [HTTPS for the panel](HTTPS-for-the-panel): Encrypt the web panel and the API, directly or behind a proxy.
- [TLS for mail servers](TLS-for-mail-servers): STARTTLS and implicit TLS for SMTP, IMAP and POP3.
- [Backup and restore](Backup-and-restore): Save the data directory, restore it and move to another computer.
