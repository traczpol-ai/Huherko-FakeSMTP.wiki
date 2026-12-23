*The complete conversation of every client, also of failed ones.*

| | |
| --- | --- |
| **Where** | Monitoring, Sessions |
| **Who can use it** | Administrator |
| **Depends on** | nothing |

Look here first when an application says that it cannot send mail.

## Step by step

1. Open **Monitoring**, **Sessions**.
2. Choose a session. The right side shows every command and every answer.
3. A warning sign means that the session ended with an error or has warnings.
4. **Open** saves or shows the log as text.

## Options and defaults

| Element | Meaning |
| --- | --- |
| days, From - To | period; by default the last day |
| Refresh | loads the list again |
| Delete | deletes the chosen session |
| Clear (x) | deletes all sessions, not the messages |

| Setting | Default | Meaning |
| --- | --- | --- |
| `ServerOptions:NumberOfSessionsToKeep` | 100 | older sessions are deleted |

## Example

The application reports "sender refused". The session shows:

```
MAIL FROM:<app>
501 The from address must have the form user@domain
```

The sender address in the application has no domain.

## Problems and fixes

| Problem | Fix |
| --- | --- |
| No session at all | the client did not reach the server: wrong port, address or firewall |
| The session ends right after the start | the client expected TLS or did not; compare the [TLS mode](TLS-for-mail-servers) |
| Old sessions are missing | raise the number of sessions to keep |

## Limitations

Only SMTP is recorded, not IMAP and POP3. Finished sessions can also be written to [log files](Log-files), without the conversation.

## Security

A session contains the content of the messages of all users, so only administrators see it.

## Related articles

- [SMTP server](SMTP-server): Ports, limits, start and stop, and how to send a test message.
- [Server log](Server-log): What the program reports about itself; filter by level, source and time.
- [Troubleshooting](Troubleshooting): Step-by-step help for the most frequent problems.
- [Error messages](Error-messages): SMTP answers, messages of the panel and exit codes with their meaning.
