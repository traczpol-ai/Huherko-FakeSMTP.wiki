*A mail server for development and testing that captures messages instead of delivering them.*

Huherko FakeSMTP is a mail server for development and testing. Your application sends mail to it as to any SMTP server. The message is **captured and stored, not delivered**, so nobody outside receives a test message by accident. People then read the captured mail in the browser, in a mail program or through the REST API.

It is based on the open source project [smtp4dev](https://github.com/rnwood/smtp4dev) and adds accounts, permissions and administration for a team that shares one server.

## What it is for

- See what an application really sends: headers, recipients, HTML, attachments and the SMTP conversation.
- Let several teams use one server, where each person sees only the mail meant for them.
- Test mail in an automated build through the [REST API](API-overview).
- Check how a program reacts to SMTP errors with [validation expressions](Validation-expressions).
- Send selected messages on to real mailboxes, under strict [relay rules](Relay-rules).

## What it is not

- It is not a production mail server. It does not deliver mail to the internet by itself, has no spam filter, no DKIM signing and no delivery queue with retries.
- It is not an archive. Use [backups](Backup-and-restore) if the captured mail matters to you.

## Who uses it

| Role | What the person does | Start here |
| --- | --- | --- |
| User | reads the mail that the access rules allow, sorts, exports and imports it | [The screen at a glance](The-screen-at-a-glance) |
| Administrator | manages accounts, access, servers, relay, certificates and logs | [First start](First-start-and-first-administrator) |
| Developer or tester | sends mail to the server and calls the API | [SMTP server](SMTP-server), [API overview](API-overview) |

> [!NOTE]
> By default nothing leaves the server. Outgoing mail needs two separate decisions of an administrator: relay switched on and a relay rule that matches the message.

## Related articles

- [What it can do](What-it-can-do): All functions on one page, with links to their articles.
- [How it works](How-it-works): The parts of the program and the way of a message from the sender to the reader.
- [First start and first administrator](First-start-and-first-administrator): Create the administrator, sign in and do the first configuration.
- [Security model](Security-model): Roles, permissions and what is protected how. Read this first.
