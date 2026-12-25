*State of the servers, database, storage, retention and log files, with warnings.*

| | |
| --- | --- |
| **Where** | Monitoring, Diagnostics |
| **Who can use it** | Administrator |
| **Depends on** | nothing |

Open this page first when something does not work. It contains no passwords, tokens or messages.

![Diagnostics](images/diagnostics.png)

## Step by step

1. Open **Monitoring**, **Diagnostics**.
2. Read the warnings at the top. "No problems detected" means that no check found anything.
3. Look at **Listeners**: every server that you need has to be running.
4. After a crash or a restore press **Check database**.

## Options and defaults

| Section | Content |
| --- | --- |
| Application | version, runtime, uptime, memory, servers, state of the relay |
| Database and data | location, file size, last migration, number of messages, users, rules and sessions |
| Retention | schedule, last run, storage limit |
| Audit log | number of entries, oldest and newest, failed sign-ins in 24 hours, write failures |
| Log files | state, folder, format, written and lost events, last error |
| Listeners | address, TLS, state, last error |

| Button | Effect |
| --- | --- |
| Refresh | reads the values again |
| Run retention now | deletes at once what the [retention](Retention) allows to delete |
| Check database | quick check of the SQLite file; changes nothing |

## Example

After a change of ports the row IMAP shows `Failed` with "AddressAlreadyInUse": another program has the port. Choose another one in Settings, **IMAP Server**.

## Problems and fixes

| Warning | Fix |
| --- | --- |
| External relay and delivery are enabled | correct if you want it; otherwise [switch relay off](Relay-send-mail-out-of-the-server) |
| Relay is enabled, but no relay rules are defined | add [rules](Relay-rules) or switch it off |
| IMAP or POP3 accepts passwords without TLS | an administrator turned the encryption off: switch on [TLS](TLS-for-mail-servers) or limit the address |
| Anonymous access is enabled | switch off `ImapAllowAnonymous` or `Pop3AllowAnonymous` |
| Audit log retention is disabled | set a number of days |
| Message storage exceeds the configured limit | raise it or delete the oldest messages |
| Passwords in the `Users` list | [import the users](Users#import-old-smtp-users) |
| Log files cannot be written | check the folder and its rights |

## Limitations

The page shows one moment and draws no history. For a permanent supervision use the [health check](Health-check).

## Security

The page shows paths and addresses of the server, so do not publish a picture of it.

## Related articles

- [Troubleshooting](Troubleshooting): Step-by-step help for the most frequent problems.
- [Health check](Health-check): Address for monitoring systems, load balancers and Docker.
- [Retention](Retention): Delete old messages, logs and exports automatically by age, number or size.
- [Log files](Log-files): Write all logs to files for Wazuh, Splunk, Elastic, Graylog, Sentinel or QRadar.
- [Anonymised diagnostics export](Anonymised-diagnostics-export): Script that collects logs and state without names, addresses and secrets.
