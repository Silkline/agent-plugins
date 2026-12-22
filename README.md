# Silkline agent plugins

Plugins that connect AI assistants to [Silkline](https://silkline.ai), the
supply chain and procurement platform.

| Plugin                         | What it does                                                             |
| ------------------------------ | ------------------------------------------------------------------------ |
| [Silkline](./plugins/silkline) | Connects Claude to Silkline through Silkline's MCP server (early access) |

## Install in Claude

In the Claude app, open **Customize > Plugins**, choose **Add marketplace**,
enter `Silkline/agent-plugins`, and install the plugins you want.

In Claude Code:

```sh
claude plugin marketplace add Silkline/agent-plugins
claude plugin install silkline@silkline
```

Each plugin's README explains how to sign in and use it. The
[Silkline plugin's README](./plugins/silkline/README.md#add-only-the-connector)
also explains how to add Silkline's MCP server as a connector without a
plugin.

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
