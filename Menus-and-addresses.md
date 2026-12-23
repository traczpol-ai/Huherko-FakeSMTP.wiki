*Every entry of the user menu and the administrator menus, and the address of each page.*

## User menu

The round button with three dots in the header.

| Entry | What it does |
| --- | --- |
| API (Swagger) | opens the Swagger page of the REST API in a new tab |
| API browser | opens the [API browser](API-browser) |
| Wiki | opens this documentation |
| Help | opens the documentation of the project on GitHub (needs internet access) |
| Report a problem | opens the issue list of the project on GitHub (needs internet access) |
| About | version, licence and the origin of the program |
| Change password | [change your password](Change-your-password) |
| Passkeys | [your passkeys](Passkeys); not for administrators |
| API tokens | [your tokens](API-tokens) |
| Sign out | ends your session on the server |

![About dialog, here on the sign-in page](images/about.png)

## Administrator menus

Point at **Access** or **Monitoring**, or click it, and choose an entry. The name of the open page is shown next to the menu, for example *Monitoring: Audit*.

![Menu Access](images/menu-access.png)

![Menu Monitoring](images/menu-monitoring.png)

## Addresses

Every page has its own address, so you can bookmark it or send it to a colleague. The receiver has to sign in and needs the rights for the page.

| Address | Page |
| --- | --- |
| `#/messages` | Messages |
| `#/users`, `#/user-groups`, `#/object-groups` | Access |
| `#/sessions`, `#/serverlog`, `#/audit`, `#/message-reads`, `#/diagnostics` | Monitoring |
| `#/listeners`, `#/tls-certificate`, `#/entra`, `#/branding`, `#/export-access`, `#/api-tokens`, `#/passkeys`, `#/relay-rules` | Settings, opened on that tab |
| `#/wiki`, `#/wiki/<article>?section=<heading>` | Wiki |
| `#/api-browser` | API browser |
| `/setup` | [first administrator](First-start-and-first-administrator), only while there is none |
| `/api` | Swagger |
| `/api/health` | [health check](Health-check), without sign-in |

If the panel is published under a path, for example with [`BasePath`](Server-settings#general), the path comes before these addresses.

## Related articles

- [The screen at a glance](The-screen-at-a-glance): Header, tabs, message list and message view, and where every function is.
- [Settings dialog](Settings-dialog): Every tab of the Settings, what is set there and which article explains it.
- [Use this Wiki](Use-this-Wiki): Search, menu, links from the program and addresses of articles.
