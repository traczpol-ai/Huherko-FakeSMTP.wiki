*Length and lifetime of tokens, list of all tokens, revoke them.*

| | |
| --- | --- |
| **Where** | Settings, API tokens |
| **Who can use it** | Administrator, only in a browser session |
| **Depends on** | nothing |

![API tokens](images/api-tokens-admin.png)

## Step by step

1. Open Settings, **API tokens**.
2. Set length and lifetime and press **Save**. This applies to new tokens.
3. Look for old or unused tokens in the list, with the help of "Last used".
4. **Revoke** ends one token; **Reset all of user** ends all tokens of one account.

## Options and defaults

| Field | Default | Range |
| --- | --- | --- |
| Token length | 64 characters | 64 to 128 |
| Maximum lifetime | 365 days | 1 to 365 |
| Default lifetime | 90 days | up to the maximum |

## Example

A colleague leaves the company: disable the account in [Users](Users). Its tokens stop working at once. Then use **Reset all of user**, so that they stay invalid if the account is enabled again.

## Problems and fixes

| Problem | Fix |
| --- | --- |
| A script gets `401` after a clean-up | create a new token for this account |
| You need the value of a token | nobody can show it; create a new one |

## Limitations

An existing token keeps its lifetime when the maximum becomes shorter.

## Security

The list shows only the first and last three characters. Events: `settings.api_tokens.updated`, `api_token.revoked`, `api_token.reset`, `api_token.denied`.

## Related articles

- [API tokens](API-tokens): Create and revoke tokens for scripts, build pipelines and mail programs.
- [API authentication](API-authentication): API tokens, browser sessions, and what a token cannot do.
- [Audit log](Audit-log): Who signed in, changed settings or deleted messages; with all event names.
