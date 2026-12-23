*Deleted Items, removing from your view, and deleting from the server for everybody.*

| | |
| --- | --- |
| **Where** | Delete, Delete from server, Clear |
| **Who can use it** | everybody in the own view; "Can delete messages" for the server |
| **Depends on** | nothing |

There are two different ways to delete.

| | Delete | Delete from server |
| --- | --- | --- |
| Effect | only in your view | for **all** users |
| Undo | yes, from Deleted Items | no |
| Permission | none | Can delete messages |

## Step by step

### Delete in your view

1. Choose the messages and press **Delete**. They move to Deleted Items.
2. To bring one back open Deleted Items, right-click it and choose **Restore**.
3. **Delete** inside Deleted Items removes the message from your view for good. Others still see it.

### Delete from the server

1. Choose the messages and press **Delete from server**.
2. Confirm. The messages are gone for everybody.

**Clear (x)** in the toolbar deletes all messages of the mailbox that you may see, for everybody.

## Options and defaults

Old messages can be deleted automatically, see [Retention](Retention). By default nothing is deleted.

## Example

A tester finished a test run and wants to hide 200 messages without disturbing the colleagues: search, tick all, **Delete**.

## Problems and fixes

| Problem | Fix |
| --- | --- |
| "Delete from server" is missing | you do not have the permission |
| The message is still visible to a colleague | you deleted it only in your view |
| A deleted message has to come back | only a [backup](Backup-and-restore) has it if it was deleted from the server |

## Limitations

- A person with whom an imported message was [shared](Share-an-imported-message) cannot delete it from the server.
- Deleted Items is not emptied automatically.

## Security

Deleting from the server is recorded in the [audit log](Audit-log) as `message.deleted` or `message.deleted_all`.

## Related articles

- [Folders](Folders): Create your own folders, move and copy messages, drag and drop.
- [Retention](Retention): Delete old messages, logs and exports automatically by age, number or size.
- [Users](Users): Create accounts, give permissions, reset passwords, unlock and delete.
- [POP3 server](POP3-server): Download the messages of your Inbox with simple tools.
