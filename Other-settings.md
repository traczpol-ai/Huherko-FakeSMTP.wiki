*Options for the browser, desktop app, relay, passkeys, session keys and Entra ID.*

## Browser defaults

Section `ClientOptions`. These are the values for browsers in which nobody has chosen anything yet. Each person can change them, see [Appearance](Appearance-and-personal-options).

| Setting | Default | Meaning |
| --- | --- | --- |
| `PageSize` | `30` | messages on one page |
| `AutoViewNewMessages` | `false` | opens a new message automatically |
| `DarkMode` | `follow` | `follow` (system), `dark` or `light` |
| `InvertPreviewInDarkMode` | `true` | dark preview of messages without own dark colours |

## Relay

Section `RelayOptions`.

| Setting | Default | Argument | Meaning |
| --- | --- | --- | --- |
| `Enabled` | `false` | `--relayenabled` | main switch for all outgoing mail, see [Relay](Relay-send-mail-out-of-the-server) |
| `CheckCertificateRevocation` | `true` | none | asks whether the certificate of the target server was revoked |
| `SslCipherSuitesPolicy` | empty | none | list of allowed TLS cipher suites; not on Windows |

These options belong to old versions. The server is now set in each [relay rule](Relay-rules).

| Setting | Argument | State |
| --- | --- | --- |
| `SmtpServer`, `SmtpPort`, `TlsMode`, `Login`, `Password`, `SenderAddress` | `--relaysmtpserver=`, `--relaysmtpport=`, `--relaytlsmode=`, `--relayusername=`, `--relaypassword=`, `--relaysenderaddress=` | **deprecated**: copied once into rules without a server |
| `AutomaticEmails`, `AutomaticEmailsString`, `AutomaticRelayExpression` | `--relayautomaticallyemails=` | **ignored** |

## Desktop app

Section `DesktopOptions`.

| Setting | Default | Meaning |
| --- | --- | --- |
| `MinimiseToTrayIcon` | `false` | see [Desktop app](Desktop-app-for-Windows) |

## Passkeys

| Setting | Default | Meaning |
| --- | --- | --- |
| `Passkeys:RpId` | host name of the address in the browser | domain to which passkeys belong |
| `Passkeys:Origins` | address in the browser | list of allowed addresses, for example `https://mail-test.example` |
| `Passkeys:RpName` | name of the instance | name that the browser shows |
| `Passkeys:RequireDeviceBound` | `true` | refuses passkeys that are copied to a cloud |

See [Require passkeys](Require-passkeys).

## Session keys on Linux

The program signs and encrypts the session cookies with keys that it stores in the folder `session-keys` of the [data directory](Data-directory). On Linux and macOS these keys are encrypted with a certificate. The program creates the certificate at the first start, so nothing has to be set. On Windows the system encrypts the keys and these settings are not used.

| Setting | Default | Meaning |
| --- | --- | --- |
| `SessionKeys:CertificateDirectory` | `~/.local/share/HuherkoFakeSMTP-keys`, in Docker `/fakesmtp-keys` | folder of the certificate that the program creates (`session-keys.pfx`); keep it outside the data directory |
| `SessionKeys:CertificatePath` | empty | own PFX file with an RSA private key instead of the created one |
| `SessionKeys:CertificatePassword` | empty | password of the own file; best as the environment variable `SessionKeys__CertificatePassword` |

- The certificate protects a copy of the data directory, for example a backup. It does not protect against somebody who can read all files of the service account.
- To replace the certificate, stop the program, delete `session-keys.pfx` or set another own file, and start it. The old keys are deleted and everybody signs in again. Accounts, passwords, API tokens and messages are not affected.
- The expiry date of the certificate has no effect. Do not use the certificate of the web panel: each renewal would end all sessions.
- With an own file that cannot be used the program does not start and names the reason. When the folder of the created certificate is not writable, the keys stay in memory, the server log has a warning, and everybody signs in again after each restart.

## Entra ID secrets

The tenants are set in the panel. Only the secrets are in the configuration, best as environment variables.

| Setting | Meaning |
| --- | --- |
| `Entra:Tenants:0:TenantId` | tenant to which the secret belongs |
| `Entra:Tenants:0:ClientSecret` | secret of the application |
| `Entra:ClientSecret` | older form, for the first tenant |
| `Entra:SetupClientId` | client ID of an own application through which the automatic setup signs in, instead of Microsoft Graph Command Line Tools; not a secret |

See [Microsoft Entra ID](Microsoft-Entra-ID).

## Related articles

- [Server settings](Server-settings): Every option of ServerOptions with default, command line argument and meaning.
- [Appearance and personal options](Appearance-and-personal-options): Dark mode, light themes, page size, automatic opening and notifications.
- [Relay: send mail out of the server](Relay-send-mail-out-of-the-server): The switch that allows outgoing mail, and how it works together with the relay rules.
- [Require passkeys](Require-passkeys): Second factor for local users, for everybody or for one person.
- [Microsoft Entra ID](Microsoft-Entra-ID): Sign in with Microsoft accounts of one or several tenants.
