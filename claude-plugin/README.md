# Klarefi for Claude

Klarefi is an AI intake agent for lending, insurance, legal and public-sector
teams: it reads files, asks for missing items, cites every fact. A person
decides.

This plugin connects Claude to the hosted Klarefi MCP server at
`https://www.klarefi.com/mcp`. It contains no skills, hooks or scripts.

## Set up

Claude asks for a Klarefi API key when you turn the plugin on. Create a test
key in Klarefi under **Settings → Developers → API keys** and choose the scopes
for the tools you need. Claude keeps the key in its secure storage and sends it
only to `www.klarefi.com`. The plugin does not read it from your environment or
files.

Leave the key empty if you only use signed intake links. Customer tools then
say that they need a key.

## What you can ask

- Show the cases that need review.
- Open the cited workspace for this case.
- Open this signed intake link and show the next step.

Klarefi does not decide a case.

Read the [setup guide](https://www.klarefi.com/docs/api/connect-assistants),
[privacy policy](https://www.klarefi.com/privacy) and
[terms](https://www.klarefi.com/terms), or write to support@klarefi.com.
