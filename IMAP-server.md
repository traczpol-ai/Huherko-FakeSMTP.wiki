*Read captured mail with a mail program; folders and flags are the same as in the panel.*

| | |
| --- | --- |
| **Where** | Settings, IMAP Server |
| **Who can use it** | every account reads its own mail; only an administrator changes the server |
| **Depends on** | an account with a permanent password, or an API token |

IMAP keeps the messages on the server. Read marks and folders are the same in the mail program and in the panel.

## Step by step

1. An administrator opens Settings, **IMAP Server**, sets port and TLS mode and presses **Save**.
2. Each person adds the account in the [mail program](Set-up-a-mail-program).
3. The folders of the panel appear: Inbox, Drafts, Sent Items, Deleted Items, Junk Email, Archive and the own folders.

## Options and defaults

| Option | Default | Setting |
| --- | --- | --- |
| Port, empty = off | 143; off in the Windows installer | `ServerOptions:ImapPort` |
| TLS mode | STARTTLS | `ServerOptions:ImapTlsMode` |
| Require Secure Connection | on; matters only with a TLS mode | `ServerOptions:ImapSecureConnectionRequired` |
| Anonymous access | off | `ServerOptions:ImapAllowAnonymous`, not in the panel |

| Action in the mail program | Effect |
| --- | --- |
| Mark as read | only for you; needs the permission "Can mark messages as read" |
| Flag | only for you |
| Delete and expunge | moves the message to Deleted Items; there it disappears from your view |
| Move, copy, create a folder | works in your own folders |

## Example

```bash
openssl s_client -quiet -crlf -connect mail-test.example:143 -starttls imap
a1 LOGIN alice "correct horse battery staple"
a2 SELECT INBOX
a3 LOGOUT
```

## Problems and fixes

| Problem | Fix |
| --- | --- |
| Login fails | wrong password, locked or disabled account, temporary password, or a [passkey](Passkeys) is required: use an API token with OAuth2 |
| `NO [PRIVACYREQUIRED] A secure connection is required, use STARTTLS first.` | the listener demands encryption: set the mail program to STARTTLS |
| The Inbox is empty | no access rule matches, or your mail rules moved the messages |
| All messages are downloaded again | the access rules or the permission for hidden recipients changed |

## Limitations

- Administrators see the mailbox set as their **Default mailbox** instead of personal folders of all mail.
- Changed access rules apply to the next command. A disabled account stays connected but sees nothing.

## Security

The connection is encrypted by default. Only an administrator can turn that off and has to [accept the risk](TLS-for-mail-servers): without TLS the password travels in readable form. Reading over IMAP is recorded in the [read log](Read-log).

## Related articles

- [Set up a mail program](Set-up-a-mail-program): Values for Outlook, Thunderbird and other programs, also with a passkey.
- [POP3 server](POP3-server): Download the messages of your Inbox with simple tools.
- [TLS for mail servers](TLS-for-mail-servers): STARTTLS and implicit TLS for SMTP, IMAP and POP3.
- [Folders](Folders): Create your own folders, move and copy messages, drag and drop.
- [Listeners](Listeners): Open more ports and addresses for SMTP, IMAP and POP3.
