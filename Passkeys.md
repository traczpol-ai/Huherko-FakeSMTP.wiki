*Register a passkey, sign in with it, and what mail programs need.*

| | |
| --- | --- |
| **Where** | user menu, Passkeys |
| **Who can use it** | local accounts with the role User |
| **Depends on** | HTTPS or localhost, and a device with Windows Hello, Microsoft Authenticator or a security key |
| **Not verified** | Tested with a software authenticator in the browser. Windows Hello, Microsoft Authenticator and security keys were not tested on real devices. |

A passkey is a second factor that cannot be phished. If an administrator [requires it](Require-passkeys), you sign in with your password and then confirm with a fingerprint, face or PIN on your device.

![Passkeys in Settings](images/passkeys.png)

## Step by step

### Register

1. Sign in with your password. If a passkey is required and you have none, the page "Set up a passkey" opens by itself. Otherwise choose **Passkeys** in the user menu.
2. Type a name that describes the device, for example "Work laptop (Windows Hello)".
3. Press **Register passkey** or **Add passkey** and confirm on the device.
4. Register a second device, so that a lost one does not lock you out.

### Sign in

1. Type your user name and password.
2. Press **Use passkey** and confirm on the device.

### Remove

Open **Passkeys** in the user menu and press **Remove**. You cannot remove the last one while a passkey is required.

## Options and defaults

| Property | Value |
| --- | --- |
| Accepted passkeys | only device-bound ones: Windows Hello, Microsoft Authenticator on the phone, security keys |
| Refused by default | passkeys that are synchronised between devices, such as iCloud Keychain or Google Password Manager |
| Valid for | the address that you used for the registration |

An administrator changes this in the [configuration](Other-settings#passkeys).

## Example

Alice registers the laptop and the phone. When the laptop is in repair, Alice opens the panel on another computer, types the password and scans the QR code of the browser with the phone.

## Mail programs and scripts

A mail program has no second step. For an account that needs a passkey, the server refuses the password over SMTP, IMAP and POP3. Use **OAuth2 (XOAUTH2)** with an [API token](API-tokens) as the access token. API tokens work without a passkey.

## Problems and fixes

| Problem | Fix |
| --- | --- |
| The browser says that passkeys are not possible | open the panel over HTTPS or on `localhost` |
| "Not accepted: this server allows only device-bound passkeys" | register a device-bound passkey and remove the old one |
| The passkey does not work under another address | use the address of the registration, or register again |
| The device is lost | ask an administrator to use **Reset passkeys** |
| "Passkey sign-in expired" | start again with the password |

## Limitations

- Administrators and Entra ID accounts do not use passkeys here.
- A passkey does not replace the password; both are needed.
- At most 10 passkeys for one account.

## Security

The first passkey is registered after the password alone. If somebody else knows your temporary password, that person could register first: change the password at once and ask for a reset. All actions are in the [audit log](Audit-log) as `passkey.*`.

## Related articles

- [Require passkeys](Require-passkeys): Second factor for local users, for everybody or for one person.
- [Sign in and sign out](Sign-in-and-sign-out): Password, passkey and Microsoft sign-in, session length and lock-out.
- [API tokens](API-tokens): Create and revoke tokens for scripts, build pipelines and mail programs.
- [Set up a mail program](Set-up-a-mail-program): Values for Outlook, Thunderbird and other programs, also with a passkey.
