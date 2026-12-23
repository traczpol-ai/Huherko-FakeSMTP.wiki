*The parts of the program and the way of a message from the sender to the reader.*

Everything runs in **one process**: the SMTP, IMAP and POP3 servers, the web panel, the REST API and the background jobs. The data is in one SQLite database file. No other service is needed.

## The way of a message

1. A program connects to an SMTP listener and sends a message.
2. The server checks limits, sign-in (when required) and the [validation expressions](Validation-expressions).
3. The message is stored in the database. Only then the sender gets `250`.
4. [Mailbox routing](Mailbox-routing) decides in which mailbox the copy for each recipient is kept.
5. [Access rules](Access-rules) decide which users see it. Administrators see everything.
6. The [mail rules](Mail-rules) of each of those users file it in their own folders.
7. If relay is on, the [relay rules](Relay-rules) decide in the background whether a copy leaves the server.
8. The open panels of those users update without a reload.

## Two questions, two mechanisms

| Question | Decided by | Set in |
| --- | --- | --- |
| Where is the message kept? | mailbox | Settings, **Mailboxes** |
| Who may see it? | access rules, user groups, sharing | **Access**, Users or User groups |

A mailbox gives nobody access, and an access rule does not move a message.

## Parts

| Part | Task | Article |
| --- | --- | --- |
| SMTP server | receives mail | [SMTP server](SMTP-server) |
| IMAP and POP3 servers | give mail programs access to the same messages | [Mail programs](Set-up-a-mail-program) |
| Web panel | user interface in the browser, including this Wiki | [The screen at a glance](The-screen-at-a-glance) |
| REST API | the same functions for scripts; the panel uses it too | [API overview](API-overview) |
| Database | messages, accounts, rules, listeners and logs | [Data directory](Data-directory) |
| Background jobs | retention, exports, relay, log files | [Retention](Retention) |

## Related articles

- [How a message is processed](How-a-message-is-processed): From the connection to the stored message; what the sender can rely on.
- [Project structure](Project-structure): Folders of the source code and what belongs where.
- [Access rules](Access-rules): Decide which messages a user sees, by recipient, sender, IP address or listener.
- [Mailbox routing](Mailbox-routing): Keep messages in separate mailboxes by recipient, header, source or account.
