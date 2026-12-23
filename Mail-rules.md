*File, mark or remove your own mail automatically when it arrives.*

| | |
| --- | --- |
| **Where** | tab Messages, button Rules |
| **Who can use it** | everybody, for the own mail |
| **Depends on** | nothing |

Mail rules change only your own view. To send mail to other addresses an administrator uses [relay rules](Relay-rules).

## Step by step

1. Press **Rules** and then **New rule**. Or right-click a message and choose **Create rule from message...**.
2. Type a name and choose **all conditions** or **any condition**.
3. Add conditions: field, operator and value.
4. Add actions.
5. Press **Test on my mail**. The window shows how many of your latest messages match. Nothing is changed.
6. Press **Save**. The rule works for new mail.
7. To use it for older mail press the play button in the list.

## Options and defaults

| Part | Values | Limit |
| --- | --- | --- |
| Field | Sender, Sender domain, Recipient, Subject, Body | 10 conditions |
| Operator | contains, equals, starts with, ends with | |
| Value | text without regard to upper and lower case | 500 characters |
| Action | Move to folder, Copy to folder, Mark as read, Mark as important, Assign category, Delete (from my mailbox only) | 10 actions |
| Stop processing more rules | the rules below are skipped | off |
| Enabled | | on |

Rules run from top to bottom; change the order with the arrows. You can have up to 100 rules. A category has up to 50 characters and no comma.

## Example

| Part | Value |
| --- | --- |
| Name | Build robots |
| Condition | Sender domain equals `build.example.com` |
| Actions | Move to folder `Projects/Alpha`, Mark as read |
| Stop processing more rules | on |

## Problems and fixes

| Problem | Fix |
| --- | --- |
| The rule does nothing | it is disabled, or an earlier rule stops the processing |
| A warning about the folder | the folder was deleted: choose another one |
| "Move to folder and delete cannot be combined in one rule." | use one of the two actions |
| Old messages did not move | run the rule with the play button |

## Limitations

The test and the run on existing mail look at your 2000 latest messages.

## Security

A rule cannot show you a message that the access rules do not allow. The condition "Recipient" does not reveal hidden recipients.

## Related articles

- [Folders](Folders): Create your own folders, move and copy messages, drag and drop.
- [Read, unread and important](Read-unread-and-important): Mark messages; what is personal and which permission it needs.
- [Relay rules](Relay-rules): Decide which messages leave, through which server, with which login and sender.
- [API: folders, mail rules and exports](API-folders-mail-rules-and-exports): Endpoints for your own folders and mail rules, and for export jobs and templates.
