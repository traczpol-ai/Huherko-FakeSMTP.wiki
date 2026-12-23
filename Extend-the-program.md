*What to change for a new setting, endpoint, event, table or article.*

## A new setting

1. Add the property with a safe default to the class in `Server/Settings`.
2. Explain it in `appsettings.json`.
3. Add an argument in `CommandLineParser.cs` if scripts need it.
4. Add it to `ApiModel/Server.cs`, `ServerController` and `settingsdialog.vue` if it belongs in the panel.
5. Add a row to [Server settings](Server-settings). Without it the Wiki tests fail.

## A new endpoint

1. Write the controller with an explicit policy: `InteractiveAdminPolicy` for the panel only, `AdminOnlyPolicy` also for tokens.
2. Read messages only through the access filter.
3. Write an audit event for a change.
4. Update `tools/qa/inventory/openapi.json`, see `docs/testing.md`.
5. Add the endpoint to the article of the [API](API-overview).

## A new audit event

Add the name to the constants in `Server/Audit` and to the table in [Audit log](Audit-log#events).

## A change of the database

Add a migration for Entity Framework Core. Test the update of an existing database. A migration cannot be undone, so an older version refuses the new database.

## A new function

1. Write the tests, see [Testing](Testing).
2. Add the function to `tools/qa/features.py`.
3. Write an [article](Write-for-this-Wiki) and name the id of the function in `features`.
4. Add a line to `CHANGELOG.md` in the section `[Unreleased]`.
5. Record an important decision as an ADR.

The title of a pull request follows Conventional Commits, for example `feat: filter messages by size`.

## Related articles

- [Server components](Server-components): Classes and folders behind each function, and the way of a message through them.
- [Web client](Web-client): Structure of the Vue application, routes, API clients and tests.
- [Testing](Testing): Test suites, how to run them and what each one checks.
- [Write for this Wiki](Write-for-this-Wiki): Files, front matter, Markdown, pictures and the automatic checks.
