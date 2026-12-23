*All functions on one page, with links to their articles.*

## Receiving mail

| Function | Article |
| --- | --- |
| SMTP server with STARTTLS or implicit TLS and optional sign-in | [SMTP server](SMTP-server), [SMTP authentication](SMTP-authentication), [TLS for mail servers](TLS-for-mail-servers) |
| Several listeners on different ports and addresses | [Listeners](Listeners) |
| Mailboxes with routing by recipient, header, source or account | [Mailbox routing](Mailbox-routing) |
| JavaScript expressions that accept, refuse, delay or slow down mail | [Validation expressions](Validation-expressions) |
| Record of every SMTP conversation | [SMTP sessions](SMTP-sessions) |

## Working with mail

| Function | Article |
| --- | --- |
| Message list with sorting, paging and live updates | [Message list](Message-list) |
| Message view with HTML, text, source, headers and parts | [Read a message](Read-a-message) |
| Preview on phone and tablet sizes, dark and light colours, zoom | [Read a message](Read-a-message#preview-toolbar) |
| HTML compatibility and validation checks | [Analyse the HTML](Analyse-the-HTML-of-a-message) |
| Search and field filters | [Search messages](Search-and-filter-messages) |
| Personal folders, read state and mail rules | [Folders](Folders), [Mail rules](Mail-rules) |
| Import, sharing and export (EML, MSG, CSV, XLSX, PDF, PST) | [Import](Import-messages), [Share](Share-an-imported-message), [Export](Export-messages) |
| Reading over IMAP and POP3 | [IMAP server](IMAP-server), [POP3 server](POP3-server) |
| Sending, replying and relaying under rules | [Compose and reply](Compose-and-reply), [Relay rules](Relay-rules) |

## Administration

| Function | Article |
| --- | --- |
| Accounts, groups and permissions | [Users](Users), [User groups](User-groups) |
| Access rules that decide who sees which mail | [Access rules](Access-rules) |
| Passkeys and Microsoft Entra ID sign-in | [Require passkeys](Require-passkeys), [Microsoft Entra ID](Microsoft-Entra-ID) |
| TLS certificate and HTTPS | [TLS certificate](TLS-certificate), [HTTPS for the panel](HTTPS-for-the-panel) |
| Audit log, read log, server log and log files for a SIEM | [Audit log](Audit-log), [Read log](Read-log), [Log files](Log-files) |
| Diagnostics and retention | [Diagnostics](Diagnostics-screen), [Retention](Retention) |
| Own name and logo | [Branding](Branding-own-name-and-logo) |

## Integration

REST API with tokens, built-in [API browser](API-browser), [health check](Health-check) for Docker and monitoring, and [output of messages to standard output](Write-messages-to-standard-output) for build pipelines.

## What is not included

- No password sign-in without an account, no self-registration and no password reset by e-mail.
- No scripts or plug-ins except the JavaScript expressions of the SMTP server.
- No webhooks: other systems read new mail by polling the API.
- One TLS certificate for all listeners.

## Related articles

- [What is Huherko FakeSMTP](What-is-Huherko-FakeSMTP): A mail server for development and testing that captures messages instead of delivering them.
- [How it works](How-it-works): The parts of the program and the way of a message from the sender to the reader.
