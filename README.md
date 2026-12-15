# Persate for Claude

Research Polish law and public affairs with references to the original sources. Follow a bill from a government draft through Parliament, compare two versions, check a quotation or prepare a brief with a source register. The plugin includes 22 skills and one remote MCP connection.

[Connection guide](https://persate.com/docs/mcp) · [Support](https://persate.com/faq) · [Privacy](https://persate.com/documents/privacy-policy) · [Terms](https://persate.com/documents/terms-of-service)

## Install in Claude Code

Run this in Claude Code.

```text
/plugin install persate --marketplace Persate/persate-claude
```

If your version requires adding the marketplace separately, run these two commands.

```text
/plugin marketplace add Persate/persate-claude
/plugin install persate@persate-claude
```

Open `/mcp`, choose Persate and sign in on the Persate site. Check the organization, data areas and permissions before granting access.

## Connect in Claude on the web

In **Settings → Connectors**, connect Persate if your workspace offers it. Otherwise, where supported, add a custom web connector at `https://api.persate.com/mcp` and choose OAuth with automatic registration. Team and Enterprise administrators may need to enable the connector first. Connecting by URL gives access to authorized tools. The 22 skill files come with the plugin.

## Try a question

> Znajdź ostatni druk sejmowy dotyczący telekomunikacji. Podaj numer, datę, etap prac i odnośnik do źródła. Oddziel ustalenia od spraw wymagających sprawdzenia.

> Compare two versions of an RCL draft. Cite both documents and give the provision number for each change. Keep proposals from consultations in a separate table.

When file creation is available in Claude, ask for a brief or workbook with a source register. The available formats depend on your Claude environment.

## Access and data

An active Persate account and organization permission for external MCP are required. The server applies your role, enabled data areas and consent. Company files require two-factor authentication. A read-only connection can gather evidence for a report. Changes to alerts, preferences or membership require write access. Administration also requires an administrator role.

Claude sends tool arguments to Persate and receives the results. A cohort study sends public source passages, questions and the supplied context to the assessment provider and can incur usage charges for your organization. Check the intended scope before starting a study.

Sign in through the browser. Keep passwords, tokens and customer data out of configuration files and public issues. This plugin has no local database, executable hooks or background jobs. Revoke a connection in Persate under **Settings → MCP & AI apps**.

[All 22 skills](plugins/persate/README.md#skills) · [Plugin files](plugins/persate)
