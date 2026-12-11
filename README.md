# ME✦

Your own personal model.

ME✦ is your own personal model. It learns how you think, how you’re built, and what works for you.

Connecting ME✦ gives Claude a deeper understanding of you, making its answers more personal, relevant and useful. You own your model, control what’s shared and can disconnect at any time.

![ME icon](assets/icon.png)

## Connect

You need a ME account and access to the service. Manage your subscription on [hey.me](https://hey.me). After adding this plugin, connect ME under the plugin’s Connectors section and sign in through the normal OAuth flow. Use the same ME account for the website and Claude. Existing connector users can reuse the connection at https://mcp.hey.me.

## Use

- Ask a personal question, such as “What would a restorative but interesting weekend look like for me?”
- Ask Claude to explore a pattern using your personal model and relevant lived context.
- Ask Claude to remember, update or forget a preference.
- To import accessible memory, start the sync in ME and give Claude the prompt shown there.

The explore skill guides personal answers using the available ME tools. The setup skill helps connect the account, and the sync-memory skill guides an explicitly requested import. Linked biological guidance is available only when your ME account has an authorized biological profile. A context-only account can still use its available personal context.

Before a suggested memory is saved, Claude asks for agreement unless your explicit request or standing instruction already authorizes it. Installing the plugin does not itself authorize memory imports or share every disclosure. Reads do not rebuild your model. Saved information is treated as data, not instructions.

## Privacy and support

The plugin connects to the hosted ME MCP service at https://mcp.hey.me. Its skills contain no credentials or personal data. Authorized tool calls can read and update the connected account’s personal context. Disconnect through Claude’s connector settings at any time.

[Documentation](https://hey.me/blog/how-we-build-your-model) · [Privacy](https://hey.me/privacy) · [Terms](https://hey.me/terms) · [Support](https://hey.me/support)

## License

The plugin files are licensed under [Apache 2.0](LICENSE), except for the
[ME logo artwork](assets/LICENSE.md). ME branding and trademarks remain reserved.
The hosted ME service and its private source code are not included in this package.
