---
name: connect-persate
description: "Connect Persate (Połącz Persate). Set up Persate through OAuth, check the approved data areas or troubleshoot a missing tool, expired connection, read-only grant or two-factor requirement. Use for jak podłączyć Persate, do czego masz dostęp or jak odnowić połączenie."
---

# Connect Persate

Use the Persate connector provided by the plugin. Ask the user to select Connect. They complete OAuth in the browser, sign in to Persate, complete two-factor authentication if required and approve the connection. A chat message cannot connect the account. Never ask for passwords, authenticator codes or tokens in the conversation.

If listed, `persate_guide` returns the available workflow topics. Pass a returned topic for a short guide. It reads no account content.

## Match consent areas to the Persate menu

Access is the intersection of the data areas (toolsets) the organization enabled, the user's existing Persate permissions and what the user approved on the consent screen.

The left column gives the exact consent labels. Use the menu names and tabs on the right when explaining where to go.

| Consent in English and Polish | Where to find the data in Persate |
|---|---|
| Legislation / Legislacja | Legislation (Legislacja) covers acts, proposals, Sejm prints and Tribunal cases. For questions open the tab Legislation → Interpellations (Legislacja → Interpelacje). Votes (Głosowania) shows voting records. |
| Media and people / Media i osoby | Media shows public posts and events. Open Recordings (Nagrania) to play a meeting. Find MPs, other public figures and institutions in Stakeholders (Interesariusze). |
| Alerts / Alerty | Tracker (Monitorowanie) shows alerts and their matches. Changes require write access. |
| Workspace / Przestrzeń robocza | Repository (Repozytorium) holds accessible files and tables. It also covers Preferences (Preferencje) and Notifications (Powiadomienia) in Settings (Ustawienia). |
| Labs / Laboratoria | Datasets assigned to the organization, including evidence for relationships. |
| Research / Badania | Cohort studies over public sources (`analysis_start`, `analysis_status`, `analysis_results`, `analysis_read`, `analysis_cancel`) and `resources_read`, which reads many returned `resource_uri` values in one call |
| Administration / Administracja | Members, groups and invitations, for administrators only. |

Changes need write consent (`mcp:write`) and an organization set to read and write; so does starting or cancelling a study, which also needs assessments enabled for the organization. A connection approved as read-only, or before a toolset was enabled, must be reconnected to gain the new access.

Company files and administrative changes require a connection approved with two-factor authentication. For `file_mfa_required` or `grant_step_up_required`, explain that the user needs to approve a new connection through Persate with two-factor authentication. Never ask for a code in chat.

Open settings from the profile menu via Account settings (Ustawienia konta) on desktop or Account & settings (Konto i ustawienia) on mobile. Workspace consent does not grant access to passwords, sessions or two-factor settings.

## Steps

1. If Persate tools are available, name the tool families you can see and what they allow. Do not call data tools only to demonstrate them.
2. If a tool reports `access_denied`, `tool_not_available` or a missing scope, show the message and explain the likely cause using the table above.
3. Point the user to Settings → MCP & AI apps (Ustawienia → MCP i aplikacje AI) to review or revoke connections. For organization policy, administrators choose Manage MCP access (Zarządzaj dostępem MCP) or open Settings → MCP access (Ustawienia → Dostęp MCP).
4. A revoked or expired connection needs a new sign-in through the host app.

Do not try to change organization policy, re-register the client or use other tools to get around a refusal.
