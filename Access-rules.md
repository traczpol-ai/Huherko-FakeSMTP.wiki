*Decide which messages a user sees, by recipient, sender, IP address or listener.*

| | |
| --- | --- |
| **Where** | Access, Users or User groups, Access rules |
| **Who can use it** | Administrator |
| **Depends on** | an account with the role User |

Rules only **give** access. There is no rule that forbids something. A user sees a message if at least one own rule or one rule of a group matches.

![Access rules](images/access-rules.png)

## Step by step

1. Open **Access**, **Users** and press **Access rules** in the row of the user.
2. Press **Add rule**, choose the type and type the value.
3. Add more rules if necessary. One matching rule is enough (OR).
4. Look at the **preview** below: it shows how many messages the user would see and the newest ones.
5. Press **Save rules**.

For conditions with AND open the [expression editor](Access-expressions).

## Options and defaults

| Type | Compared with | Example |
| --- | --- | --- |
| `RECIPIENT_EMAIL` | a recipient of the envelope, also hidden | `alice@example.com` |
| `ENVELOPE_SENDER` | sender of the envelope (`MAIL FROM`) | `robot@build.example.com` |
| `HEADER_FROM` | address in the `From` header | `shop@example.com` |
| `SENDER_DOMAIN` | domain of the envelope sender or of `From` | `example.com` |
| `SOURCE_IP` | address of the sending computer | `10.0.0.12` |
| `SOURCE_IP_SUBNET` | network of the sending computer | `10.20.0.0/16` |
| `SMTP_LISTENER` | port, or address and port, of the arrival | `2526`, `10.0.0.5:2526` |

A value matches completely; there are no wildcards. `example.com` does not include `mail.example.com`. Instead of a value write `$name` for an [object group](Object-groups).

| Limit | Value |
| --- | --- |
| Rules of one user | 200 |
| Groups of conditions | 50, nested up to 4 levels |

## Preview

The preview uses the same filter as the real access, also for rules that are not saved yet. Use it after every change.

## Example

Each team gets its own port: create a [listener](Listeners) on port 2526 and give the group of the team the rule `SMTP_LISTENER = 2526`. The applications of the team only need the new port.

## Problems and fixes

| Problem | Fix |
| --- | --- |
| The preview is empty | check the exact value in the details of a message; subdomains need their own rule |
| "The address has host bits set; the subnet is ..." | use the network address that the message shows |
| "Another administrator changed the rules in the meantime." | press **Reload** and repeat the change |
| The table cannot be edited | the rules use AND: use the expression editor |
| Imported messages do not match | they have no envelope and no address; the person who imported them can [share](Share-an-imported-message) them |

## Limitations

- No exceptions ("all except").
- No rules for subject or content.
- Administrators always see everything.

## Security

The changed rules work with the next request, also for messages that are already stored. `HEADER_FROM` and `SENDER_DOMAIN` come from the sender and can be forged; `SOURCE_IP` and `SMTP_LISTENER` cannot be chosen by the content of a message. The change is recorded as `acl.rules.replaced`.

## Related articles

- [Access expressions](Access-expressions): Combine access rules with AND, OR and brackets, and test them.
- [Object groups](Object-groups): Named lists of e-mail addresses, domains or IP addresses for rules.
- [User groups](User-groups): Give permissions, access rules and export rights to several users at once.
- [Listeners](Listeners): Open more ports and addresses for SMTP, IMAP and POP3.
- [Users](Users): Create accounts, give permissions, reset passwords, unlock and delete.
