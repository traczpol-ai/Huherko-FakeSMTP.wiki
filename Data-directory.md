*Where the program stores its data, what each file is and who may read it.*

## Location

| Installation | Directory |
| --- | --- |
| MSI and `install-service.ps1` | `C:\ProgramData\HuherkoFakeSMTP` |
| Windows, started by hand | `%APPDATA%\HuherkoFakeSMTP` |
| Linux, started by hand | `~/.config/HuherkoFakeSMTP` (`XDG_CONFIG_HOME`) |
| Docker | the volume of the container, see [Docker](Run-with-Docker) |
| Any | the directory of `--baseappdatapath=` |

[Diagnostics](Diagnostics-screen) shows the directory in use.

## Content

| File or folder | Content |
| --- | --- |
| `database.db`, `database.db-wal`, `database.db-shm` | messages, accounts, rules, listeners, audit log and read log (SQLite) |
| `appsettings.json` | settings that the panel saves |
| `bootstrap-token.txt` | one-time token until the first administrator exists |
| `initial-admin-password.txt` | [one-time password](First-start-and-first-administrator#one-time-password) of the first administrator until it is changed |
| `tls` | certificate that was uploaded in the panel, with private key |
| `selfsigned-certificate.pfx`, `selfsigned-certificate.cer` | certificate that the program created |
| `session-keys` | Linux and macOS: keys of the session cookies, encrypted with a certificate that is stored elsewhere, see [Session keys](Other-settings#session-keys-on-linux) |
| `branding` | own name and logo |
| `exports` | finished exports, deleted after 24 hours |
| `logs` | [log files](Log-files), if switched on |
| `csp-reports.log` | blocked content of the panel, see [Panel protection](Panel-protection) |

## Access

The directory contains messages and private keys. Only the service account and the administrators of the computer need access; the installer and the script for the service set this. The logins and passwords of relay servers are in the database in readable form, because the program needs them to sign in.

## Move the directory

1. Stop the program.
2. Copy the whole directory.
3. Start it with `--baseappdatapath=` and the new path. With the MSI set the property `DATADIR`, see [MSI properties](MSI-properties-and-error-codes).

> [!WARNING]
> Do not put the database on a network share. SQLite needs a local disk.

## Related articles

- [Backup and restore](Backup-and-restore): Save the data directory, restore it and move to another computer.
- [Where settings come from](Where-settings-come-from): Settings files, environment variables, command line, and which one wins.
- [Log files](Log-files): Write all logs to files for Wazuh, Splunk, Elastic, Graylog, Sentinel or QRadar.
- [Uninstall](Uninstall): Remove the program; what happens to the data and how to keep it.
