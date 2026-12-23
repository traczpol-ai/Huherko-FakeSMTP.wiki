*Mark messages; what is personal and which permission it needs.*

| | |
| --- | --- |
| **Where** | envelope buttons and right-click menu |
| **Who can use it** | permission "Can mark messages as read" |
| **Depends on** | nothing |

The read state is personal: if you mark a message as read, it stays unread for the others.

## Step by step

1. Choose a message or tick several.
2. Press the open envelope (read) or the closed envelope (unread).
3. The double tick marks all messages of the mailbox as read.

A message that stays open for about two seconds becomes read by itself.

## Options and defaults

| Mark | Set by |
| --- | --- |
| Read | you, a [mail rule](Mail-rules), a mail program over IMAP |
| Important (flag) | a mail rule, a mail program over IMAP |
| Category | a mail rule |

New messages are unread, not important and have no category.

## Example

A mail rule marks reports of the night as read, so that the number next to the Inbox shows only messages that need attention.

## Problems and fixes

| Problem | Fix |
| --- | --- |
| The buttons are grey | ask an administrator for the permission |
| A message becomes read by itself | it was open for two seconds; mark it as unread again |

## Limitations

The panel has no button for the flag and the category. They appear as columns of an [export](Export-formats#columns-of-csv-and-xlsx) and as flags over IMAP.

## Security

The read mark is not a proof that somebody read a message. The [read log](Read-log) records who opened it.

## Related articles

- [Message list](Message-list): Columns, toolbar, sorting, paging, selection and the right-click menu.
- [Mail rules](Mail-rules): File, mark or remove your own mail automatically when it arrives.
- [Users](Users): Create accounts, give permissions, reset passwords, unlock and delete.
- [IMAP server](IMAP-server): Read captured mail with a mail program; folders and flags are the same as in the panel.
