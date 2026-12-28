# Silkline for Claude

This plugin connects Claude to [Silkline](https://silkline.ai), the supply
chain and procurement platform. It adds Silkline's MCP server as a connector
and a skill that checks the connection and walks you through signing in. It
works in the Claude app (chat and Cowork) and in Claude Code.

Silkline's MCP server is in early access, for the organizations Silkline has
turned it on for. Its tools read Silkline as you, seeing only what you can see
in Silkline: `get_current_user` shows who you're signed in as,
`introspect_schema` finds the data, and `run_query` runs read-only queries.

You can add Silkline to Claude in two ways. Choose one, not both, or Claude
sees every Silkline tool twice:

- **The plugin** adds the connector and the `connect` skill.
- **The connector on its own** adds Silkline's MCP server by its URL.

## Install the plugin

In the Claude app, on the web or desktop:

1. Open **Customize > Plugins**.
2. Choose **Add marketplace** and enter `Silkline/agent-plugins`.
3. Install **Silkline**.
4. Open the plugin's **Connectors** tab and connect Silkline.

To install without GitHub, zip the contents of the `plugins/silkline` folder,
so that `.claude-plugin/` is at the top of the zip. Then choose
**Add > Upload plugin** on the same page.

In Claude Code:

```sh
claude plugin marketplace add Silkline/agent-plugins
claude plugin install silkline@silkline
```

## Add only the connector

Until Silkline is listed in Claude's connector directory, add its MCP server as
a custom connector, with this URL:

```text
https://app.silkline.ai/api/mcp
```

In the Claude app, on the web or desktop:

1. Open **Customize > Connectors**.
2. Choose **Add**, then **Add custom connector**.
3. Name it `Silkline`, enter the URL, and choose **Add**. Keep the sign-in
   settings Claude detects.
4. Choose **Connect** and sign in to Silkline.

On a Team or Enterprise plan, an Owner adds the connector for the whole
organization instead. They open **Organization settings > Connectors**, choose
**Add**, pick the custom connector (type **Web** if asked), enter the URL, and
choose **Add**. Members then open **Customize > Connectors** and choose
**Connect** on Silkline.

In Claude Code:

```sh
claude mcp add --transport http silkline https://app.silkline.ai/api/mcp
```

## Sign in

The first time Claude uses Silkline, you sign in with your Silkline account.
If you belong to several organizations, Silkline asks which one Claude acts
in.

- **Claude app:** choose **Connect** on Silkline, under the plugin's
  **Connectors** tab or under **Customize > Connectors**. If Claude doesn't use
  Silkline in a chat, turn it on under **+ > Connectors**.
- **Claude Code:** run `/mcp`, choose Silkline (`plugin:silkline:silkline` for
  the plugin), and sign in in the browser window that opens.

Then ask Claude who you're signed in to Silkline as, or run
`/silkline:connect` in Claude Code.

If you sign in but Claude can't reach Silkline, Silkline's MCP server may not
be on for your organization yet. Email
[support@silkline.ai](mailto:support@silkline.ai).

## Privacy

The plugin itself stores nothing and connects only to Silkline's MCP server.
Through that server, Claude can read your name and email address, and any
Silkline data you can see, including supplier contacts.

Silkline uses [PostHog](https://posthog.com), an analytics provider, to run and
improve the MCP server:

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

See also Silkline's [privacy policy](https://silkline.ai/privacy-policy).
