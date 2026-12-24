*Settings files, environment variables, command line, and which one wins.*

## Order

A later source replaces an earlier one.

| Order | Source | Use it for |
| --- | --- | --- |
| 1 | `appsettings.json` next to the program | defaults; an update replaces this file, so do not edit it |
| 2 | `appsettings.json` in the [data directory](Data-directory) | your settings; the panel saves here |
| 3 | environment variables | Docker, secrets |
| 4 | [command line](Command-line) | tests, fixed values |

A setting from 3 or 4 is locked in the [Settings dialog](Settings-dialog).

Accounts, access rules, relay rules, additional listeners, Entra tenants, templates and logs are not in these files. They are in the database.

## Settings file

```json
{
  "ServerOptions": {
    "Port": 2525,
    "HostName": "mail-test.example",
    "MaxMessageSize": 10485760
  },
  "RelayOptions": {
    "Enabled": false
  }
}
```

Write only the values that you change. The program reads the file again when it changes. The web addresses (`Urls`), `BasePath`, `Database` and the POP3 port need a restart.

## Environment variables

Two underscores separate the levels. A list has a number for each entry.

```bash
ServerOptions__Port=2525
ServerOptions__Mailboxes__0__Name=Sales
ServerOptions__Mailboxes__0__Recipients=*@sales.example.com
RelayOptions__Enabled=false
Entra__Tenants__0__ClientSecret=REPLACE_WITH_THE_SECRET
```

## Lock the settings

| Option | Effect |
| --- | --- |
| `ServerOptions:LockSettings`, `--locksettings` | the panel shows the settings but does not save them |
| `--nousersettings` | the file in the data directory is ignored and the panel cannot save |

## Check the result

Start with `--debugsettings` to print the values. Or open [Diagnostics](Diagnostics-screen) and the Settings dialog.

> [!WARNING]
> `--debugsettings` is meant for a short check. Do not publish its output.

## Related articles

- [Server settings](Server-settings): Every option of ServerOptions with default, command line argument and meaning.
- [Other settings](Other-settings): Options for the browser, desktop app, relay, passkeys, session keys and Entra ID.
- [Command line](Command-line): Commands and arguments of the program Huherko.FakeSmtp.
- [Data directory](Data-directory): Where the program stores its data, what each file is and who may read it.
- [Settings dialog](Settings-dialog): Every tab of the Settings, what is set there and which article explains it.
