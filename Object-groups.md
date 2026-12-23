*Named lists of e-mail addresses, domains or IP addresses for rules.*

| | |
| --- | --- |
| **Where** | Access, Object groups |
| **Who can use it** | Administrator |
| **Depends on** | nothing |

Write a list once and use it in many rules. A change of the list works in all of them.

## Step by step

1. Open **Access**, **Object groups** and create a group.
2. Type a name without spaces, for example `staff`, and choose the kind.
3. Type one entry on each line and press **Save**.
4. Use it in a rule: `RECIPIENT_EMAIL = $staff`.

## Options and defaults

| Kind | Entries | Use in access rules | Use in relay rules |
| --- | --- | --- | --- |
| E-mail | addresses | `RECIPIENT_EMAIL`, `ENVELOPE_SENDER`, `HEADER_FROM` | `SENDER_EMAIL`, `RECIPIENT_EMAIL` |
| Domain | domains | `SENDER_DOMAIN` | `SENDER_DOMAIN`, `RECIPIENT_DOMAIN` |
| IP | addresses and networks | `SOURCE_IP`, `SOURCE_IP_SUBNET` | `SOURCE_IP`, `RELAY_IP` |

| Limit | Value |
| --- | --- |
| Groups | 500 |
| Entries of a group | 5000 |
| Name | 100 characters |
| Description | 500 characters |

## Example

The group `office` of the kind IP with `10.0.0.0/8` and `192.0.2.10`, and the rule `SOURCE_IP = $office`.

## Problems and fixes

| Problem | Fix |
| --- | --- |
| "The group is used by ... access rule(s)" | remove it from the rules before you rename or delete it |
| An entry is refused | the message shows the line, for example a duplicate or a wrong address |

## Limitations

The kind cannot be changed later. A group cannot contain another group.

## Security

Changes are recorded as `acl_object.created`, `acl_object.updated` and `acl_object.deleted`.

## Related articles

- [Access rules](Access-rules): Decide which messages a user sees, by recipient, sender, IP address or listener.
- [Access expressions](Access-expressions): Combine access rules with AND, OR and brackets, and test them.
- [Relay rules](Relay-rules): Decide which messages leave, through which server, with which login and sender.
