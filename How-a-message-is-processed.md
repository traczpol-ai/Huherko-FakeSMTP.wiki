*From the connection to the stored message; what the sender can rely on.*

## The conversation

1. The client connects. Over the limit it gets `421`.
2. `EHLO` or `HELO`. If the client starts TLS, it has to greet again.
3. `AUTH`, if the client signs in.
4. `MAIL FROM` with the **envelope sender**. An empty sender (`<>`) is allowed.
5. `RCPT TO` for each **envelope recipient**. The [recipient expression](Validation-expressions) can refuse one.
6. `DATA` and the content. Only a dot on its own line ends it.
7. The message expression can refuse the message.
8. The message is stored. After that the client gets `250 Mail accepted`.

If the connection breaks before step 8, nothing is stored. If it breaks after the answer `250`, the message is safe, even if the computer fails.

## Envelope and header

An SMTP message has two sets of addresses. The panel shows both.

| | Envelope | Header |
| --- | --- | --- |
| Comes from | `MAIL FROM`, `RCPT TO` | `From`, `To`, `Cc` lines in the content |
| Decides about | mailbox, access rules for recipients | what a mail program shows |
| Hidden recipients (BCC) | yes | normally not |

A person without the permission "Can see all recipients" sees from the envelope only the addresses that are also in the header, and the own ones. See [Users](Users#permissions).

## Storage

- The content is stored byte by byte as it was received. **Source** and **Download** give the same bytes.
- Subject, sender, text and attachments are decoded for the list, the search and the view: base64, quoted-printable, encoded words and Unicode, including Polish letters.
- A message with a broken structure is stored too. The view then shows "Message parse error".
- Each recipient belongs to one [mailbox](Mailbox-routing). A message for three recipients of the same mailbox is stored once.
- A client that sends the same message twice gets two messages. The server does not look for duplicates.

## After the storage

Retention by number, the mail rules of the users and the automatic relay run in the background. A slow relay server does not hold up the next message.

## Order and speed

Messages are written one after another by one queue. Many connections at the same time are possible; they share this queue.

## Related articles

- [How it works](How-it-works): The parts of the program and the way of a message from the sender to the reader.
- [Mailbox routing](Mailbox-routing): Keep messages in separate mailboxes by recipient, header, source or account.
- [SMTP sessions](SMTP-sessions): The complete conversation of every client, also of failed ones.
- [Validation expressions](Validation-expressions): JavaScript expressions that accept, refuse, delay or slow down SMTP clients.
- [Read a message](Read-a-message): View, attachments, source, headers and parts; preview for phones, tablets and dark mode.
