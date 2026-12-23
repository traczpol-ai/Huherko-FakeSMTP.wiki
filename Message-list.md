*Columns, toolbar, sorting, paging, selection and the right-click menu.*

| | |
| --- | --- |
| **Where** | tab Messages, left side |
| **Who can use it** | everybody, for the messages of the own access rules |
| **Depends on** | nothing |

![Message list](images/messages.png)

## Step by step

1. Open **Messages**. An administrator chooses a mailbox above the list.
2. Click a folder on the left.
3. Click a message to open it on the right.
4. Right-click a message for all actions.

To work with several messages, tick the boxes at the left. The buttons then show the number, for example "Delete (3)". The boxes exist for administrators and for users who may delete. A selection covers one page.

## Options and defaults

### Columns

| Column | Meaning |
| --- | --- |
| Received | date and time of the arrival |
| From, To, Subject | click the title to sort; bold recipients are those to whom this copy was delivered |
| Arrow | the message was relayed |
| Paper clip | the message has attachments |
| Orange triangle | the message has warnings |

Unread messages are bold. The newest message is first. Below the list you change the page and the page size.

### Toolbar

| Button | Action | Visible to |
| --- | --- | --- |
| Compose | [write a message](Compose-and-reply) | administrators |
| Export | [export messages](Export-messages) | everybody |
| Import | [import files](Import-messages) | everybody |
| Import to mailbox | [import into a mailbox](Import-messages#import-to-mailbox) | administrators |
| Delete | to Deleted Items, see [Delete messages](Delete-messages) | everybody |
| Move to | move or copy to a folder | everybody |
| Folders, Rules | [folders](Folders) and [mail rules](Mail-rules) | everybody |
| Delete from server | delete for all users | permission "Can delete messages" |
| Relay... | [send the message on](Relay-stored-messages) | administrators |
| Refresh | load the list again | everybody |
| Envelopes, double tick | mark as read, unread, all as read | permission "Can mark messages as read" |
| Clear (x) | delete **all** messages of the mailbox for everybody | permission "Can delete messages" |
| Search, Filters | [search](Search-and-filter-messages) | everybody |

### Right-click menu

| Entry | Action |
| --- | --- |
| Open | shows the message |
| Mark as read, Mark as unread | grey without the permission |
| Move to, Copy to | one of your folders |
| Archive | moves to your folder Archive |
| Delete, Restore | to Deleted Items and back to the Inbox |
| Download EML, Download MSG | several messages come as a ZIP file |
| Export... | opens the export for these messages |
| Create rule from message... | starts a mail rule with sender or subject filled in |
| Details | sender, recipients, date, state, folder and id |

## Example

To archive all messages of a finished test: search for the name of the test, tick the box in the title line, right-click a message and choose **Archive**.

## Problems and fixes

| Problem | Fix |
| --- | --- |
| The list is empty | no access rule matches; ask an administrator to check the [preview](Access-rules#preview) |
| A new message is missing | it is on the first page, or a mail rule moved it; check the counters of the folders |
| There are no boxes | you do not have the permission "Can delete messages"; use the right-click menu |

## Limitations

A selection does not go over several pages. For large amounts use [Export](Export-messages) with a folder or a search as the scope.

## Security

The list contains only messages that you may see. A foreign message behaves as if it did not exist, also in the search and in the API.

## Related articles

- [Read a message](Read-a-message): View, attachments, source, headers and parts; preview for phones, tablets and dark mode.
- [Search and filter messages](Search-and-filter-messages): Search box and field filters, for example by date, sender, IP address or listener.
- [Folders](Folders): Create your own folders, move and copy messages, drag and drop.
- [Read, unread and important](Read-unread-and-important): Mark messages; what is personal and which permission it needs.
- [Delete messages](Delete-messages): Deleted Items, removing from your view, and deleting from the server for everybody.
- [Export messages](Export-messages): The export wizard step by step, templates and limits.
