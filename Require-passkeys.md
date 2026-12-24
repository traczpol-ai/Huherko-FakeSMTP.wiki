*Second factor for local users, for everybody or for one person.*

| | |
| --- | --- |
| **Where** | Settings, Passkeys; Users, Edit |
| **Who can use it** | Administrator |
| **Depends on** | HTTPS for the panel |
| **Not verified** | Tested with a software authenticator. Real devices were not tested by the project. |

## Step by step

### For all local users

1. Switch on [HTTPS for the panel](HTTPS-for-the-panel). Browsers offer passkeys only with HTTPS or on localhost.
2. Open Settings, **Passkeys** and switch on **Require a passkey for all local users**.
3. The sessions of the users end. At the next sign-in everybody without a passkey has to register one.

### For one user

Open **Users**, **Edit** and tick **Require a passkey (phishing-resistant MFA) at sign in**.

### A lost device

Press **Reset passkeys** in the row of the user. The person registers a new one after the next password.

## Options and defaults

| Option | Default |
| --- | --- |
| Requirement for all | off |
| Requirement for one user | off |
| Only device-bound passkeys | on (`Passkeys:RequireDeviceBound`) |
| Fixed host name | from the browser (`Passkeys:RpId`, `Passkeys:Origins`) |

The settings are explained in [Other settings](Other-settings#passkeys). The tab shows how many users have no passkey yet.

| Account | Affected |
| --- | --- |
| Local, role User | yes |
| Administrator | no; so that nobody is locked out completely |
| Entra ID | no; Microsoft decides |
| API token | no; tokens work without a second factor |

## Example

Behind a proxy with the address `https://mail-test.example`:

```json
{
  "Passkeys": {
    "RpId": "mail-test.example",
    "Origins": [ "https://mail-test.example" ]
  }
}
```

## Problems and fixes

| Problem | Fix |
| --- | --- |
| The browser offers no passkey | the panel is open with `http://` and a host name; use HTTPS |
| A registered passkey is not found | the address of the panel changed: passkeys belong to one host name. Reset them |
| The passkey is refused at the registration | it is a synchronised one, see `RequireDeviceBound` |
| A mail program no longer signs in | passwords are refused for IMAP, POP3 and SMTP: use an [API token](Set-up-a-mail-program#example) with OAuth2 |

## Limitations

There are no other second factors such as codes of an app or SMS.

## Security

Administrators sign in with a password only. Choose a long one, limit the network access to the panel, or give them accounts of [Entra ID](Microsoft-Entra-ID). Changes are recorded as `settings.passkeys.updated` and `passkey.reset`.

## Related articles

- [Passkeys](Passkeys): Register a passkey, sign in with it, and what mail programs need.
- [Users](Users): Create accounts, give permissions, reset passwords, unlock and delete.
- [API tokens](API-tokens): Create and revoke tokens for scripts, build pipelines and mail programs.
- [Other settings](Other-settings): Options for the browser, desktop app, relay, passkeys, session keys and Entra ID.
