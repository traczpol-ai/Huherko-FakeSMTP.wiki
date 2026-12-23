*New mail appears without a reload; what to do when the connection is lost.*

| | |
| --- | --- |
| **Where** | header, message list, folder tree, sessions |
| **Who can use it** | every signed-in account |
| **Depends on** | an open page |

The panel keeps a connection to the server (SignalR). New messages, counters, sessions and changes of settings appear by themselves.

## Step by step

1. Leave the page open. New messages appear at the top of the list if it is sorted by date.
2. If the connection is lost, a button with the state appears in the header. The page connects again by itself.
3. Click the button to connect at once. Then use **Refresh** if something is missing.

## Options and defaults

There is nothing to configure. The server checks the rights of every open connection every 20 seconds.

## Example

Two people have access to the same message. When a message arrives, both lists show it. When one person marks it as read, the other list does not change, because the read state is personal.

## Problems and fixes

| Problem | Fix |
| --- | --- |
| The page says "Connecting" all the time | a reverse proxy does not pass WebSockets on; allow the upgrade for `/hubs/` |
| It worked and stops after some hours | the session ended: sign in again |

## Limitations

- The API has no webhooks. A script asks for new mail with [`GET /api/messages/new`](API-messages#read).

## Security

A user gets events only for messages inside the own access rules. Events about sessions and logs go only to administrators. Connections from other web sites are refused.

## Related articles

- [Message list](Message-list): Columns, toolbar, sorting, paging, selection and the right-click menu.
- [HTTPS for the panel](HTTPS-for-the-panel): Encrypt the web panel and the API, directly or behind a proxy.
- [Appearance and personal options](Appearance-and-personal-options): Dark mode, light themes, page size, automatic opening and notifications.
