*Bring EML and MSG files into the server and choose who sees them.*

| | |
| --- | --- |
| **Where** | tab Messages, Import |
| **Who can use it** | everybody; "Import to mailbox" only for administrators |
| **Depends on** | files of the type .eml or .msg |

## Step by step

1. Press **Import** and choose one or more files.
2. If others should see the messages, choose users or user groups. Without a choice only you and the administrators see them.
3. Choose one of your folders. Without a choice the messages go to your Inbox.
4. Press **Import**. The window shows the result of every file. A broken file does not stop the others.

### Import to mailbox

An administrator can also press **Import to mailbox**. These `.eml` files go into the mailbox that is open, and the [access rules](Access-rules) decide who sees them, as for received mail.

## Options and defaults

| Limit | Value |
| --- | --- |
| Size of a file | 25 MB |
| Files in one import | 100 |
| Users, groups | 200, 50 |

## Example

A customer sends an `.msg` file with a layout problem. Import it, share it with the group "Frontend" and look at the tab [Analysis](Analyse-the-HTML-of-a-message).

## Problems and fixes

| Problem | Fix |
| --- | --- |
| "The file is larger than 25 MB." | remove large attachments or send the message over SMTP |
| "Malformed MIME message. No headers found" | the file is not an e-mail; save it again from the mail program |
| A colleague does not see it | [share](Share-an-imported-message) the message |

## Limitations

- An imported message has no envelope and no sending computer. Access rules for envelope, IP address or listener do not match it.
- Hidden recipients (`Bcc`) are removed at the import.
- Import does not start the relay.

## Security

The import is recorded as `message.imported`. An imported file can pretend any sender, so do not use it as evidence.

## Related articles

- [Share an imported message](Share-an-imported-message): Give other people access to a message that you imported, and take it back.
- [Export messages](Export-messages): The export wizard step by step, templates and limits.
- [Access rules](Access-rules): Decide which messages a user sees, by recipient, sender, IP address or listener.
- [API: messages](API-messages): Endpoints to list, search, read, mark, move, delete, send, import and share messages.
