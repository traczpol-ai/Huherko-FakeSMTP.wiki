*STARTTLS and implicit TLS for SMTP, IMAP and POP3.*

| | |
| --- | --- |
| **Where** | Settings, SMTP Server, IMAP Server, POP3 Server |
| **Who can use it** | Administrator |
| **Depends on** | a certificate; without one the server creates its own |

IMAP and POP3 are **encrypted** by default (STARTTLS): a password is accepted only over an encrypted connection. SMTP is **not** encrypted by default. Only an administrator can turn the encryption of IMAP or POP3 off, and has to accept the risk.

## Step by step

1. Install a certificate in Settings, [TLS certificate](TLS-certificate). For a first test the self-signed certificate of the server is enough.
2. Open the tab of the server, choose the **TLS mode** and press **Save**.
3. Set the same mode in the mail program.
4. Check the result with the example below.

## Options and defaults

| Mode | Meaning | Usual ports |
| --- | --- | --- |
| None | no encryption | 25, 143, 110 |
| STARTTLS | the connection starts without encryption and changes to TLS when the client asks | 25, 587, 143, 110 |
| Implicit TLS | TLS from the first byte | 465, 993, 995 |

| Setting | Default |
| --- | --- |
| `ServerOptions:TlsMode` (SMTP) | `None` |
| `ServerOptions:ImapTlsMode`, `ServerOptions:Pop3TlsMode` | `StartTls` |
| `ServerOptions:SecureConnectionRequired` (SMTP) | off: a client may send without TLS |
| `ServerOptions:ImapSecureConnectionRequired`, `ServerOptions:Pop3SecureConnectionRequired` | on: no password without TLS on a listener that has a TLS mode |
| `ServerOptions:SslProtocols`, `ServerOptions:TlsCipherSuites` | choice of the operating system |

"Require Secure Connection" does nothing on a listener with the mode None, because the client could not encrypt at all.

### Turn the encryption of IMAP or POP3 off

Choose the mode **None**, or switch off **Require Secure Connection**, and press **Save**. The panel asks you to **accept the risk**: passwords and mail are then readable on the network. The [audit log](Audit-log) keeps who changed it and when, and the server log and Diagnostics show a warning as long as the listener is reachable from the network.

## Example

```bash
openssl s_client -connect localhost:25 -starttls smtp   # STARTTLS
openssl s_client -connect localhost:993                 # implicit TLS
```

The expected output contains the certificate and "Verify return code".

## Problems and fixes

| Problem | Fix |
| --- | --- |
| The client hangs or reports a wrong version | the modes differ: "SSL/TLS" in the client means implicit TLS, "STARTTLS" is the other mode |
| Certificate warning | the certificate is self-signed or does not contain the name that the client uses |
| `451 Secure connection required` | switch on TLS in the application |
| `LOGIN` or `USER` is refused | the connection is not encrypted yet; set the mail program to STARTTLS |

## Limitations

- All listeners use the same certificate.
- One listener has one mode. For two modes add a second [listener](Listeners).
- Cipher suites cannot be chosen on Windows.

## Security

A change of the mode restarts SMTP and IMAP. [Diagnostics](Diagnostics-screen) warns about every IMAP and POP3 listener that accepts passwords without TLS from the network.

## Related articles

- [TLS certificate](TLS-certificate): Install, check and replace the certificate of the mail servers and the panel.
- [Listeners](Listeners): Open more ports and addresses for SMTP, IMAP and POP3.
- [IMAP server](IMAP-server): Read captured mail with a mail program; folders and flags are the same as in the panel.
- [POP3 server](POP3-server): Download the messages of your Inbox with simple tools.
- [HTTPS for the panel](HTTPS-for-the-panel): Encrypt the web panel and the API, directly or behind a proxy.
