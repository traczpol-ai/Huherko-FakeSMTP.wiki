*Try API calls in the panel and copy ready examples for curl, PowerShell, Python, JavaScript and C#.*

| | |
| --- | --- |
| **Where** | API browser in the header |
| **Who can use it** | every account; it lists only operations that you may use |
| **Depends on** | nothing |

![API browser](images/apibrowser.png)

## Step by step

1. Open **API browser** and search for an operation, for example `counts`.
2. Fill in the parameters and, if necessary, the body.
3. For everything except GET tick the confirmation, because the call changes real data.
4. Press **Send**. Below you see code, time and answer.
5. Copy an example for your language. Replace `fakesmtp_YOUR_API_TOKEN` with a [token](API-tokens).

## Options and defaults

| Element | Meaning |
| --- | --- |
| Search | method, address or description |
| History | the last 50 requests in this browser, for each account |
| Saved requests | requests that you gave a name |
| Examples | curl, PowerShell, Python (requests), JavaScript (fetch), C# (HttpClient) |

## Example

Find `GET /api/messages`, type `invoice` for `searchTerms` and press **Send**. The curl example below contains the same parameter.

## Problems and fixes

| Problem | Fix |
| --- | --- |
| An operation is missing | your role cannot use it |
| The answer is `400` | the body is not correct; the answer names the field |
| A file has to be uploaded | not possible here: use `curl -F` |

## Limitations

- It sends requests only to this server.
- Upload of files is not possible.
- Examples for calls that need a browser session do not work with a token, see [API authentication](API-authentication#what-a-token-cannot-do).

## Security

The calls run with your session and really change data. History and saved requests stay in this browser. Bodies with passwords, tokens or other secrets, and all answers, are not stored.

## Related articles

- [API overview](API-overview): Base address, formats, paging, errors and first calls of the REST API.
- [API authentication](API-authentication): API tokens, browser sessions, and what a token cannot do.
- [API tokens](API-tokens): Create and revoke tokens for scripts, build pipelines and mail programs.
