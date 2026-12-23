*Encrypt the web panel and the API, directly or behind a proxy.*

| | |
| --- | --- |
| **Where** | Settings, TLS certificate, Web panel HTTPS |
| **Who can use it** | Administrator |
| **Depends on** | a certificate with private key |

By default the panel is open only on this computer with `http://127.0.0.1:5000`. Use HTTPS before other computers may connect, because passwords and the session cookie are readable otherwise.

## Step by step

1. Install the [certificate](TLS-certificate).
2. Switch on **HTTPS for the panel**.
3. If the field **HTTPS address** appears, type for example `https://*:443`.
4. Press **Save** and restart the service, so that the new address is opened.
5. Open the panel with `https://` and test the sign-in.
6. Switch on **Redirect HTTP to HTTPS**.
7. On Windows allow the port in the firewall with `update-firewall-rules.ps1`.

The MSI does all this if you give it a PFX file at the first installation.

## Options and defaults

| Setting | Default |
| --- | --- |
| `ServerOptions:WebHttps` | off |
| `ServerOptions:WebHttpsRedirect` | off |
| `ServerOptions:Urls` | `http://127.0.0.1:5000` |
| `ServerOptions:HstsMaxAgeSeconds` | 180 days; browsers then refuse HTTP for this name |

## Example

nginx in front of the panel. The program keeps its default address:

```
location / {
    proxy_pass http://127.0.0.1:5000;
    proxy_set_header Host $host;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
}
```

## Problems and fixes

| Problem | Fix |
| --- | --- |
| The panel cannot be reached after the change | set `WebHttpsRedirect` to `false` in `appsettings.json` of the [data directory](Data-directory) and restart |
| The switch is refused | the certificate is expired, not readable or has no key |
| Port 443 is in use | choose another port, for example `https://*:5443` |
| Live updates do not work behind the proxy | pass on the headers for WebSocket as in the example |

## Limitations

A new address needs a restart of the service. The redirect works without one.

## Security

Changes are recorded as `settings.web_https.changed`. After the first visit with HTTPS a browser remembers this for 180 days, so test the certificate before.

## Related articles

- [TLS certificate](TLS-certificate): Install, check and replace the certificate of the mail servers and the panel.
- [Panel protection](Panel-protection): Content security policy, rate limits, request forgery protection and headers.
- [Install on Windows with the MSI](Install-on-Windows-with-the-MSI): The installation wizard page by page, silent installation and what gets installed.
- [Where settings come from](Where-settings-come-from): Settings files, environment variables, command line, and which one wins.
