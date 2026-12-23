*View, attachments, source, headers and parts; preview for phones, tablets and dark mode.*

| | |
| --- | --- |
| **Where** | tab Messages, right side |
| **Who can use it** | everybody, for the messages of the own access rules |
| **Depends on** | nothing |

## Step by step

1. Click a message in the list.
2. Read it in the tab **View**. If it has HTML and text, choose between **HTML** and **Plain text**.
3. Click the name of an attachment to open or save it.
4. Click a line such as "To" to see a long list of addresses completely.
5. Use **Download** for an `.eml` file or **MSG** for an Outlook file.

## Options and defaults

### Tabs

| Tab | Content |
| --- | --- |
| View | the message as a mail program shows it, with the attachments |
| Analysis | [compatibility and validation of the HTML](Analyse-the-HTML-of-a-message), with the number of warnings |
| Source | the whole source as readable text |
| Headers | all header lines |
| Parts | the MIME structure as a tree; each part has Preview, Headers, Source and Source (Encoded) |

Images and PDF files have a preview in **Parts**.

### Preview toolbar

| Element | Values | Default |
| --- | --- | --- |
| Device | "Fill" and the sizes of many phones and tablets; type to search | Fill |
| Remember device | keeps the device for other messages until you sign out | off |
| Colours | **Auto** follows the theme, **Light**, **Dark** | Auto |
| Rotate | portrait or landscape, for a device | portrait |
| Zoom | 50%, 75%, 100%, 125%, 150% | 100% |

"Colours inverted" means that the message has no dark mode of its own and the program inverted its colours. In the dark theme the switch **Invert colours** above the message turns this off.

### Buttons

| Button | Action | Visible to |
| --- | --- | --- |
| Reply, Reply All | [answer](Compose-and-reply) | administrators, with relay on |
| Relay... | [send on](Relay-stored-messages) | administrators, with relay on |
| Download, MSG | save the message | everybody |
| Share... | [choose who sees an imported message](Share-an-imported-message) | everybody; works for the person who imported it |

## Example

Check a newsletter on a phone: choose "Apple iPhone 16", tick **Remember device**, set the colours to **Dark** and open the next messages one after another.

## Problems and fixes

| Problem | Fix |
| --- | --- |
| Images from the internet are missing | they are blocked on purpose, so that the sender learns nothing about you |
| "Message HTML was sanitized for display" | scripts, frames, forms or remote content were removed. An administrator can show the original for this one message with **Disable (DANGER!)** |
| "Message parse error" | the sender wrote a broken MIME structure; look at **Source** |
| Colours look strange in dark mode | choose **Light** in the preview |
| "Not previewable" | download the part |

## Limitations

- The preview uses your browser. Real mail programs may show the message differently, so also look at [Analysis](Analyse-the-HTML-of-a-message).
- The sizes of the devices are the size of the page area, without the frame of the phone.

## Security

HTML is cleaned on the server and shown in a frame without scripts and without access to the panel. Links open in a new tab after a click. Opening a message is recorded in the [read log](Read-log).

## Related articles

- [Analyse the HTML of a message](Analyse-the-HTML-of-a-message): Which mail programs support the HTML and CSS, and which markup errors it has.
- [Message list](Message-list): Columns, toolbar, sorting, paging, selection and the right-click menu.
- [Compose and reply](Compose-and-reply): Write a new message or answer one; only for administrators and only through relay rules.
- [Share an imported message](Share-an-imported-message): Give other people access to a message that you imported, and take it back.
- [Appearance and personal options](Appearance-and-personal-options): Dark mode, light themes, page size, automatic opening and notifications.
