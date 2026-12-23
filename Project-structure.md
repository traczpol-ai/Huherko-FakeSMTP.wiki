*Folders of the source code and what belongs where.*

Source code: `https://github.com/traczpol-ai/huherko-fakesmtp`. The project is a fork of smtp4dev (BSD 3-Clause licence).

| Folder | Content |
| --- | --- |
| `Huherko.FakeSmtp` | the program: ASP.NET Core, .NET 11 |
| `Huherko.FakeSmtp/ClientApp` | the web panel: Vue 3, TypeScript, Vite, Element Plus |
| `Huherko.FakeSmtp.Desktop` | window for Windows |
| `Huherko.FakeSmtp.Tests` | unit, integration and browser tests (xUnit) |
| `smtpserver` | SMTP library |
| `imapserver` | IMAP and POP3 library (LumiSoft) |
| `tools/qa` | black-box tests of the running program (pytest) |
| `tools/security`, `tools/stage8`, `tools/audit6`, `tools/audit11` | security tests |
| `tools/diagnostics` | [diagnostics export](Anonymised-diagnostics-export) |
| `deploy/windows` | PowerShell scripts and the MSI installer |
| `deploy/wazuh` | rules and agent configuration for Wazuh |
| `docs` | notes for developers and operators |
| `docs/customization/ARCHITECTURE-DECISIONS.md` | why something is built the way it is (ADR) |
| `.github/workflows` | [checks and releases](Continuous-integration) |

Inside `Huherko.FakeSmtp`:

| Folder | Content |
| --- | --- |
| `Controllers` | REST endpoints |
| `ApiModel` | objects of the API |
| `Server` | all functions, one folder for each area |
| `Data`, `DbModel`, `Migrations` | database (Entity Framework Core, SQLite) |
| `Hubs` | live updates (SignalR) |
| `Service` | Windows service |
| `TUI` | terminal interface |
| `appsettings.json` | all settings with explanations |

## Related articles

- [Server components](Server-components): Classes and folders behind each function, and the way of a message through them.
- [Web client](Web-client): Structure of the Vue application, routes, API clients and tests.
- [Build](Build): Tools, commands and output for the program, Docker, the MSI and the desktop app.
- [How it works](How-it-works): The parts of the program and the way of a message from the sender to the reader.
