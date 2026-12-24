Documentation of Huherko FakeSMTP, a mail server for tests. The same articles are in the program, in the tab **Wiki**; there they always describe the installed version, with search and without internet access.

This Wiki describes the current state of the branch `master`. Downloads are on the page [Releases](https://github.com/traczpol-ai/huherko-fakesmtp/releases).

## Introduction

What the program is, what it can do and what it needs.

- [What is Huherko FakeSMTP](What-is-Huherko-FakeSMTP): A mail server for development and testing that captures messages instead of delivering them.
- [What it can do](What-it-can-do): All functions on one page, with links to their articles.
- [How it works](How-it-works): The parts of the program and the way of a message from the sender to the reader.
- [System requirements](System-requirements): Operating system, runtime, browser, ports and memory.

## Installation and startup

Install, first start, update and uninstall.

- [Install on Windows with the MSI](Install-on-Windows-with-the-MSI): The installation wizard page by page, silent installation and what gets installed.
- [MSI properties and error codes](MSI-properties-and-error-codes): Every property for a silent installation, msiexec exit codes and FAKESMTP errors.
- [Install on Windows from the zip package](Install-on-Windows-from-the-zip-package): Install the Windows service with the PowerShell scripts, and the maintenance scripts.
- [Run with Docker](Run-with-Docker): Build the image, ports, volume, first administrator and settings.
- [Build and run from source](Build-and-run-from-source): Linux, macOS and development computers.
- [First start and first administrator](First-start-and-first-administrator): Create the administrator, sign in and do the first configuration.
- [Update](Update): Update the MSI, zip, Docker or source installation; what stays and how to go back.
- [Uninstall](Uninstall): Remove the program; what happens to the data and how to keep it.

## User interface

Screens, menus, buttons and the Settings dialog.

- [The screen at a glance](The-screen-at-a-glance): Header, tabs, message list and message view, and where every function is.
- [Menus and addresses](Menus-and-addresses): Every entry of the user menu and the administrator menus, and the address of each page.
- [Settings dialog](Settings-dialog): Every tab of the Settings, what is set there and which article explains it.
- [Appearance and personal options](Appearance-and-personal-options): Dark mode, light themes, page size, automatic opening and notifications.
- [Use this Wiki](Use-this-Wiki): Search, menu, links from the program and addresses of articles.

## Features

Signing in, API tokens, relay, branding and other functions, one article each.

- [Sign in and sign out](Sign-in-and-sign-out): Password, passkey and Microsoft sign-in, session length and lock-out.
- [Change your password](Change-your-password): Change the password of your own account and the rules for passwords.
- [Passkeys](Passkeys): Register a passkey, sign in with it, and what mail programs need.
- [API tokens](API-tokens): Create and revoke tokens for scripts, build pipelines and mail programs.
- [Relay: send mail out of the server](Relay-send-mail-out-of-the-server): The switch that allows outgoing mail, and how it works together with the relay rules.
- [Relay rules](Relay-rules): Decide which messages leave, through which server, with which login and sender.
- [Branding: own name and logo](Branding-own-name-and-logo): Give this instance its own name and logo.
- [Live updates](Live-updates): New mail appears without a reload; what to do when the connection is lost.
- [Desktop app for Windows](Desktop-app-for-Windows): The program in its own window with an icon in the notification area.
- [Terminal user interface](Terminal-user-interface): Read messages and sessions in a text window on the server.
- [Write messages to standard output](Write-messages-to-standard-output): Print received messages for build pipelines and stop after a number of messages.

## Mail servers

SMTP, IMAP and POP3: configuration, connections and message processing.

- [SMTP server](SMTP-server): Ports, limits, start and stop, and how to send a test message.
- [How a message is processed](How-a-message-is-processed): From the connection to the stored message; what the sender can rely on.
- [SMTP authentication](SMTP-authentication): Accept any login, require a real account, or check OAuth2 tokens.
- [TLS for mail servers](TLS-for-mail-servers): STARTTLS and implicit TLS for SMTP, IMAP and POP3.
- [Validation expressions](Validation-expressions): JavaScript expressions that accept, refuse, delay or slow down SMTP clients.
- [Mailbox routing](Mailbox-routing): Keep messages in separate mailboxes by recipient, header, source or account.
- [Listeners](Listeners): Open more ports and addresses for SMTP, IMAP and POP3.
- [SMTP sessions](SMTP-sessions): The complete conversation of every client, also of failed ones.
- [IMAP server](IMAP-server): Read captured mail with a mail program; folders and flags are the same as in the panel.
- [POP3 server](POP3-server): Download the messages of your Inbox with simple tools.
- [Set up a mail program](Set-up-a-mail-program): Values for Outlook, Thunderbird and other programs, also with a passkey.

## Message management

Read, search, sort, share, import, export and delete messages.

- [Message list](Message-list): Columns, toolbar, sorting, paging, selection and the right-click menu.
- [Read a message](Read-a-message): View, attachments, source, headers and parts; preview for phones, tablets and dark mode.
- [Analyse the HTML of a message](Analyse-the-HTML-of-a-message): Which mail programs support the HTML and CSS, and which markup errors it has.
- [Search and filter messages](Search-and-filter-messages): Search box and field filters, for example by date, sender, IP address or listener.
- [Folders](Folders): Create your own folders, move and copy messages, drag and drop.
- [Read, unread and important](Read-unread-and-important): Mark messages; what is personal and which permission it needs.
- [Delete messages](Delete-messages): Deleted Items, removing from your view, and deleting from the server for everybody.
- [Mail rules](Mail-rules): File, mark or remove your own mail automatically when it arrives.
- [Import messages](Import-messages): Bring EML and MSG files into the server and choose who sees them.
- [Share an imported message](Share-an-imported-message): Give other people access to a message that you imported, and take it back.
- [Export messages](Export-messages): The export wizard step by step, templates and limits.
- [Export formats](Export-formats): EML, MSG, CSV, XLSX, PDF and PST with all options and limits.
- [Compose and reply](Compose-and-reply): Write a new message or answer one; only for administrators and only through relay rules.
- [Relay stored messages](Relay-stored-messages): Send a captured message on to its recipients or to another address.

## Configuration

Every setting, its default and where to change it.

- [Where settings come from](Where-settings-come-from): Settings files, environment variables, command line, and which one wins.
- [Server settings](Server-settings): Every option of ServerOptions with default, command line argument and meaning.
- [Other settings](Other-settings): Options for the browser, desktop app, relay, passkeys, session keys and Entra ID.
- [Command line](Command-line): Commands and arguments of the program Huherko.FakeSmtp.
- [Data directory](Data-directory): Where the program stores its data, what each file is and who may read it.
- [Backup and restore](Backup-and-restore): Save the data directory, restore it and move to another computer.
- [Retention](Retention): Delete old messages, logs and exports automatically by age, number or size.

## Security

Accounts, permissions, access rules, certificates and limits.

- [Security model](Security-model): Roles, permissions and what is protected how. Read this first.
- [Users](Users): Create accounts, give permissions, reset passwords, unlock and delete.
- [User groups](User-groups): Give permissions, access rules and export rights to several users at once.
- [Access rules](Access-rules): Decide which messages a user sees, by recipient, sender, IP address or listener.
- [Access expressions](Access-expressions): Combine access rules with AND, OR and brackets, and test them.
- [Object groups](Object-groups): Named lists of e-mail addresses, domains or IP addresses for rules.
- [Require passkeys](Require-passkeys): Second factor for local users, for everybody or for one person.
- [Microsoft Entra ID](Microsoft-Entra-ID): Sign in with Microsoft accounts of one or several tenants.
- [TLS certificate](TLS-certificate): Install, check and replace the certificate of the mail servers and the panel.
- [HTTPS for the panel](HTTPS-for-the-panel): Encrypt the web panel and the API, directly or behind a proxy.
- [Panel protection](Panel-protection): Content security policy, rate limits, request forgery protection and headers.
- [Manage API tokens](Manage-API-tokens): Length and lifetime of tokens, list of all tokens, revoke them.
- [Export permissions](Export-permissions): Who may export messages, in which format, and from other mailboxes.
- [Security checklist](Security-checklist): What to check before other people use the server.

## Diagnostics

Logs, error messages and troubleshooting.

- [Diagnostics screen](Diagnostics-screen): State of the servers, database, storage, retention and log files, with warnings.
- [Server log](Server-log): What the program reports about itself; filter by level, source and time.
- [Audit log](Audit-log): Who signed in, changed settings or deleted messages; with all event names.
- [Read log](Read-log): Who opened, listed, downloaded or exported which messages.
- [Log files](Log-files): Write all logs to files for Wazuh, Splunk, Elastic, Graylog, Sentinel or QRadar.
- [Health check](Health-check): Address for monitoring systems, load balancers and Docker.
- [Error messages](Error-messages): SMTP answers, messages of the panel and exit codes with their meaning.
- [Troubleshooting](Troubleshooting): Step-by-step help for the most frequent problems.
- [Anonymised diagnostics export](Anonymised-diagnostics-export): Script that collects logs and state without names, addresses and secrets.

## API and integrations

REST API: authentication, endpoints and examples.

- [API overview](API-overview): Base address, formats, paging, errors and first calls of the REST API.
- [API authentication](API-authentication): API tokens, browser sessions, and what a token cannot do.
- [API browser](API-browser): Try API calls in the panel and copy ready examples for curl, PowerShell, Python, JavaScript and C#.
- [API: messages](API-messages): Endpoints to list, search, read, mark, move, delete, send, import and share messages.
- [API: folders, mail rules and exports](API-folders-mail-rules-and-exports): Endpoints for your own folders and mail rules, and for export jobs and templates.
- [API: accounts and access](API-accounts-and-access): Endpoints for sign-in, tokens, passkeys, users, groups, access rules, export rights and Entra ID.
- [API: server administration](API-server-administration): Endpoints for relay rules, listeners, certificate, settings, logs, audit, sessions and branding.

## Developer documentation

Code structure, building, extending and testing.

- [Project structure](Project-structure): Folders of the source code and what belongs where.
- [Server components](Server-components): Classes and folders behind each function, and the way of a message through them.
- [Web client](Web-client): Structure of the Vue application, routes, API clients and tests.
- [Build](Build): Tools, commands and output for the program, Docker, the MSI and the desktop app.
- [Extend the program](Extend-the-program): What to change for a new setting, endpoint, event, table or article.
- [Testing](Testing): Test suites, how to run them and what each one checks.
- [Continuous integration](Continuous-integration): What GitHub Actions checks, when, and how a release is made.
- [Write for this Wiki](Write-for-this-Wiki): Files, front matter, Markdown, pictures and the automatic checks.

## FAQ

Short answers to common questions.

- [Frequently asked questions](Frequently-asked-questions): Short answers with links to the details.

## Change history

Versions, new functions, fixes and changed settings.

- [Change history](Change-history): New functions, changed settings and fixes of every version.
