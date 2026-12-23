*The export wizard step by step, templates and limits.*

| | |
| --- | --- |
| **Where** | tab Messages, Export |
| **Who can use it** | everybody; each format needs a permission |
| **Depends on** | the permission EXPORT_... for the format |

An export runs in the background and gives you a file to download.

![Export wizard](images/export.png)

## Step by step

1. Press **Export**, or right-click messages and choose **Export...**.
2. **Format:** only the formats that you may use are offered. A saved template fills in all steps.
3. **Scope:** the selected messages, the current folder with or without subfolders, the search results, or all messages. A period is optional.
4. **Fields:** columns and their order, only for CSV and XLSX.
5. **Options:** depend on the [format](Export-formats).
6. **Summary:** check it and press **Export**.
7. Wait for the end of the job and press the download button. You may close the window meanwhile.

## Options and defaults

| Limit | Default | Setting |
| --- | --- | --- |
| Messages in one export | 100000 | `ServerOptions:ExportMaxMessages` |
| Exports at the same time, whole server | 2; others wait | `ServerOptions:ExportMaxConcurrentJobs` |
| Time until the file is deleted | 24 hours | `ServerOptions:ExportRetentionHours` |
| Unfinished exports of one person | 20 | fixed |

**Templates:** save the settings under a name in the step Options. An administrator can tick **Global**, so that everybody sees the template.

## Example

A monthly list for a spreadsheet: format XLSX, folder "Archive", the period of the month, fields Received, From, Subject and Size.

## Problems and fixes

| Problem | Fix |
| --- | --- |
| A format is missing | ask an administrator for the [permission](Export-permissions) |
| The export stays "Queued" | other exports are running; wait or cancel it |
| "Expired" | the file was deleted after 24 hours: start again |
| The export stopped although it had begun | the permission was removed meanwhile |
| Fewer messages than expected | only messages of your access rules are included |

## Limitations

To choose the mailbox of another person you need `EXPORT_OTHER_USERS`, also as an administrator. The simple **Download** of one open message does not need an export permission.

## Security

Only you can download your file. The rights are checked again while the export runs. The start, the download and the end are recorded as `export.*`. Keep the files safe: they contain whole messages.

## Related articles

- [Export formats](Export-formats): EML, MSG, CSV, XLSX, PDF and PST with all options and limits.
- [Export permissions](Export-permissions): Who may export messages, in which format, and from other mailboxes.
- [Search and filter messages](Search-and-filter-messages): Search box and field filters, for example by date, sender, IP address or listener.
- [API: folders, mail rules and exports](API-folders-mail-rules-and-exports): Endpoints for your own folders and mail rules, and for export jobs and templates.
