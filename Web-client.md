*Structure of the Vue application, routes, API clients and tests.*

Folder `Huherko.FakeSmtp/ClientApp`.

| File or folder | Content |
| --- | --- |
| `src/main.ts` | start, theme, icons |
| `src/router.ts` | addresses, for example `#/messages`, `#/wiki/...` |
| `src/components` | screens and dialogs |
| `src/components/home` | frame with header and menus |
| `src/components/utils` | logic without the user interface, easy to test |
| `src/ApiClient` | one class for each controller |
| `src/HubConnectionManager.ts` | live updates |
| `src/AccountState.ts` | signed-in account and its rights |
| `src/wiki` | [this Wiki](Write-for-this-Wiki) |
| `public` | files that are copied as they are, for example pictures |
| `tests` | tests with the test runner of Node.js |

## Rules

- The panel works with an enforced Content Security Policy: no inline scripts, no `eval`, nothing from other servers.
- Text from messages is shown as text, or as HTML that the server cleaned, inside the sandbox frame.
- The tests in `tests` run without installed packages. A module that they import may import only other files with the ending `.ts`.
- Use Element Plus and the existing icons instead of a new library.

## Commands

```bash
cd Huherko.FakeSmtp/ClientApp
npm ci
npm run lint
npm test
npm run build
```

## Related articles

- [Project structure](Project-structure): Folders of the source code and what belongs where.
- [Build](Build): Tools, commands and output for the program, Docker, the MSI and the desktop app.
- [Extend the program](Extend-the-program): What to change for a new setting, endpoint, event, table or article.
- [Write for this Wiki](Write-for-this-Wiki): Files, front matter, Markdown, pictures and the automatic checks.
