*Dark mode, light themes, page size, automatic opening and notifications.*

| | |
| --- | --- |
| **Where** | sun or moon in the header; Settings, User Settings |
| **Who can use it** | everybody; the tab User Settings only for administrators |
| **Depends on** | nothing |

These options belong to your browser, not to the server. Another browser or another person keeps its own values.

## Step by step

1. Click the sun or the moon in the header to change between light and dark.
2. An administrator finds the other options in Settings, **User Settings**.
3. Press **Save**. The page changes at once.

## Options and defaults

| Option | Values | Default | Setting on the server |
| --- | --- | --- | --- |
| Page size | number of messages on a page | 30 | `ClientOptions:PageSize` |
| Auto view new messages as they arrive | on, off | off | `ClientOptions:AutoViewNewMessages` |
| Dark mode | Follow system, Dark, Light | Follow system | `ClientOptions:DarkMode` |
| Light theme | Cream, White | Cream | none, browser only |
| Invert message preview colours in dark mode | on, off | on | `ClientOptions:InvertPreviewInDarkMode` |

The server settings are only the starting values for a new browser. A value that was saved in the browser wins.

**Auto view new messages** opens every new message by itself. It is useful on a screen that only watches the mail of a test run.

## Desktop notifications

The browser can show a notification when new mail arrives. It asks for your permission; you can change the answer in the settings of the browser. A click on the notification opens the newest message.

## Example

To give every new browser a page size of 100, set the environment variable `ClientOptions__PageSize=100` and restart the server.

## Problems and fixes

| Problem | Fix |
| --- | --- |
| Colours in the message look wrong in dark mode | switch off **Invert colours** above the message, or choose **Light** in the [preview](Read-a-message#preview-toolbar) |
| The option is lost after some time | the browser deletes its site data, for example in a private window |
| No notifications | allow them for this address; most browsers permit them only over HTTPS or on `localhost` |

## Limitations

- A user without administrator rights changes only the theme and the switch "Invert colours"; the other values come from the server.
- The language of the program is English only.

## Security

The options are in the local storage of the browser and contain no messages or passwords.

## Related articles

- [Settings dialog](Settings-dialog): Every tab of the Settings, what is set there and which article explains it.
- [Read a message](Read-a-message): View, attachments, source, headers and parts; preview for phones, tablets and dark mode.
- [Branding: own name and logo](Branding-own-name-and-logo): Give this instance its own name and logo.
- [Message list](Message-list): Columns, toolbar, sorting, paging, selection and the right-click menu.
