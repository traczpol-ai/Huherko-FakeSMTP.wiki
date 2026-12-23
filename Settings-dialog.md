*Every tab of the Settings, what is set there and which article explains it.*

| | |
| --- | --- |
| **Where** | gear button in the header |
| **Who can use it** | Administrator |
| **Depends on** | a writable data directory |

All settings of the server are in one dialog. The groups are on the left; on a narrow screen they are in a list at the top.

![Settings dialog](images/settings-sidebar.png)

## Tabs

| Group | Tab | Content | Article |
| --- | --- | --- | --- |
| General | General | name, network access, limits, HTML checks | [Server settings](Server-settings#general) |
| General | User Settings | page size and theme of **your** browser | [Appearance](Appearance-and-personal-options) |
| General | Desktop | only in the Windows desktop app | [Desktop app](Desktop-app-for-Windows) |
| General | Branding | name and logo | [Branding](Branding-own-name-and-logo) |
| General | Retention | deletion of old messages and log entries | [Retention](Retention) |
| General | Log files | logs for Wazuh and other systems | [Log files](Log-files) |
| Mail servers | SMTP Server | port, TLS, sign-in, expressions | [SMTP server](SMTP-server) |
| Mail servers | IMAP Server | port and TLS | [IMAP server](IMAP-server) |
| Mail servers | POP3 Server | port and TLS | [POP3 server](POP3-server) |
| Mail servers | Listeners | more ports and addresses | [Listeners](Listeners) |
| Mail servers | TLS certificate | certificate and HTTPS for the panel | [TLS certificate](TLS-certificate) |
| Routing and relay | Mailboxes | where messages are kept | [Mailbox routing](Mailbox-routing) |
| Routing and relay | Message Relay | switch for outgoing mail | [Relay](Relay-send-mail-out-of-the-server) |
| Routing and relay | Relay rules | what may leave and through which server | [Relay rules](Relay-rules) |
| Security and identity | Passkeys | passkey for all local users | [Require passkeys](Require-passkeys) |
| Security and identity | Entra ID | Microsoft sign-in | [Microsoft Entra ID](Microsoft-Entra-ID) |
| Security and identity | API tokens | length, lifetime and list of all tokens | [Manage API tokens](Manage-API-tokens) |
| Security and identity | Export access | who may export in which format | [Export permissions](Export-permissions) |

## Step by step

1. Click the gear in the header and choose a tab.
2. Change the values.
3. Press **Save** at the bottom. The tabs Listeners, TLS certificate, Entra ID, Branding, Export access, Passkeys, API tokens and Relay rules have their own buttons and save separately.
4. The new values work at once. The mail servers restart if their settings changed.

## Options and defaults

A field with the hint "Locked" gets its value from an environment variable or the command line and cannot be changed here. Every field, its default and its name in the settings file are in [Server settings](Server-settings).

## Example

To limit messages to 10 MB: **General**, "Max message size in MB", `10`, **Save**. The SMTP server then announces `SIZE 10485760` and refuses larger messages with `552`.

## Problems and fixes

| Problem | Fix |
| --- | --- |
| All fields are grey | the settings are locked with `LockSettings` or `--nousersettings`, or the data directory is read-only |
| One field is grey | it is set by an environment variable or an argument: change it there |
| Saving fails with "The settings could not be saved" | the service account cannot write in the [data directory](Data-directory) |
| The dialog shows an old value | reload the page: another administrator may have changed it |

## Limitations

- Ports of the web panel, the database and several security options are not in the dialog; set them in the [settings file](Where-settings-come-from).
- A restart of the SMTP server cuts connections that are open at that moment.

## Security

Every save is in the [audit log](Audit-log) as `settings.updated`, with old and new values. Secrets appear only as "changed".

## Related articles

- [Where settings come from](Where-settings-come-from): Settings files, environment variables, command line, and which one wins.
- [Server settings](Server-settings): Every option of ServerOptions with default, command line argument and meaning.
- [Listeners](Listeners): Open more ports and addresses for SMTP, IMAP and POP3.
- [Relay rules](Relay-rules): Decide which messages leave, through which server, with which login and sender.
