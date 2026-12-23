*Header, tabs, message list and message view, and where every function is.*

![Message list with the folder tree](images/messages.png)

## Header

From left to right:

| Element | Meaning |
| --- | --- |
| Logo or name | opens the start page of this instance; an administrator can [replace it](Branding-own-name-and-logo) |
| Version | the installed version |
| Sun or moon | switches between the light and the dark theme |
| Connection button | visible only while the live connection is lost; click it to connect again |
| SMTP server status | "SMTP server listening on port ..." or the reason why it does not run; an administrator stops and starts the server with a click |
| **External relay: ON / OFF** | administrators only; opens Settings. Red means that mail may leave the server |
| Gear | administrators only; opens [Settings](Settings-dialog) |
| Three dots | the [user menu](Menus-and-addresses#user-menu) |

## Tabs

| Tab | Visible to | Content |
| --- | --- | --- |
| **Messages** | everybody | [message list](Message-list) on the left, [selected message](Read-a-message) on the right |
| **Access** | administrators | [Users](Users), [User groups](User-groups), [Object groups](Object-groups) |
| **Monitoring** | administrators | [Sessions](SMTP-sessions), [Server Log](Server-log), [Audit](Audit-log), [Read log](Read-log), [Diagnostics](Diagnostics-screen) |
| **Wiki** | everybody | this documentation |
| **API browser** | everybody | [tool to try the REST API](API-browser) |

Drag the border between the list and the message to change the widths. The browser remembers the position.

## What a user and an administrator see

A person with the role User sees only messages inside the [access rules](Access-rules) and has no menus for administration. A button that is missing or grey usually means a missing permission; [Users](Users#permissions) explains them.

## Related articles

- [Menus and addresses](Menus-and-addresses): Every entry of the user menu and the administrator menus, and the address of each page.
- [Message list](Message-list): Columns, toolbar, sorting, paging, selection and the right-click menu.
- [Read a message](Read-a-message): View, attachments, source, headers and parts; preview for phones, tablets and dark mode.
- [Settings dialog](Settings-dialog): Every tab of the Settings, what is set there and which article explains it.
