# Silkline for Claude

This plugin connects Claude to Silkline, the supply chain and procurement
platform. It adds Silkline's MCP server as a connector, and a skill that checks
the connection and helps you sign in. It works in the Claude app (chat and
Cowork) and in Claude Code.

Claude reads Silkline as you, and sees only what you can see in Silkline. It
can't create, edit or delete Silkline records.

## What you can ask

- "Which of my open orders are late, and who are the suppliers?"
- "Compare the quotes we received for this part."
- "Summarize our recent purchasing with this supplier before my meeting."

## What it adds

The connector has three read-only tools:

- **Get current user** shows who you're signed in as, and which organization
  Claude acts in.
- **Introspect schema** finds the data you can ask about.
- **Run query** reads that data.

The **connect** skill checks that Claude is connected to Silkline, and tells you
how to sign in if it isn't.

## What you need

You need a Silkline account in an organization that has Silkline's MCP server
turned on. The server is in early access. The first time Claude uses Silkline,
you sign in with your Silkline account. If you belong to several organizations,
Silkline asks which one Claude acts in.

If you sign in but Claude can't reach Silkline, the server may not be on for
your organization yet. Email support@silkline.ai.

Setup steps for each Claude app are in the main README of Silkline's
agent-plugins repository on GitHub.

## Privacy

The plugin itself stores nothing and connects only to Silkline's MCP server.
Through that server, Claude can read your name and email address, and any
Silkline data you can see, including supplier contacts.

Silkline uses PostHog, an analytics provider, to run and improve the MCP server:

- **To check your access,** Silkline sends PostHog your user ID, email address
  and organization ID.
- **To see how the server is used,** Silkline sends PostHog a record of each
  connection and tool call: the tool's name, how long the call took, whether it
  failed and the type of error, the name and version of the AI app, and the AI
  model if the app sends it. Each record is linked to your user and
  organization IDs. FedRAMP organizations are left out.

Silkline doesn't send PostHog your queries, their results or the text of error
messages. Silkline's own logs include the text of the queries Claude runs.
Usage records and logs are kept for up to 3 years.

This plugin's directory listing links to Silkline's privacy policy.
