*Install, check and replace the certificate of the mail servers and the panel.*

| | |
| --- | --- |
| **Where** | Settings, TLS certificate |
| **Who can use it** | Administrator, in the panel or with an API token |
| **Depends on** | a PFX file with private key |

One certificate is used for SMTP, IMAP, POP3 and, if you want, the panel. Without your own certificate the program creates a self-signed one.

![TLS certificate](images/tls-certificate.png)

## Step by step

1. Open Settings, **TLS certificate**. The upper part shows the present certificate and warnings.
2. Choose a `.pfx` or `.p12` file and type its password.
3. Press **Check file**. Nothing is changed yet.
4. Press **Use this certificate**. SMTP and IMAP restart; POP3 uses it for new connections.
5. Switch on [TLS for the mail servers](TLS-for-mail-servers) and [HTTPS for the panel](HTTPS-for-the-panel). IMAP and POP3 use the certificate at once; SMTP and the panel only after that.

**Remove uploaded certificate** goes back to the source that was used before.

## Options and defaults

The first source that has a certificate wins:

| Order | Source |
| --- | --- |
| 1 | uploaded in the panel |
| 2 | Windows certificate store (`ServerOptions:TlsCertificateStoreThumbprint`), set by the installer |
| 3 | file (`ServerOptions:TlsCertificate`) |
| 4 | self-signed, created by the program |

Requirements for a file: up to 256 KB, with private key, RSA with at least 2048 bits or ECDSA, valid now, usable for a server.

## Example

Make a PFX file from PEM files:

```bash
openssl pkcs12 -export -in fullchain.pem -inkey privkey.pem -out server.pfx
```

## Problems and fixes

| Problem | Fix |
| --- | --- |
| Wrong password or not a PKCS#12 file | check both; a `.cer` file has no private key |
| "expired" or "not yet valid" | get a new certificate; check the clock of the server |
| Warning: host name not in the certificate | clients have to use one of the names in the certificate, or you need another one |
| All fields are grey | the settings are [locked](Where-settings-come-from#lock-the-settings) |

## Limitations

- Certificates are not renewed automatically. [Diagnostics](Diagnostics-screen) and this tab warn 30 days before the end.
- There is no request for Let's Encrypt.

## Security

The password of the file is not stored. The certificate with its key is in the folder `tls` of the [data directory](Data-directory), protected by its access rights. Changes are recorded as `settings.tls_certificate.replaced` and `settings.tls_certificate.restored`.

## Related articles

- [TLS for mail servers](TLS-for-mail-servers): STARTTLS and implicit TLS for SMTP, IMAP and POP3.
- [HTTPS for the panel](HTTPS-for-the-panel): Encrypt the web panel and the API, directly or behind a proxy.
- [Data directory](Data-directory): Where the program stores its data, what each file is and who may read it.
- [Server settings](Server-settings): Every option of ServerOptions with default, command line argument and meaning.
