# Klarefi for Claude Code

Klarefi is an AI intake agent for lending, insurance, legal and public-sector
teams: it reads files, asks for missing items, cites every fact. A person
decides.

This plugin connects Claude Code to the hosted Klarefi MCP server at
`https://www.klarefi.com/mcp`. It contains no skills, hooks or scripts.

## Set up

If you already installed a Klarefi plugin another way, disable that copy in
`/plugin` first. Both are named `klarefi`, and Claude Code can keep using the
other one.

Claude Code asks for a Klarefi API key when you turn the plugin on. To set it
later, open `/plugin`, select this copy on the **Installed** tab and choose
**Configure options**. Create a test key in Klarefi under
**Settings → Developers → API keys** and choose the scopes for the tools you
need. Claude Code keeps the key in its secure storage and the plugin sends it
only to `www.klarefi.com`. The plugin does not read it from your environment or
files.

Leave the key empty if you only use signed intake links. Customer tools then
say that they need a key.

Claude Cowork does not ask for the key, so it skips this plugin's server. The
plugin has not been tested in Claude's web, desktop or mobile apps. The
[setup guide](https://www.klarefi.com/docs/api/connect-assistants) covers other
ways to connect.

## What it sends and changes

Each tool call goes to Klarefi with the details Claude puts in it. That can
include a signed intake link or access token, an applicant's answers, document
contents, review commands, and workflow or connector settings. Klarefi's server
stores uploaded documents in its file storage. When you import a connector from
an OpenAPI URL, the server also fetches that URL.

Some tools only read cases, workflows and intakes. Others change records. They
can create intake sessions, save answers and drafts, upload documents, record
consent, submit an intake, send review commands, save workflow drafts, and
create, update or delete connectors. Klarefi does not decide a case.

## What you can ask

- Show the cases that need review.
- Open the cited workspace for this case.
- Open this signed intake link and show the next step.

## Support

Write to support@klarefi.com. Do not post API keys, intake links or case details
in public GitHub issues.

Read the [privacy policy](https://www.klarefi.com/privacy) and
[terms](https://www.klarefi.com/terms).
