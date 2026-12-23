*Create accounts, give permissions, reset passwords, unlock and delete.*

| | |
| --- | --- |
| **Where** | Access, Users |
| **Who can use it** | Administrator |
| **Depends on** | nothing |

![New user](images/new-user-entra.png)

## Step by step

### Create an account

1. Open **Access**, **Users** and press **New user**.
2. Choose **Local (password)** or **Microsoft Entra ID**.
3. Type login and display name and choose the role.
4. For a local account type a temporary password. The person has to change it at the first sign-in.
5. Tick the permissions and press **Save**.
6. Press **Access rules** in the row of the account. Without a rule the user sees no messages.

### Other tasks

| Button | Effect |
| --- | --- |
| Edit | name, role, permissions, status, mailbox |
| Access rules | [which messages](Access-rules) the user sees |
| API tokens | tokens of this account; revoke them |
| Reset password | new temporary password; the sessions of the user end |
| Reset passkeys | removes all passkeys after a device was lost |
| Unlock | ends the lock after failed sign-ins |
| Delete | removes the account with its folders, rules and tokens; the messages stay |

## Permissions

| Permission | Default | Effect |
| --- | --- | --- |
| Can mark messages as read | off | marks in the panel and over IMAP |
| Can delete messages | off | deletes **for everybody**: "Delete from server", "Clear", and POP3 `DELE` if it is switched on. Deleting in the own view needs no permission |
| Can see all recipients (incl. BCC) | off | shows hidden recipients in the panel, API, export, IMAP and POP3. Without it the `Bcc` header is removed as well |

The permissions of all active [user groups](User-groups) are added. An administrator has all permissions.

## Options and defaults

| Field | Meaning |
| --- | --- |
| Login | unique; also the name for IMAP, POP3 and SMTP |
| Default mailbox (SMTP) | where mail goes that this account sends into the server; for an administrator also the mailbox over IMAP and POP3 |
| Require a passkey | second factor for this user, see [Require passkeys](Require-passkeys) |
| Enabled | a disabled account cannot sign in and keeps its data |
| Must change password at next sign in | on for new accounts |

Passwords have 12 to 256 characters, must not contain the login and must not be common. Five wrong passwords lock the account for 5 minutes.

## Import old SMTP users

If the settings file still contains the former list `Users`, a warning with the button **Import legacy SMTP users** appears. The import creates accounts with the role User and hashed passwords. Then remove the list from the file.

## Example

An account for a build server: login `ci-build`, role User, permission "Can delete messages", an access rule `RECIPIENT_EMAIL = "ci@example.com"`. Sign in once as this account, change the password and create an [API token](API-tokens).

## Problems and fixes

| Problem | Fix |
| --- | --- |
| The user sees no messages | there are no rules, or the account is disabled |
| The user has to sign in again | role, permissions or password were changed |
| You cannot delete an administrator | it is your own account or the last active administrator |
| Nobody can sign in as administrator | [`--reset-admin-password`](Command-line#commands) on the server |

## Limitations

- There is no self-registration and no "forgot password" by e-mail.
- The login of an account cannot be used twice, also not in another case.

## Security

Keep a second administrator. Every change is recorded as `user.created`, `user.updated`, `user.password_reset`, `user.unlocked` or `user.deleted`; passwords are never recorded.

## Related articles

- [Access rules](Access-rules): Decide which messages a user sees, by recipient, sender, IP address or listener.
- [User groups](User-groups): Give permissions, access rules and export rights to several users at once.
- [Require passkeys](Require-passkeys): Second factor for local users, for everybody or for one person.
- [Microsoft Entra ID](Microsoft-Entra-ID): Sign in with Microsoft accounts of one or several tenants.
- [Sign in and sign out](Sign-in-and-sign-out): Password, passkey and Microsoft sign-in, session length and lock-out.
- [Manage API tokens](Manage-API-tokens): Length and lifetime of tokens, list of all tokens, revoke them.
