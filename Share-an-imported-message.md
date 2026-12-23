*Give other people access to a message that you imported, and take it back.*

| | |
| --- | --- |
| **Where** | open message, Share... |
| **Who can use it** | the person who imported the message, and administrators |
| **Depends on** | an imported message |

## Step by step

1. Open the imported message and press **Share...**.
2. Choose users or user groups and press **Give access**. They see the message at once.
3. To end the access press **Revoke** next to the name.

## Options and defaults

The person who imported the message is the owner and always has access. At first nobody else has it, except the administrators.

## Example

Give the group "Testers" access for the time of an investigation and revoke it afterwards. Members who join the group later see the message as well.

## Problems and fixes

| Problem | Fix |
| --- | --- |
| The window says that the message cannot be managed | it arrived over SMTP, or somebody else imported it |
| The person is not in the list | the account is disabled or has access already |

## Limitations

- Mail received over SMTP cannot be shared this way; an administrator changes the [access rules](Access-rules).
- People with access cannot share it further.

## Security

Revoking works at once in the panel, the API, IMAP, POP3 and exports. A copy that somebody downloaded stays with that person. Events: `message.shared`, `message.share_revoked`.

## Related articles

- [Import messages](Import-messages): Bring EML and MSG files into the server and choose who sees them.
- [Access rules](Access-rules): Decide which messages a user sees, by recipient, sender, IP address or listener.
- [User groups](User-groups): Give permissions, access rules and export rights to several users at once.
