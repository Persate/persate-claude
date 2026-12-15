# Persate for Claude

Research Polish law and public affairs with references to the original sources. Follow a bill from a government draft through Parliament, compare two versions, check a quotation or prepare a brief with a source register. The plugin includes 22 skills and one remote MCP connection.

[Connection guide](https://persate.com/docs/mcp) · [Support](https://persate.com/faq) · [Privacy](https://persate.com/documents/privacy-policy) · [Terms](https://persate.com/documents/terms-of-service)

## Who answers your questions?

Claude writes the response in your chat. If you request a cohort study, Persate sends your assessment questions, the context you provide and passages from public sources to TypeSafe AI. A separate AI model operated by TypeSafe AI answers those questions for each passage. It returns structured results such as labels and scores. Claude can use those results and the cited passages in its reply.

A study requires your organization's permission and write access. Assessments can incur charges for your organization. Check the scope before starting and keep confidential information out of study questions and context.

If your organization enables AI processing for alert rules, saving a semantic rule can send its name, subjects and conditions to OpenAI and use part of the organization’s quota. Keep confidential details out of those fields.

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

In **Settings → Connectors**, connect Persate if it is available. To add it yourself, choose **+ Add → Add custom connector**. On Team or Enterprise, an owner uses **Organization settings → Connectors → Add → Custom → Web**. Paste `https://api.persate.com/mcp`, select **Continue**, check the name Persate and choose **OAuth** with **Automatic registration (DCR)**. Select **Add**, then **Connect**. Review the permissions before approving. A URL connection gives you authorized tools. The plugin also includes 22 skills.

## Try a question

> Znajdź ostatni druk sejmowy dotyczący telekomunikacji. Podaj numer, datę, etap prac i odnośnik do źródła. Oddziel ustalenia od spraw wymagających sprawdzenia.

> Compare two versions of an RCL draft. Cite both documents and give the provision number for each change. Keep proposals from consultations in a separate table.

> Find two speeches on the same bill in the Sejm. Quote one short passage from each, with the speaker, date and source.

When file creation is available in Claude, ask for a brief or workbook with a source register. The available formats depend on your Claude environment.

## Access and data

An active Persate account and organization permission for external MCP are required. The server applies your role, enabled data areas and consent. Company files and administrative changes require a connection approved with two-factor authentication. If a tool requests it, reconnect through Persate. Never share an authenticator code in chat. A read-only connection can gather evidence for a report. Changes to alerts, preferences or membership require write access. Administration also requires an administrator role.

Claude sends tool arguments to Persate and receives the results. A local Claude Code installation may need separate approval from your organization. If a data area is missing, check your permissions and reconnect after any changes.

Sign in through the browser. Keep passwords, tokens and customer data out of configuration files and public issues. This plugin has no local database, executable hooks or background jobs. Revoke a connection in Persate under **Settings → MCP & AI apps**.

## Skills

Use Legislation (Legislacja) for the status of a bill. Tracker (Monitorowanie) shows saved alerts, including alerts about bills. It uses the Alerts (Alerty) permission. The Media and people (Media i osoby) permission covers Media, Recordings and Stakeholders.

| Skill | English | Polski | Use it to |
|---|---|---|---|
| `connect-persate` | Connect Persate | Połącz Persate | connect an account, see what the connection can reach, fix access errors |
| `polish-law` | Polish law | Prawo polskie | find and read legal acts, consolidated texts, amendments and implementing regulations |
| `legislation` | Legislation | Legislacja | follow drafts and bills from RCL through the Sejm, Senate, President and Tribunal to publication |
| `votes` | Votes | Głosowania | analyse Sejm and Senate votes, club positions and MPs' voting records |
| `stakeholders` | Stakeholders | Interesariusze | profile politicians, officials and institutions |
| `parliamentary-questions` | Interpellations and questions | Interpelacje i zapytania | find interpellations and written questions and the government's replies |
| `recordings` | Recordings | Nagrania | find what was said in plenary sittings, committees and press conferences |
| `media` | Media | Media | follow public figures' posts on X, topics, events and deletions |
| `daily-briefing` | Daily briefing | Przegląd dnia | summarize a day or week in Polish politics and law, with your alert matches |
| `issue-brief` | Policy brief | Notatka o sprawie | prepare a source-backed brief on a policy issue |
| `research` | Research | Badania | assess every statement, post, draft or recording in a defined set against the same questions |
| `tracker` | Tracker | Monitorowanie | review alert matches and create, edit, pause or delete alerts |
| `repository` | Repository | Repozytorium | search, read and quote your organization's files |
| `labs` | Labs | Laboratoria | explore the research Labs assigned to your organization |
| `account-settings` | Account and settings | Konto i ustawienia | change your preferences and handle notifications |
| `administration` | Administration | Administracja | manage members, groups and invitations as an administrator |
| `eu-law` | EU law and Polish implementation | Prawo UE i wdrożenie w Polsce | check CELEX provisions, deadlines and Polish implementation |
| `institutional-agenda` | Meetings and deadlines | Posiedzenia i terminy | check scheduled meetings, ministry plans and deadlines |
| `version-comparison` | Compare document versions | Porównanie wersji | compare the same provisions in two dated originals |
| `claim-verification` | Verify a claim | Weryfikacja informacji | check attributed claims against primary evidence |
| `repository-tables` | Repository tables | Tabele w Repozytorium | query and reconcile tables in permitted files |
| `evidence-brief` | Documents with sources | Dokumenty ze źródłami | prepare source-backed reports, workbooks and slides in the AI app |
