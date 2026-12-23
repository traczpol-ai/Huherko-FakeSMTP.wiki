*Keep messages in separate mailboxes by recipient, header, source or account.*

| | |
| --- | --- |
| **Where** | Settings, Mailboxes |
| **Who can use it** | Administrator |
| **Depends on** | nothing |

A mailbox is a place where messages are kept. Without a configuration everything goes to the mailbox `Default`. A mailbox does **not** decide who sees a message; that is the task of the [access rules](Access-rules).

## Step by step

1. Open Settings, **Mailboxes** and add a mailbox.
2. Type a name, for example `Sales`, and the recipients, for example `*@sales.example.com`.
3. Add header or source filters if you need them.
4. Move it with the arrows. The first matching mailbox wins.
5. Press **Save**. New messages follow the rule; old ones stay where they are.

## Options and defaults

| Field | Meaning | Examples |
| --- | --- | --- |
| Name | several entries may have the same name | `Sales` |
| Recipients | list separated by commas; `*` as wildcard or a regular expression between slashes | `*@example.com, boss@*`, `/.*@(a\|b)\.example/` |
| Header filters | **all** have to match | `X-Application` = `billing` |
| Source filters | host name from EHLO or IP address; **all** have to match | `*.dev.example.com`, `192.168.*` |
| Authenticated users | accounts that signed in over SMTP; the mailbox has to be their default mailbox | `app1` |

The conditions of one entry are checked in this order: accounts, source, headers, recipients. All have to match. A recipient that matches no entry goes to `Default`.

**Deliver messages to sending user's default mailbox** (`ServerOptions:DeliverMessagesToUsersDefaultMailbox`, on by default): mail of a client that signed in goes to the **Default mailbox** of this account, see [Users](Users).

## Example

```json
{
  "ServerOptions": {
    "Mailboxes": [
      { "Name": "Billing", "Recipients": "*", "HeaderFilters": [ { "Header": "X-Application", "Pattern": "billing" } ] },
      { "Name": "Legacy", "Recipients": "*", "SourceFilters": [ { "Pattern": "*.legacy.example.com" } ] },
      { "Name": "Sales", "Recipients": "*@sales.example.com, sales@example.com" }
    ]
  }
}
```

On the command line: `--mailbox="Sales=*@sales.example.com"`. Repeat the option for more mailboxes.

A message to `sales@example.com` with the header `X-Application: billing` goes to Billing, because this entry comes first.

## Problems and fixes

| Problem | Fix |
| --- | --- |
| A mailbox stays empty | an earlier entry with `*` takes everything: move it down |
| A user does not see the mailbox | the user has no message in it that the access rules allow |
| A regular expression does not match | it needs slashes at both ends, and a comma would start a new pattern |

## Limitations

- Existing messages are not moved after a change.
- A mailbox cannot be given to a user directly. Use access rules for the addresses.

## Security

Headers and the EHLO name come from the sender and can be forged. Do not use them for a separation that has to be safe.

## Related articles

- [Access rules](Access-rules): Decide which messages a user sees, by recipient, sender, IP address or listener.
- [How a message is processed](How-a-message-is-processed): From the connection to the stored message; what the sender can rely on.
- [Message list](Message-list): Columns, toolbar, sorting, paging, selection and the right-click menu.
- [Write messages to standard output](Write-messages-to-standard-output): Print received messages for build pipelines and stop after a number of messages.
