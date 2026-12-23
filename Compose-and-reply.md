*Write a new message or answer one; only for administrators and only through relay rules.*

| | |
| --- | --- |
| **Where** | tab Messages, Compose; open message, Reply |
| **Who can use it** | Administrator |
| **Depends on** | relay switched on and a matching Forward rule |

## Step by step

1. Press **Compose**, or open a message and press **Reply** or **Reply All**.
2. Check **From**, type the recipients, separated by commas, and the subject.
3. Write the text and add attachments with **Choose Files**.
4. Press **Send**.

## Options and defaults

| Field | Meaning |
| --- | --- |
| From | sender; a reply uses the address to which the message came |
| To, CC, BCC | a reply uses `Reply-To`, or the sender if there is none; Reply All adds the other recipients |
| Deliver to all recipients | on: the message goes to To, CC and BCC. Off: you choose the addresses that really get it, while the header shows all |
| Attachments | several files |

A reply quotes the original text.

## Example

A colleague should see the answer of a support address: open the message, press **Reply**, switch off "Deliver to all recipients" and type only the address of the colleague.

## Problems and fixes

| Problem | Fix |
| --- | --- |
| The buttons are grey | [relay](Relay-send-mail-out-of-the-server) is off |
| "Blocked by relay rules" with addresses | each of them needs a Forward rule with the scope Manual or Both |
| "Envelope sender is missing or invalid" | type a complete sender address |
| The message does not arrive | the target server refused it; read the [server log](Server-log) |

## Limitations

- Users without administrator rights cannot send from the panel. A program can send mail **into** the server over [SMTP](SMTP-server).
- There are no drafts and no signatures. The folder Drafts exists for mail programs.

## Security

The server checks the relay rules for every address, so nobody can get around them with a manual message. Sending is recorded in the [audit log](Audit-log).

## Related articles

- [Relay: send mail out of the server](Relay-send-mail-out-of-the-server): The switch that allows outgoing mail, and how it works together with the relay rules.
- [Relay rules](Relay-rules): Decide which messages leave, through which server, with which login and sender.
- [Relay stored messages](Relay-stored-messages): Send a captured message on to its recipients or to another address.
- [API: messages](API-messages): Endpoints to list, search, read, mark, move, delete, send, import and share messages.
