*Short answers with links to the details.*

## General

### Does the server deliver mail to real people?

No. It keeps every message. Only an administrator can switch on the [relay](Relay-send-mail-out-of-the-server), and only messages that match a [relay rule](Relay-rules) leave.

### Is it free?

Yes. The licence is BSD 3-Clause.

### Is it a replacement for a real mail server?

No. It has no spam filter, no delivery queue for the internet and no real mailboxes for your domain.

### How does it differ from smtp4dev?

It is a fork with accounts, access rules, groups, relay rules, exports, audit and a Windows installer. See [Capabilities](What-it-can-do).

## Receive

### Which address do I use as the recipient?

Any address. The domain does not have to exist.

### Why does my application get "connection refused"?

Usually the port is wrong or another program uses it. Follow [Troubleshooting](Troubleshooting#a-message-does-not-arrive).

### Can I use a port other than 25?

Yes, for example 2525. See [SMTP server](SMTP-server#change-the-port).

### Can I test errors?

Yes. [Expressions](Validation-expressions#example) refuse, delay or break connections.

### How long are messages kept?

Forever, until you set a [retention](Retention).

## Accounts

### Why does a new user see nothing?

The user needs [access rules](Access-rules).

### I forgot the password of the only administrator.

Run `--reset-admin-password` on the server, see [Command line](Command-line#commands).

### Can people sign in with Microsoft?

Yes, with [Microsoft Entra ID](Microsoft-Entra-ID).

### Is there multi-factor authentication?

Yes, with [passkeys](Passkeys) for local users, or through Microsoft.

## Panel

### How do I open the panel from another computer?

Set the address and use HTTPS, see [HTTPS for the panel](HTTPS-for-the-panel).

### Why are images missing in a message?

Images from the internet are blocked. Images inside the message are shown.

### Does the panel work on a phone?

Yes, it adapts to narrow screens. Tables may scroll sideways.

### Can I have the panel in Polish?

No. The panel and this Wiki are in English. The search also understands many Polish words.

## Data

### Where are my messages?

In the file `database.db` of the [data directory](Data-directory).

### What happens when I uninstall the program?

The Windows installer **deletes all data** unless you choose to keep them. See [Uninstall](Uninstall).

### Can I open an export in Outlook?

MSG and PST files are made for it, but the project has not tested them in Outlook. See [Export formats](Export-formats).

### Can several servers share one database?

No. Each server needs its own data directory.

## Automation

### How do I check a message in a test?

Create an [API token](API-tokens) and use the example [Wait for a message](API-overview#wait-for-a-message-in-a-test).

### Can I run it in a build pipeline without accounts?

Yes: with `--delivertostdout` the program writes messages to standard output and can end by itself. See [Capture to standard output](Write-messages-to-standard-output).

## Related articles

- [Troubleshooting](Troubleshooting): Step-by-step help for the most frequent problems.
- [What is Huherko FakeSMTP](What-is-Huherko-FakeSMTP): A mail server for development and testing that captures messages instead of delivering them.
- [What it can do](What-it-can-do): All functions on one page, with links to their articles.
