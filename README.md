# Silkline agent plugins

Plugins that connect AI assistants to [Silkline](https://silkline.ai), the
supply chain and procurement platform.

| Plugin                         | What it does                                                             |
| ------------------------------ | ------------------------------------------------------------------------ |
| [Silkline](./plugins/silkline) | Connects Claude to Silkline through Silkline's MCP server (early access) |

You can add Silkline to Claude in two ways. Choose one, not both, or Claude
sees every Silkline tool twice:

- **The plugin** adds the connector and the `connect` skill.
- **The connector on its own** adds Silkline's MCP server by its URL.

The [Silkline plugin's README](./plugins/silkline/README.md) says what the
plugin does, and what data Silkline collects when you use it. That README is the plugin's listing
in Claude's directory, which refuses any plugin whose text has commands, setup
steps or web addresses. Keep those in this file instead.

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

## Contributing

Silkline maintains these plugins and accepts pull requests from Silkline staff
only. For help or to suggest a change, email
[support@silkline.ai](mailto:support@silkline.ai).

Every change to a plugin raises the `version` in its
`.claude-plugin/plugin.json`, so Claude picks the change up. Raise the patch
version, such as 0.1.0 to 0.1.1, until a change breaks something that worked
before.

## Security

To report a vulnerability, see [SECURITY.md](./SECURITY.md).

## License

[MIT](./LICENSE)
