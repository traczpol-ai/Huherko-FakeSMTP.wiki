*Commands and arguments of the program Huherko.FakeSmtp.*

`Huherko.FakeSmtp --help` prints the complete list.

## How to write arguments

| Kind | Form | Example |
| --- | --- | --- |
| Value | `--name=value` | `--smtpport=2525` |
| Switch on | `--name` or `--name+` | `--disableipv6` |
| Switch off | `--name-` | `--allowremoteconnections-` |
| Empty | `--name=""` | `--imapport=""` switches IMAP off |

An unknown argument stops the program with an explanation. The names are case-sensitive: write them exactly as here, `--smtpport` and not `--SMTPPort`.

## Commands

These do one task and end.

| Command | Task |
| --- | --- |
| `--help` | list of the arguments |
| `--bootstrap-admin` with `--admin-user=NAME` | creates the [first administrator](First-start-and-first-administrator) |
| `--reset-admin-password` with `--admin-user=NAME` | new password for an administrator who is locked out |
| `--deployment-info` | listeners, addresses and state as JSON, without secrets |
| `--install-service`, `--uninstall-service` | registers or removes a simple Windows service; the [scripts](Install-on-Windows-from-the-zip-package) and the [MSI](Install-on-Windows-with-the-MSI) do more |

Both administrator commands read the password twice from standard input. A password as an argument is refused. `--bootstrap-admin` with `--generate-password` reads nothing and saves a [one-time password](First-start-and-first-administrator#one-time-password) in a file.

```bash
Huherko.FakeSmtp --reset-admin-password --admin-user=admin --baseappdatapath=/var/lib/fakesmtp
```

Use the same data directory as the service. The service may keep running.

| Exit code | Meaning |
| --- | --- |
| 0 | done |
| 1 | invalid data, for example a weak password |
| 2 | there is an administrator already (`--bootstrap-admin`) |
| 64 | wrong usage |

## Arguments for the program

| Argument | Meaning |
| --- | --- |
| `--baseappdatapath=` | [data directory](Data-directory) |
| `--installpath=` | folder with `wwwroot` and the program files |
| `--nousersettings` | ignores the settings file in the data directory |
| `--debugsettings` | prints the settings at the start |
| `--service` | set by the Windows service manager |
| `--tui` | [terminal interface](Terminal-user-interface) |

All arguments that belong to a setting are listed with it in [Server settings](Server-settings) and [Other settings](Other-settings#relay).

## Examples

A server for one test run that leaves nothing behind:

```bash
Huherko.FakeSmtp --db="" --smtpport=2525 --imapport="" --pop3port="" --urls=http://127.0.0.1:8025
```

Two servers on one computer need different ports and data directories:

```bash
Huherko.FakeSmtp --baseappdatapath=/srv/fakesmtp-b --smtpport=2526 --imapport=1144 --pop3port=1111 --urls=http://127.0.0.1:5001
```

> [!WARNING]
> Other users of the computer can see arguments. Pass passwords as environment variables or through the settings file.

## Related articles

- [Where settings come from](Where-settings-come-from): Settings files, environment variables, command line, and which one wins.
- [Server settings](Server-settings): Every option of ServerOptions with default, command line argument and meaning.
- [First start and first administrator](First-start-and-first-administrator): Create the administrator, sign in and do the first configuration.
- [Terminal user interface](Terminal-user-interface): Read messages and sessions in a text window on the server.
